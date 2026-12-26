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

All entries: project-owned (authored in-repo, no external source, no
license constraints). New corpora: the next number in their category.
