# CLAUDE_MEMORY_SYSTEM.md

## The Problem

Claude has no memory between conversations by default. Every new chat starts fresh. So even if I correct Claude 10 times about the same thing, Claude may repeat the same mistake in conversation 11. That’s where these mechanisms come in.

---

## The Three Layers of Memory

---

### 1. **CLAUDE.md — Project Context (Loaded Every Session)**

**Location:** Project root `./CLAUDE.md`

This is the primary weapon. It is loaded into Claude’s system prompt automatically every time a conversation starts inside that project. I treat it as Claude’s **briefing document**.

#### What I put here:

```md
## Project Overview
- E-commerce checkout platform (NestJS + React)
- Handles 50k orders/day - performance is critical
- Multi-tenant architecture - always filter by merchant_id

## Tech Stack
- NestJS 10, TypeScript 5.3, PostgreSQL 15, Redis, TypeORM
- React 18, Zustand, React Query, Tailwind CSS
- Jest for testing, GitHub Actions for CI

## Architecture Decisions
- All services communicate via Redis pub/sub, NOT direct HTTP calls
- Orders module uses event sourcing pattern
- Auth uses JWT with refresh tokens stored in httpOnly cookies
- All DB queries MUST go through repository layer, never raw queries in services

## Non-Obvious Conventions
- merchant_id is ALWAYS required in queries - we are multi-tenant
- All monetary values stored as integers (paise/cents), NOT floats
- Timestamps are UTC everywhere, conversion happens only in frontend
- Environment-specific configs are in /config/{env}.yaml, NOT .env

## Commands
- Build: `npm run build`
- Test: `npm run test`
- Test single: `npm run test -- --testPathPattern=orders`
- Lint: `npm run lint`
- Migrations: `npm run migration:run`

## Skills
- All backend code must follow /be_nest standards
- All frontend code must follow /fe_react standards
```

#### Why this matters

Without this file, Claude might:

- Write raw SQL directly inside a service  
- Use floats for money  
- Forget `merchant_id` filtering in queries  

All of these would silently break my system.

---

### 2. **mistakes.md — Project-Level Mistake Tracking**

**Location:** `.claude/mistakes.md` (project-level)  
or `~/.claude/mistakes.md` (global)

This is where I capture specific mistakes Claude has made so it does not repeat them. The key is being **concrete**, not vague.

#### Bad examples (too vague, Claude will ignore):

- Don't make database mistakes  
- Be careful with error handling  

#### Good examples (specific and actionable):

```md
# Mistakes Log — DO NOT REPEAT THESE

## Database
- NEVER write a query without merchant_id filter. On 2024-12-15, a query
  without merchant_id returned all merchants' data — production incident.
- ALWAYS use `queryBuilder.timeout(5000)` on TypeORM queries. On 2025-01-03,
  a missing timeout caused connection pool exhaustion under load.
- When using TypeORM `find()`, ALWAYS pass `select` to avoid fetching all
  columns. We have tables with 40+ columns and it kills performance.

## Orders Module
- Order status transitions MUST go through OrderStateMachine service.
  Do NOT update status directly. Claude once wrote `order.status = 'completed'`
  which bypassed validation and audit logging.
- The `calculateTotal()` function MUST be called AFTER applying discounts,
  not before. Claude got this wrong twice — the correct order is:
  1. Apply coupon discount
  2. Apply merchant discount
  3. Calculate tax on discounted amount
  4. calculateTotal()

## API Responses
- NEVER return raw database entities from controllers. Always map through
  a response DTO. Claude leaked internal fields by returning entities directly.
- Pagination: default limit is 20, max is 100. Claude once used unlimited queries
  that returned 50k rows and crashed the client.

## React / Frontend
- NEVER use index as key in lists that can be reordered or filtered.
  This caused ghost UI bugs in the order list page.
- All API calls in useEffect MUST have abort controller cleanup.
  Claude caused a setState-on-unmounted-component bug by skipping this.
- The <PriceDisplay> component expects paise (integers). Claude passed
  rupees (float) and prices showed 100x their actual value.
```

