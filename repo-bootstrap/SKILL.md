---
name: repo-bootstrap
description: Bootstrap an unfamiliar repo: generate a runnable Dockerfile outside the repo, verify it builds and runs end-to-end, keep the host repo clean (no bind-mount pollution), then offer structured optimization angles (features / bugs / refactor / perf / security / DX). Use when the user points at a repo and wants to "get it running and see what to improve".
---

# repo-bootstrap

Goal: take an unfamiliar repo sitting at some working directory, and within one session deliver:

1. A working `Dockerfile` **outside** the repo that builds and runs the whole stack without touching the host repo.
2. Proof it actually runs (a curl hitting a real endpoint, not just "build succeeded").
3. A menu of concrete optimization directions the user can pick from.

The user invokes this skill with one sentence. Do the steps below in order. Keep user-facing text short — one sentence before each phase is enough.

---

## Phase 1 — Reconnaissance (read, don't write)

Before touching anything, understand the repo shape. Run these in parallel:

- `ls` the repo root and any obvious subdirs (server, webapp, database, backend, frontend, api, web, etc.)
- Read the `README*` (first ~100 lines is usually enough to learn the concept)
- Read top-level manifests: `Cargo.toml`, `package.json`, `pyproject.toml`, `go.mod`, `pom.xml`, `Makefile`, `docker-compose.yml`, `.env.example`
- Check for existing `Dockerfile` / `.dockerignore` — **do not blindly reuse**; they're often stale or dev-only
- Identify: language(s), framework, database, build commands, expected env vars, default ports

Report findings in 3–5 bullets before moving on. Don't ask the user questions yet — proceed unless something is genuinely ambiguous.

### Report the tech stack explicitly

As part of the Phase 1 report (or at latest, alongside the Phase 4 menu), give the user a clear **backend + frontend tech-stack summary**. Users frequently ask "what's the stack?" after bootstrapping — pre-empt it. Structure it as:

- **Backend**: language + version, web framework, database / driver, auth, templating, notable libraries (markdown, i18n, image processing, CLI), and the internal layering (handler → store → entity, etc.).
- **Frontend**: whether it's SPA or SSR; presence/absence of a build step and `package.json`; UI framework (Tocas, Bootstrap, Tailwind…); interactivity layer (Alpine, htmx, vanilla, React…); editor/widget libraries; theme/template system layout.
- **Packaging & deploy**: how binaries/images are produced, persistent-data paths, default ports, and any "zero-config single binary" or external-service dependencies.

Infer the frontend stack from HTML `<script>`/`<link>` tags, template files, and README links — not just from `package.json` (many Go/Rust projects ship vendored JS with no manifest).

---

## Phase 2 — Dockerfile, placed outside the repo

Write the Dockerfile to the **parent** of the repo (e.g. if repo is `/foo/bar/repo/`, write `/foo/bar/Dockerfile`). This keeps the repo itself untouched and lets the image be rebuilt from a clean `COPY repo/ ./`.

Principles:

