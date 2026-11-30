# Source

- **Original:** https://github.com/unclebob/ub-mode (`SKILL.md`)
- **Author:** Robert C. Martin ("Uncle Bob"), loosely based on parts of [@poteto](https://github.com/poteto)'s rules
- **License:** MIT (see `LICENSE` in this folder)
- **Pinned commit:** `3da62bf3fcfd2034de41f30d920d2739e566171f`
- **Copied:** 2026-11-30, files unmodified

## Why it's copied instead of linked

It's a single standalone `SKILL.md`, not a plugin, and the author's own install instructions are to copy it into the skills folder. Pinning a reviewed commit keeps the instructions my agent follows stable.

## Notes from review

- **Manual trigger only.** The description says to use it when the user runs `/ub-mode`, so it shouldn't activate by itself.
- **No scripts.** It's instructions only, but it tells the agent to use three companion tools that aren't included and must be installed separately: [crapper](https://github.com/unclebob/crapper) (CRAP score < 10), [dryer](https://github.com/unclebob/dryer) (duplication < 0.8) and [mutator](https://github.com/unclebob/mutator) (mutation testing). All three support TypeScript, Python, Java, Go, Rust, Clojure and Swift. They're Python tools that create a `.venv` on first run, and mutator expects crapper checked out next to it (`../crapper`). Review them before installing.
- **Watch the "Practice" section.** It tells the agent to "Push to the main line at the end" and to clean up worktrees to "reclaim the disk". On projects with branch protection or pull-request review, tell the agent to stop at a branch or pull request instead.

## Updating

Check the original repo for changes, review the diff, then replace `SKILL.md` and `LICENSE` and update the pinned commit above.
