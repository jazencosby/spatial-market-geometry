---
description: Commit and push a sealed milestone to GitHub (the standing ritual)
---

The Bitcoin Tube ships in a fixed cadence. Committing-with-documentation is part of
that ritual, exactly like the DEVLOG and memory updates. Run this AFTER a milestone
is built, tested, and authorized by Ground Zero.

The ritual order for a sealed milestone is:
1. Update `DEVLOG.md` with the milestone entry.
2. Update the project memory.
3. Commit + push (this workflow).

Steps:

1. Confirm the working tree is what we intend to commit:
```
git -C "<PROJECT_ROOT>" status
```

2. Stage the changed/added files for this milestone (the tube file, DEVLOG, and any
   artifacts). Prefer explicit paths over `git add -A` so nothing unintended slips in.
```
git -C "<PROJECT_ROOT>" add <files>
```

3. Commit with a message drawn from the DEVLOG entry for this milestone. Use the
   form `vX.Y.Z — <title>: <one-line essence>`. The commit message is the public
   echo of the DEVLOG — they must agree.
```
git -C "<PROJECT_ROOT>" commit -m "vX.Y.Z — <title>: <essence>"
```

4. Push to the canonical remote (the account is recorded in project memory):
```
git -C "<PROJECT_ROOT>" push
```

5. If GitHub Pages is enabled, confirm the live URL reflects the new milestone.

Notes:
- Never commit secrets or tokens. Auth is handled once by Git Credential Manager
  (Windows Credential Manager); neither the user nor Cascade handles the token again.
- Preserve lineage: every sealed version is its own artifact. Do not rewrite or
  squash historical commits.
- If a new whole-version file is created (e.g. `tube_v1.0.html`), it gets its own
  commit so the fossil record stays intact.
