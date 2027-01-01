# Keyword Research SEO Skill

A lightweight AI assistant skill for evidence-led keyword research, topic clustering and editorial planning.

## What it does

- Studies a business, audience and target market before suggesting search queries.
- Organizes queries by intent and customer need, with a rationale for priorities.
- Separates observed evidence from hypotheses and leaves unverified metrics blank.
- Respects the user's existing spreadsheet columns when they request an export.

## Requirements and installation

An assistant that supports the Agent Skills format and, for live research, access to web search. No scripts, API keys or paid services are bundled.

For a project, copy the contents of this repository into `.agents/skills/keyword-research-seo/` for Codex or `.claude/skills/keyword-research-seo/` for Claude Code. Keep `SKILL.md` inside that folder. Compatibility and invocation have not yet been tested in both assistants.

Example prompt: “Research search topics for a local accounting firm in Spanish. Group by customer need, cite sources and flag unknown metrics.”

## Limitations

Results depend on sources available to the assistant. Search volume, rankings and difficulty require an external verified source. GEO recommendations do not guarantee inclusion in AI answers.

## License

MIT — see [LICENSE](LICENSE).
