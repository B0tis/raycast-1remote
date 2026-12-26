# 1Remote for Raycast (Windows)

Raycast extension that searches, starts and edits 1Remote connections. It works on 1Remote's own SQLite database.
Behaviour and limits: `README.md`.

## Commands

```bash
npm install
npm run dev      # load into Raycast
npm run build    # also checks types and creates raycast-env.d.ts
npm run lint     # what the Raycast Store checks: metadata, ESLint, Prettier
```

## Rules

- The database belongs to another program that may be running. Write as little as possible, in one transaction, and set
  `Configs.UpdateTimestamp_Servers` afterwards. Try writes on a copy of the database, never on the owner's file.
- Passwords stay encrypted: never read, log, show or change them.
- Start other programs with an argument list (`execFileSync`, `spawn`), never with a command string.
- 1Remote's own formats are the reference. When unsure, read its source instead of guessing.
- No native dependencies (`node:sqlite` is enough).

## UI

- Follow Raycast: `List`, `Form`, `ActionPanel`, titles in Title Case, the most likely action first (Enter), standard
  shortcuts. Shortcuts are Windows ones.
- Long work shows `isLoading`. Lists have an empty view that says what to do. Failures show a toast with the reason and,
  where possible, an action that fixes it. Deleting asks first.
- After a UI change, try it in Raycast with `npm run dev`. If you cannot, say so and list what to check by hand.

## Working method

- `.claude/hooks/quality-gate.mjs` formats after each edit and runs ESLint and the build with its type check
  before a turn ends. Run `npm run lint` before a commit.
- A change users notice gets an entry in `CHANGELOG.md`.
- `npm run publish` opens a public PR in the Raycast repository and probably copies the whole folder. Only when the owner
  asks, and from a copy without `.claude/` and `CLAUDE.md`.
- One topic per PR.