- **Single-stage is fine for dev bootstrap.** Multi-stage / slim images come later if the user asks.
- **Base on `ubuntu:22.04`** unless the language ecosystem strongly prefers something else (then still pin a tag).
- **Assume the build box is in China / behind a slow link.** Preemptively configure mirrors — fixing them after a 10-minute timeout is worse than configuring upfront:
  - apt → `mirrors.tuna.tsinghua.edu.cn` (sed-rewrite `/etc/apt/sources.list`)
  - npm → `registry.npmmirror.com`
  - cargo → `sparse+https://rsproxy.cn/index/` with `git-fetch-with-cli = true` (rsproxy has proven more reliable than USTC sparse or Tsinghua git from typical CN boxes)
  - pip → `pypi.tuna.tsinghua.edu.cn/simple`
  - Go → `GOPROXY=https://goproxy.cn,direct`
  - Node tarball (if apt's is too old for the framework): pull from `mirrors.tuna.tsinghua.edu.cn/nodejs-release/vX.Y.Z/`. **Do not hardcode `linux-x64`** — on arm64 hosts (Apple Silicon under Rosetta/QEMU, Graviton, etc.) the x64 binary triggers `rosetta error` mid-build. Detect arch with `dpkg --print-architecture` and map: `amd64→x64`, `arm64→arm64`, `armhf→armv7l`, `ppc64el→ppc64le`, `s390x→s390x`. Same rule for any other prebuilt-binary tarball you fetch by URL (Bun, Deno, Go, protoc, etc.) — never hardcode the arch slug.
- Install only what the repo actually needs. Don't preinstall databases into the app image — run DB in a sibling container.
- `COPY repo/ ./` then `WORKDIR /app`. **Do not** `RUN cargo build` / `npm ci` inside the Dockerfile on the first pass — let those happen inside the running container so iteration is fast. A proper multi-stage build comes later.
- End with `CMD ["/bin/bash"]` — the image is a dev shell, the user or this skill drives builds explicitly.

Template structure (adapt to the stack):

```dockerfile
FROM ubuntu:22.04
WORKDIR /app
COPY repo/ ./
ENV DEBIAN_FRONTEND=noninteractive
RUN sed -i 's|http://archive.ubuntu.com|http://mirrors.tuna.tsinghua.edu.cn|g; s|http://security.ubuntu.com|http://mirrors.tuna.tsinghua.edu.cn|g' /etc/apt/sources.list
RUN apt-get update && apt-get install -y --no-install-recommends \
    <packages> \
    && rm -rf /var/lib/apt/lists/*
# ...language-specific mirror config...
CMD ["/bin/bash"]
```

---

## Phase 3 — Build & run, without bind-mounting the repo

Critical rule: **never bind-mount the host repo into the container** during this phase. Bind mounts let the container write root-owned build artifacts (`target/`, `node_modules/`, `dist/`, `__pycache__/`, etc.) back onto the host repo, which then become impossible for the user to delete without sudo. The user hates this.

Workflow:

1. `docker network create <name>-net` (once)
2. Start sidecars (postgres / redis / mysql / whatever) on that network with explicit container names
3. `docker build -t <name>-dev -f Dockerfile .` from the parent dir (context = parent, not repo)
4. `docker run -d --name <name>-app --network <name>-net -p <hostport>:<appport> <name>-dev sleep infinity` — **no `-v`**
5. `docker exec` into the container to run the build commands (`cargo build --release`, `npm ci && npm run build`, `pip install -r requirements.txt`, etc.)
6. Launch the server inside the container with the right env vars (DSN pointing at the sidecar hostname, bind address `0.0.0.0`, etc.)
7. **Verify from the host** with `curl http://localhost:<hostport>/<known-endpoint>` — a concrete endpoint that returns real data, not just `/`
8. Confirm the host repo size hasn't grown (`du -sh <repo>`)

If a build fails due to network, fix the mirror in the Dockerfile and rebuild — don't paper over it with retries.

### GUI / Qt / X11-based projects

Desktop GUI apps (Qt, GTK, wxWidgets, Tk, raw Xlib, SDL with a window, etc.) cannot be "verified" with curl — verification means showing a window on the host's X server. On a Linux host with an X11 session, do this:

1. Add the X11 client libs to the Dockerfile so the toolkit's QPA / display backend can load. For Qt6 on Ubuntu 22.04, that's at minimum: `libxkbcommon-x11-0 libxcb-icccm4 libxcb-image0 libxcb-keysyms1 libxcb-randr0 libxcb-render-util0 libxcb-shape0 libxcb-sync1 libxcb-xfixes0 libxcb-xinerama0 libxcb-cursor0 libdbus-1-3 libfontconfig1 libxkbcommon0`. Adapt for GTK/SDL as needed.
2. Before `docker run`, open the host's X access control: `xhost +local:` (and remind the user you can revoke it later with `xhost -local:`). Treat this as a state-changing action — confirm before running it.
3. Run with `-e DISPLAY=$DISPLAY -e QT_X11_NO_MITSHM=1 -v /tmp/.X11-unix:/tmp/.X11-unix:rw` (the MITSHM flag avoids a common shared-memory failure on Qt). For GTK apps, also pass `-e XDG_RUNTIME_DIR=/tmp/runtime-root` if you see warnings.
4. Launch the binary inside the container detached (`docker exec -d ...`) and verify by checking the process is alive (`pgrep -a <binary>`) AND that the log doesn't contain a fatal QPA / "cannot connect to X server" / "could not load Qt platform plugin" error. Mesa/DRI warnings about iris/dri3 are non-fatal — software rendering still draws the window.
5. Tell the user the window should now be visible on their desktop. If they're SSH'd in without X forwarding (no `$DISPLAY` on the host, or the socket dir is empty), say so up front — X11 forwarding requires a real X session on the host.

Wayland-only hosts need a different recipe (`-e WAYLAND_DISPLAY -v $XDG_RUNTIME_DIR/$WAYLAND_DISPLAY:...`); fall back to XWayland (`DISPLAY=:0`) if both are present.

---

## Phase 4 — Present optimization angles

Once it's verifiably running, offer a structured menu. Don't pick one for the user. Cover these categories (adapt wording to the project):

1. **Auth / identity** — if auth was stubbed or uses a dev shortcut, this is usually the highest-leverage gap
2. **Feature extensions** — new capabilities the domain obviously wants (infer from README + data model)
3. **UX / interaction** — drag-drop, undo, bulk, keyboard, empty states
4. **Search / discovery** — FTS, filters, shortcuts
5. **Collaboration** — sharing, comments, activity log, multi-user
6. **Data portability** — import / export / public share / webhooks / RSS / iCal
7. **Notifications** — email / push / bots / digests
8. **Engineering** — tests, CI, multi-stage Dockerfile for size, structured logs, metrics, observability
9. **Bugs** — a separate audit pass (see below)
10. **Mobile / PWA**

End the menu with an explicit "which direction?" question. Do not start implementing unilaterally.

### Bug-audit variant

If the user's follow-up is "what bugs can we fix?" rather than "what features should we add?", delegate to an Explore agent with a prompt that asks for **concrete, file:line bugs only** — not style, not hypotheticals. Categories to probe: logic errors, concurrency/races, error handling (panics, swallowed errors, wrong status codes), SQL/data layer (N+1, wrong WHERE, missing tx), auth/authorization (especially after any stubbing), input validation, frontend React pitfalls (stale closures, wrong deps, XSS), dead code / TODOs marking unfinished work. Ask for 8–15 items ordered by severity, each with file:line + user-visible symptom.

### Prompt-catalog variant

If the user asks for a set of example prompts / prompt ideas / "模拟的提示词" for this project (phrasings like "帮我出 N 个提示词", "模拟用户会问的需求", "列一些 prompt 给这个 repo"), produce a numbered list of ready-to-paste user prompts that span multiple engineering angles. Treat this as its own deliverable — don't execute the prompts, just write them.

Angles to draw from (pick the mix the user asks for; default weighting favors feature iteration):

- Code generation — adding new endpoints, models, pages, CLI subcommands
- Bug fixing / debugging — reproducing and patching a concrete misbehavior
- Refactoring — splitting files, extracting packages, renaming, de-duplication
- Feature iteration — user-visible capability the product obviously wants next
- Testing — unit/integration/e2e coverage for a specific surface
- Code understanding / analysis — "explain how X works", data-flow tracing, architecture diagrams
- DevOps / engineering — CI, Docker, observability, release, migrations
- Vibe coding — loose, exploratory, outcome-oriented asks ("make the admin feel snappier", "nicer empty states")

Rules for the output:

- Ground every prompt in real artifacts of the repo you just bootstrapped — reference actual file paths, handlers, tables, templates, or libraries you saw in Phase 1. Generic prompts that could apply to any project are a failure mode.
- Each prompt MUST carry concrete context constraints: name the feature module/subsystem it touches AND at least one real file path. Line numbers are encouraged but not required — include them when you can point at a specific symbol, branch, or offending line. A prompt that only names a feature with no file path is a failure mode; so is a prompt that lists file paths without saying which module/behavior they belong to.
- Each prompt should read like something the user would actually type to Claude Code in this repo — first- or second-person, imperative, specific enough to act on.
- Default count is 20 unless the user says otherwise. Default language matches the user's request language (Chinese request → Chinese prompts).
- Do NOT execute the prompts. This variant only produces the catalog. After delivering it, ask which one (if any) the user wants you to actually run.
- **Do NOT generate prompts about GitHub Actions / CI workflows** (no `.github/workflows/*.yml`, no "add a CI pipeline", no "set up GitHub Actions for X"). Skip this angle entirely even under the DevOps / 工程化 category — pick a different DevOps angle (release script, migration tooling, observability, structured logging, etc.) instead.
- **For any Dockerfile-related prompt, frame it as creating a NEW Dockerfile for minimal deployment** (e.g. multi-stage slim production image, distroless runtime, minimized attack surface) written to a new path — NOT as modifying the existing Dockerfile. Phrasings like "修改现有 Dockerfile"、"优化当前的 Dockerfile"、"在 Dockerfile 里加 X" are forbidden; use "新建一个用于极小化部署的 Dockerfile（如 Dockerfile.prod / Dockerfile.minimal）" instead. The bootstrap Dockerfile from Phase 2 is intentionally a dev shell and should be left alone.

Output format — copy-paste-friendly table (TSV-style):

- Emit a single block of N lines. **No leading numbering, no bullets, no markdown table pipes, no header row, no blank lines between rows** — the user pastes the block into a spreadsheet and each line becomes one row.
- Each line has exactly 5 tab-separated fields, in this order:
  1. `prompt` — the prompt body itself (Chinese for Chinese requests). Inside this field, do NOT use markdown syntax: no `#`, `*`, `-`, `` ` ``, `**`, backticks, or emoji. File paths and symbol names appear as plain text. Tabs and newlines inside the prompt body are forbidden (they would break the row); use full-width punctuation or rephrase if needed.
  2. `difficulty` — one of: `简单`, `中等`, `困难`.
  3. `category` — exactly one of: `代码理解与分析`, `代码生成`, `Bug 修复 / 调试`, `代码重构`, `功能迭代`, `测试`, `DevOps / 工程化`, `vibe coding`.
  4. `tech_stack` — the 2–3 main technologies this prompt touches, comma-separated (e.g. `Qt6, C++17, CMake`). Keep it tight; not every dep, just what the prompt actually exercises.
  5. `module_tags` — free-form module/feature tags, comma-separated (e.g. `字体管理模块, 快捷键模块`, or `前端模块, 后台模块, xxx功能模块`).
- The block must start with the first prompt line — no preamble, no trailing prose. After the block ends, you may add a single follow-up question on a new paragraph asking which one to run.
- Aim for category diversity across the N rows; don't fill 20 lines with `功能迭代`.

---

## House rules for this skill

- **Keep the host repo clean.** If bind-mounted artifacts already exist from a prior run, delete them via a throwaway container (`docker run --rm -v <repo>:/repo ubuntu:22.04 rm -rf /repo/target /repo/node_modules ...`) — they're root-owned and can't be removed from the host shell.
- **Write the final working Dockerfile to disk.** The user will reuse it next session; don't leave it as an ad-hoc inline version that only lived in chat.
- **One sentence per phase transition.** No long status reports. The user reads tool calls, not prose.
- **Don't ask before starting phase 1 or 2.** The user invoked this skill because they want it to run; clarifying questions are only warranted if the repo is genuinely ambiguous (multiple independent apps, no manifest files, etc.).
- **Only ask before phase 4's chosen direction.** Do not implement any of the menu items until the user picks one.
