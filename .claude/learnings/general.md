# Learnings: general

> Managed by `retrospective-coach`. Do not edit manually during a session.
> Auto-injected into context on SessionStart and PostCompact.
> Format: see `retrospective-coach.md` — "Write the lesson".

<!-- Lessons will be appended below this line by retrospective-coach -->

## Security Review: ui-ux-pro-max skill (PR #1, 2026-04-04)

**Verdict: SAFE — no security issues found.**

Reviewed 19 files added in `.claude/skills/ui-ux-pro-max/`:

| Category | Finding |
|---|---|
| Dependencies | Standard library only (`csv`, `re`, `pathlib`, `math`, `collections`, `argparse`, `json`). No third-party packages. |
| Code execution | No `eval()`, `exec()`, `subprocess`, or `os.system()` usage. |
| Network access | None. All operations are local file reads. |
| File access | Read-only. Paths constructed from a hardcoded `DATA_DIR` relative to `__file__`. No path traversal possible. |
| Input validation | CLI `--domain` and `--stack` args use `argparse choices=` for strict allow-listing. Arbitrary domain values fall back to `CSV_CONFIG["style"]`. |
| CSV `<script>` tags | Legitimate Svelte (`<script lang="ts">`) and Vue (`<script setup>`) framework syntax examples — not injected scripts. |
| CSV `import` keywords | CSS `@import` statements for Google Fonts and framework-specific code snippets — not malicious imports. |
| BM25 edge cases | Empty corpus and empty documents handled correctly; `idf` dict is empty when no tokens, so division by `avgdl=0` is never reached. |
