# Ankit Pandey

```
$ whoami
ankit pandey - software engineering student

$ cat focus.txt
backend architecture / system design
systems programming (rust)
static analysis, local-first tooling
full stack, ai integration where it earns its place

$ cat status.txt
current: C++ DSA
shipping: desktop tools (rust/tauri), realtime backends 
```

## contact

```
web       https://ankitpandey19.vercel.app/
linkedin  https://www.linkedin.com/in/ankitpandey1900/
x         https://x.com/ankitpandey190
mail      ankit1pandey11@gmail.com
```

## toolchain

```
lang      rust, typescript, javascript, python, c++
data      sqlite (fts5), postgres, mongodb, prisma, supabase
frontend  react, next.js, tailwind
desktop   tauri 2
tools     claude code, codex, antigravity, grokbuild
vcs       git
```

## projects

### BuildBuddy
Offline codebase mapping and static analysis. Scans a local repo into a SQLite database.

```
input     local repository
output    files, symbols, call graphs, API routes, DB tables, static findings
storage   local SQLite (rusqlite, FTS5)
parsing   tree-sitter: TypeScript/TSX, Python, Go
core      buildbuddy-core (Rust 2021): blake3, rayon, ignore, walkdir
shell     Tauri 2, strict local CSP, native dialogs
ui        React 18, TypeScript, Vite, Tailwind, Radix UI,
          TanStack Table/Virtual, CodeMirror 6, Mermaid
tests     cargo test --workspace --locked, Vitest, React Testing Library
```

[site](https://buildbuddy-website.vercel.app/) · [source](https://github.com/ankitpandey1900/BuildBuddy)

### ByteMap
Desktop disk analyzer. Shows where the storage went.

```
scan      native Rust threads
render    interactive squarified treemap
dedup     3-stage BLAKE3 pipeline
state     in-memory only: no database, no telemetry
deletion  path-validated, rechecked against scan snapshot,
          then moved to Recycle Bin
stack     Tauri 2, Rust, React, TypeScript, Tailwind
```

[download](https://bytemap.alltracker.online/) · [source](https://github.com/ankitpandey1900/ByteMap)

### AllTracker
Focus tracker with sessions, streaks, and a live leaderboard.

```
sync      realtime subscriptions (no polling)
stack     TypeScript, Supabase, Vite
```

[live](https://www.alltracker.online/) · [source](https://github.com/ankitpandey1900/AllTracker)

### Tallymate
Personal finance: expenses, income, debts, budgets, bill splitting, who-owes-whom.

```
design    schema first, UI second
stack     Next.js, TypeScript, Prisma, Better-Auth
```

[live](https://tallymate.alltracker.online/) · [source](https://github.com/ankitpandey1900/tallymate)

### IPWala
Terminal-style DNS lookup tool: A, MX, TXT, CNAME and other records. Built to work with the DNS protocol directly, not just to display API output.

```
stack     Next.js, TypeScript, Tailwind
```

[live](https://ipwala.vercel.app/) · [source](https://github.com/ankitpandey1900/ipwala)
