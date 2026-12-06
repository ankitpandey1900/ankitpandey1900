<p align="center">
  <img src="banner.svg" alt="Ankit Pandey. I build products. Life? Still in debugging mode." width="100%">
</p>

<p align="center">
  <a href="https://ankitpandey19.vercel.app/">Web</a> /
  <a href="https://www.linkedin.com/in/ankitpandey1900/">LinkedIn</a> /
  <a href="https://x.com/ankitpandey190">X</a> /
  <a href="mailto:ankit1pandey11@gmail.com">Mail</a>
</p>

## Focus

```
01  BACKEND        data models, realtime systems, APIs
02  ARCHITECTURE   local-first, concurrent, fail-safe by design
03  DESIGN         simple surface, rigorous core
04  FULL-STACK     one engineer, idea to production
05  AI             where it improves the product, not as decoration
```

```
NOW        C++ data structures and algorithms
SHIPPING   rust/tauri desktop tools, realtime web products
```

## Projects

```
BuildBuddy   offline codebase mapping and static analysis
ByteMap      disk analyzer with duplicate detection
AllTracker   realtime focus leaderboard
Tallymate    finance and bill splitting
IPWala       DNS lookup toolkit
```

### BuildBuddy

Scans a local repository into a SQLite database. Fully offline.

```
PIPELINE   walk -> parse -> extract -> index -> ui
OUTPUT     files, symbols, call graphs, API routes, DB tables, static findings
STORAGE    local SQLite (rusqlite, FTS5)
PARSING    tree-sitter: TypeScript/TSX, Python, Go
CORE       buildbuddy-core (Rust 2021): blake3, rayon, ignore, walkdir
SHELL      Tauri 2, strict local CSP, native dialogs
UI         React 18, TypeScript, Vite, Tailwind, Radix UI,
           TanStack Table/Virtual, CodeMirror 6, Mermaid
TESTS      cargo test --workspace --locked, Vitest, React Testing Library
NETWORK    none required
```

[Site](https://buildbuddy-website.vercel.app/) / [Source](https://github.com/ankitpandey1900/BuildBuddy)

### ByteMap

Shows where the storage went.

```
PIPELINE   scan -> treemap -> dedup -> delete
SCAN       native Rust threads
RENDER     interactive squarified treemap
DEDUP      3-stage BLAKE3 pipeline
STATE      in-memory only: no database, no telemetry
DELETE     path-validated, rechecked against scan snapshot,
           then moved to Recycle Bin
STACK      Tauri 2, Rust, React, TypeScript, Tailwind
```

[Download](https://bytemap.alltracker.online/) / [Source](https://github.com/ankitpandey1900/ByteMap)

### AllTracker

Focus sessions, streaks, and a live leaderboard.

```
SYNC       realtime subscriptions (push, not poll)
STACK      TypeScript, Supabase, Vite
```

[Live](https://www.alltracker.online/) / [Source](https://github.com/ankitpandey1900/AllTracker)

### Tallymate

Expenses, income, debts, budgets, bill splitting, who-owes-whom.

```
DESIGN     schema first, UI second
STACK      Next.js, TypeScript, Prisma, Better-Auth
```

[Live](https://tallymate.alltracker.online/) / [Source](https://github.com/ankitpandey1900/tallymate)

### IPWala

DNS lookup for A, MX, TXT, CNAME and other records. Built against the protocol, not just to display API output.

```
STACK      Next.js, TypeScript, Tailwind
```

[Live](https://ipwala.vercel.app/) / [Source](https://github.com/ankitpandey1900/ipwala)

## Toolchain

<p align="center">
  <img src="toolchain.svg" alt="Toolchain. Languages: Rust, TypeScript, JavaScript, Python, C++. Data: SQLite, Postgres, MongoDB, Prisma, Supabase. Frontend: React, Next.js, Tailwind. Desktop: Tauri 2. Tools: Git. AI tools: Claude Code, Codex, Antigravity, Grokbuild." width="100%">
</p>

## Contact

```
WEB        https://ankitpandey19.vercel.app/
LINKEDIN   https://www.linkedin.com/in/ankitpandey1900/
X          https://x.com/ankitpandey190
MAIL       ankit1pandey11@gmail.com
```
