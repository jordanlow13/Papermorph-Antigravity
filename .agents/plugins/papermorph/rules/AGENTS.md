# Papermorph Plugin Rules

- Always load and follow the `papermorph` skill (`.agents/plugins/papermorph/skills/papermorph/SKILL.md`) before making or editing any Papermorph book, and route by tier (`lessons`, `picture-books`, `films`, `scroll`, `explore`).
- Keep source PDFs, extracted pages, and private production folders (`books/`, `content/`, `tools/`) out of `site/<book>/` and out of version control; never commit copyrighted books, PDFs, or lessons derived from one.
- Never edit a book's `site/<book>/lib/engine.*` copy directly; edit `engine/` and sync books with `engine.py`.
- Use `ask_question` for intake, style, and model-tier choices (recommended option first, prefixed with `(Recommended)`), recording verbatim user preferences in `books/<book>/style.json`.
- Delegate multi-step chapter or episode production via `invoke_subagent` using the bundled `papermorph-builder`, `papermorph-checker`, and `papermorph-director` agents with the `Model` tiers (`pro`, `inherit`, `flash`, `flash_lite`) recorded in `style.json`. Use `Workspace: "share"` (or `"branch"`) for parallel builders and `Workspace: "inherit"` for checkers and directors.
- Launch local preview servers (`serve.py`) via `run_command` with `IsDaemon: true` (never POSIX `&`), and stop them with `manage_task` when finished. On Windows PowerShell, use `python` instead of `python3` and PowerShell cmdlets instead of POSIX shell utilities.
- Fact-check documentaries, upright shorts, scroll stories, and explorable maps against primary records in `books/<source>/facts.md` before director review and delivery.
