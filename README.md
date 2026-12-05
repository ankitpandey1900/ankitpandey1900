<p align="center">
  <img src="assets/banner.svg" alt="Ankit Pandey. I build products. Life? Still in debugging mode." width="100%">
</p>

<p align="center"><b>Software engineer shipping projects at light velocity.</b></p>

<p align="center">
  <a href="https://ankitpandey19.vercel.app/">Web</a> ·
  <a href="https://www.linkedin.com/in/ankitpandey1900/">LinkedIn</a> ·
  <a href="https://x.com/ankitpandey190">X</a> ·
  <a href="mailto:ankit1pandey11@gmail.com">Mail</a>
</p>

<img src="assets/divider.svg" alt="" width="100%">

## Focus

```
backend engineering      data models, realtime systems, APIs
system architecture      local-first, concurrent, fail-safe by design
product design           simple surface, rigorous core
full-stack execution     one engineer, idea to production
ai integration           where it improves the product, not as decoration
```

```
in training   C++ data structures and algorithms
in flight     Rust/Tauri desktop tools, realtime web products
```

<img src="assets/divider.svg" alt="" width="100%">

## Projects

| Project | What it does | Stack |
| --- | --- | --- |
| **BuildBuddy** | Offline codebase mapping and static analysis | Rust, Tauri 2, tree-sitter, SQLite FTS5 |
| **ByteMap** | Disk analyzer with duplicate detection | Rust, Tauri 2, BLAKE3 |
| **AllTracker** | Realtime focus leaderboard | TypeScript, Supabase |
| **Tallymate** | Finance and bill splitting | Next.js, Prisma |
| **IPWala** | DNS lookup toolkit | Next.js, TypeScript |

### BuildBuddy

Scans a local repository into a SQLite database. Fully offline.

```
pipeline  walk -> parse -> extract -> index -> ui
output    files, symbols, call graphs, API routes, DB tables, static findings
storage   local SQLite (rusqlite, FTS5)
parsing   tree-sitter: TypeScript/TSX, Python, Go
core      buildbuddy-core (Rust 2021): blake3, rayon, ignore, walkdir
shell     Tauri 2, strict local CSP, native dialogs
ui        React 18, TypeScript, Vite, Tailwind, Radix UI,
          TanStack Table/Virtual, CodeMirror 6, Mermaid
tests     cargo test --workspace --locked, Vitest, React Testing Library
```

[Site](https://buildbuddy-website.vercel.app/) · [Source](https://github.com/ankitpandey1900/BuildBuddy)

### ByteMap

Shows where the storage went.

```
pipeline  scan -> treemap -> dedup -> delete
scan      native Rust threads
render    interactive squarified treemap
dedup     3-stage BLAKE3 pipeline
state     in-memory only: no database, no telemetry
delete    path-validated, rechecked against scan snapshot,
          then moved to Recycle Bin
stack     Tauri 2, Rust, React, TypeScript, Tailwind
```

[Download](https://bytemap.alltracker.online/) · [Source](https://github.com/ankitpandey1900/ByteMap)

### AllTracker

Focus sessions, streaks, and a live leaderboard.

```
sync      realtime subscriptions (push, not poll)
stack     TypeScript, Supabase, Vite
```

[Live](https://www.alltracker.online/) · [Source](https://github.com/ankitpandey1900/AllTracker)

### Tallymate

Expenses, income, debts, budgets, bill splitting, who-owes-whom.

```
design    schema first, UI second
stack     Next.js, TypeScript, Prisma, Better-Auth
```

[Live](https://tallymate.alltracker.online/) · [Source](https://github.com/ankitpandey1900/tallymate)

### IPWala

DNS lookup for A, MX, TXT, CNAME and other records. Built against the protocol, not just to display API output.

```
stack     Next.js, TypeScript, Tailwind
```

[Live](https://ipwala.vercel.app/) · [Source](https://github.com/ankitpandey1900/ipwala)

<img src="assets/divider.svg" alt="" width="100%">

## Toolchain

<p align="center">
  <img src="assets/toolchain.svg" alt="Toolchain as a solar system: desktop, frontend, data and language orbits" width="100%">
</p>

<img src="assets/divider.svg" alt="" width="100%">

<p align="center"><sub>I build products. Life? Still in debugging mode.</sub></p>