#### How I reference it

I add this line to `CLAUDE.md`:

```md
## Mistake Prevention
- ALWAYS read .claude/mistakes.md before writing any code
- If Claude makes a mistake and I correct it, Claude should suggest adding it to mistakes.md
```

---

### 3. **MEMORY.md — Global Auto-Memory (Across All Projects)**

**Location:**  
`~/.claude/projects/<project-path>/memory/MEMORY.md`

This is Claude’s personal notepad that persists across conversations. Claude can write to it when it learns something, and it gets loaded automatically every session.

#### How it works right now

There is one at:

`/Users/sushilkumar/.claude/projects/-Users-sushilkumar-gokwik/memory/MEMORY.md`

It is currently empty.

#### What Claude should record here

- Patterns it learns about my coding style  
- Mistakes it made and corrections I gave  
- Project-specific quirks it discovered  
- Things that worked vs didn’t  

#### The problem

Claude only writes to it if I prompt it, or if it is proactive.

Best practice:

After Claude makes a mistake, I tell it:

> “Add this to your memory so you don’t repeat it.”

Or at the end of a session:

> “Save what you learned today to memory.”

---

## How I Wire It All Together

Recommended setup for any project:

```txt
your-project/
├── CLAUDE.md                    # Project context, loaded every session
├── .claude/
│   ├── mistakes.md              # Project-specific mistakes
│   ├── skills/
│   │   └── (project-level skills if any)
│   └── agents/
│       └── (project-level agents if any)

~/.claude/
├── CLAUDE.md                    # Global rules across ALL projects
├── mistakes.md                  # Global mistakes (not project-specific)
├── skills/
│   ├── be_nest/SKILL.md         # ✅ Already created
│   └── fe_react/SKILL.md        # ✅ Already created
└── projects/
    └── <project>/memory/
        └── MEMORY.md            # Auto-memory per project
```

---

## Global Rules I Put in `~/.claude/CLAUDE.md`

```md
## Global Rules
- ALWAYS read mistakes.md (both global and project-level) before writing code
- When I correct a mistake, Claude should IMMEDIATELY offer to add it to mistakes.md
- At end of significant sessions, Claude should proactively save learnings to MEMORY.md
- Follow /be_nest for all NestJS code, /fe_react for all React code
- Ask clarifying questions before implementing — do not assume
```

---

## The Practical Workflow

### When Claude makes a mistake:

1. I correct Claude — “No, the order calculation must apply coupon first”
2. I say — “Add this to mistakes.md”
3. Claude writes it with specific context and correct behavior
4. Next session — Claude reads mistakes.md and does not repeat it

---

### When I want Claude to proactively learn:

At any point I can say:

> “Save what you learned about this module/pattern/bug to memory.”

Or at the end of the session:

> “What did you learn today? Save it.”

---

### When context is still missed

I add it to `CLAUDE.md` with emphasis:

```md
## CRITICAL — READ THIS FIRST
- monetary values are in PAISE not RUPEES (integer, not float)
- EVERY query needs merchant_id — we are multi-tenant, no exceptions
```

Items at the top of `CLAUDE.md` with strong language get the most attention.

---

## Summary

| Mechanism              | Scope       | Purpose                              | Loaded When                         |
|------------------------|------------|--------------------------------------|-------------------------------------|
| CLAUDE.md              | Project     | Context, conventions, stack          | Every session automatically         |
| ~/.claude/CLAUDE.md    | Global      | Universal rules                      | Every session automatically         |
| .claude/mistakes.md    | Project     | Specific mistakes to not repeat      | When referenced in CLAUDE.md        |
| ~/.claude/mistakes.md  | Global      | Cross-project mistakes               | When referenced in global CLAUDE.md |
| MEMORY.md              | Per-project | Claude’s learnings, auto-persisted   | Every session automatically         |
| Skills                 | Mixed       | Domain expertise (be_nest, fe_react) | On invocation or auto-match         |
