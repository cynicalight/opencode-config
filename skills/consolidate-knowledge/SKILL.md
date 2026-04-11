---
name: consolidate-knowledge
description: Use at the end of a conversation (or when user says "consolidate" / "save what I learned") to extract new knowledge from the current session and write it into the user's Obsidian vault, routing via wiki.md layers to find the right note.
---

# Consolidate Knowledge

Extract knowledge learned during this conversation and file it into the Obsidian vault.

## Vault Location

`/Users/apple/Library/Mobile Documents/iCloud~md~obsidian/Documents/ZJ's vault/`

## Core Principle

**Route first, write second.** Use the wiki.md hierarchy to find the right note — never dump knowledge into a random file.

## Workflow

### 1. Extract — What was learned?

Scan the current conversation for knowledge worth persisting. Only persist things that are:

- Conceptual understanding (e.g. "how useState differs from useRef")
- Patterns or idioms (e.g. "useMutation lifecycle: isPending → onSuccess/onError")
- Mental models or analogies that clicked
- Architecture insights (e.g. "how the claim-free-plan flow works end to end")
- Gotchas or non-obvious behaviors

Do NOT persist:

- One-off debugging steps or commands
- Code that is already in the repo (the repo is the source of truth)
- Ephemeral conversation context
- Things already well-covered in the target note

### 2. Route — Where does it go?

Follow the wiki.md routing chain, same as the query skill:

1. Read the root `wiki.md` to identify the domain (CS / 个人 / 其他 / 科研).
2. Read the domain-level `wiki.md` to narrow to a subtopic.
3. Read the subtopic `wiki.md` (if it exists) to find the exact note.
4. Read the target note to understand its current structure and content level.

If no suitable note exists, create one in the narrowest relevant folder and link it from the nearest `wiki.md`.

### 3. Write — Append to the note

Rules for writing:

- **Match the note's existing style.** If the note uses `##` headers with code blocks and Chinese explanations, follow that. Do not impose a different format.
- **Append, don't rewrite.** Add new sections or extend existing sections. Never reorganize or reformat content you didn't add.
- **Use the note's language.** Most notes mix Chinese prose with English technical terms — follow that convention.
- **Link related notes** using `[[wiki-link]]` syntax when referencing concepts covered elsewhere in the vault.
- **Include code examples** when the knowledge is about syntax or patterns. Keep examples minimal and self-contained.
- **Add under the right heading.** If the note already has a section for the topic (e.g. a "### useMemo" section exists and you learned something about useMemo), add to that section rather than creating a new one.

### 4. Update wiki.md — Make it discoverable

- If you created a new note, add it to the nearest `wiki.md`.
- If you significantly expanded an existing note with a new major topic, consider adding it to the wiki's "关键笔记" section if not already there.
- Do not update wiki.md for minor additions to existing notes.

## Example

User learned about `useMutation` from `@tanstack/react-query` during a conversation about the chatbox-website codebase.

1. **Route**: root wiki → CS wiki → 编程语言 wiki → `React.md` (already has sections on hooks)
2. **Read** `React.md` — no section on `useMutation` or react-query yet
3. **Write** — append a new `### useMutation (react-query)` section under the appropriate parent heading, with a Chinese explanation and a code example from what was discussed
4. **wiki.md** — no update needed (React.md is already linked)

## Confirmation

After writing, report to the user:
- Which note(s) were updated or created
- A brief summary of what was added (2-3 bullet points)
- Whether any wiki.md was updated

Ask the user to confirm before writing if the routing destination is ambiguous or if the knowledge spans multiple domains.

## Multiple Topics

If the conversation covered knowledge across different domains (e.g. React concepts AND API design patterns), route and file each topic separately to its own note. Do not mix unrelated knowledge into one note.
