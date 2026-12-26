# The corpora manifest

The repo is FULLY SELF-DESIGNED: every corpus is project-owned, authored
in-repo, no third-party text. Corpora organize by category directory;
each corpus carries its category-scoped number (`<category>-<NNN>`).
The number is the stable reference the head-farm dispatches and the
trained heads' configs cite.

| # | Corpus | Path | Language | Domain |
|---|--------|------|----------|--------|
| technical-001 | Technical dialogues (en) | `corpora/technical/technical-001-dialogues-en.txt` | en | local AI / dev tooling / systems |
| technical-002 | Technical Q&A (zh) | `corpora/technical/technical-002-qa-zh.txt` | zh | local AI / dev tooling / systems |
| code-001 | Programming mixed (en) | `corpora/code/code-001-programming-mixed.txt` | en | software development / algorithms / tooling |
| assistant-001 | General assistant (en) | `corpora/assistant/assistant-001-general-en.txt` | en | planning / writing / explaining / deciding |
| assistant-002 | General assistant (zh) | `corpora/assistant/assistant-002-general-zh.txt` | zh | planning / writing / explaining / deciding |
| knowledge-001 | Knowledge entries (zh, mixed) | `corpora/knowledge/knowledge-001-zh-mixed.txt` | zh | science / history / geography / economics / health |

All entries: project-owned (authored in-repo, no external source, no
license constraints). New corpora: the next number in their category.
