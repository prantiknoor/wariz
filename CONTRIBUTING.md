# Development Workflow

## Daily Routine (1-2 hours)

1. **Start** - Open `docs/DEVLOG.md`, add today's date
2. **Review** - Check `docs/ROADMAP.md` for current task
3. **Code** - Work on the current task
4. **Commit** - Make small, meaningful commits
5. **Log** - Update `docs/DEVLOG.md` with progress

## Git Commit Convention

```
<type>: <short description>

Types:
- feat: New feature
- fix: Bug fix
- docs: Documentation only
- refactor: Code change (no new feature or fix)
- test: Adding tests
- chore: Maintenance tasks
```

Examples:
```
feat: add /upcoming command
fix: handle API timeout errors
docs: update README with setup steps
```

## Branch Strategy (Simple)

- `main` - Stable, working code
- `dev` - Current development work

For a hobby project, working directly on `main` is also fine.

## Before Each Session

1. `git pull` (if using multiple devices)
2. Review what you did last time in `DEVLOG.md`
3. Check `ROADMAP.md` for what's next

## After Each Session

1. Commit your changes
2. Update `DEVLOG.md`
3. Push to remote (if using GitHub)
