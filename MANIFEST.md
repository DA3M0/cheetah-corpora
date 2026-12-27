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
| technical-003 | Local inference & systems (zh) | `corpora/technical/technical-003-inference-zh.txt` | zh | inference engines / memory & cache / quantization / serving |
| code-001 | Programming mixed (en) | `corpora/code/code-001-programming-mixed.txt` | en | software development / algorithms / tooling |
| code-002 | Code explanation Q&A (mixed) | `corpora/code/code-002-explain-mixed.txt` | en | algorithms / data layout / profiling / concurrency / testing |
| assistant-001 | General assistant (en) | `corpora/assistant/assistant-001-general-en.txt` | en | planning / writing / explaining / deciding |
| assistant-002 | General assistant (zh) | `corpora/assistant/assistant-002-general-zh.txt` | zh | planning / writing / explaining / deciding |
| assistant-003 | Assistant task dialogues (en) | `corpora/assistant/assistant-003-tasks-en.txt` | en | planning / writing / deciding / summarizing / working habits |
| knowledge-001 | Knowledge entries (zh, mixed) | `corpora/knowledge/knowledge-001-zh-mixed.txt` | zh | science / history / geography / economics / health |
| knowledge-002 | Knowledge entries (en, mixed) | `corpora/knowledge/knowledge-002-en-mixed.txt` | en | science / history / geography / computing / health |
| knowledge-003 | Knowledge entries (zh, mixed) | `corpora/knowledge/knowledge-003-zh-mixed.txt` | zh | science / history / geography / computing / health |
| assistant-004 | Assistant task dialogues (zh) | `corpora/assistant/assistant-004-zh-tasks.txt` | zh | planning / writing / deciding / reporting / time management |
| code-003 | Debugging & engineering practice (zh) | `corpora/code/code-003-zh-debugging.txt` | zh | debugging / errors / testing / concurrency |
| code-004 | Algorithms & data structures (en) | `corpora/code/code-004-en-algorithms.txt` | en | complexity / memory layout / classic structures / trade-offs |
| technical-004 | Quantization & numerics (en) | `corpora/technical/technical-004-en-quantization.txt` | en | quant formats / calibration / KV types / numerics |
| technical-005 | Deployment & serving (zh) | `corpora/technical/technical-005-zh-deployment.txt` | zh | local deployment / process management / config / monitoring |
| dialogue-001 | Conversational chat openings (en) | `corpora/dialogue/dialogue-001-en-chat.txt` | en | greetings / self-introductions / assistant exchanges |
| dialogue-002 | Conversational chat openings (zh) | `corpora/dialogue/dialogue-002-zh-chat.txt` | zh | greetings / self-introductions / assistant exchanges |

All entries: project-owned (authored in-repo, no external source, no
license constraints). New corpora: the next number in their category.
