# The corpora manifest

The repo is FULLY SELF-DESIGNED: every corpus is authored in-repo,
contains no third-party text, and is released under CC0 1.0 Universal.
Corpora organize by category directory;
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
| assistant-005 | Assistant work & collaboration (zh) | `corpora/assistant/assistant-005-zh-work.txt` | zh | task breakdown / project collaboration / decision records / communication |
| code-005 | Software engineering practice (mixed) | `corpora/code/code-005-mixed-engineering.txt` | en / zh | reliability / observability / testing / refactoring / API design |
| knowledge-004 | Everyday knowledge (zh) | `corpora/knowledge/knowledge-004-zh-everyday.txt` | zh | health / society / history / science / everyday decisions |
| dialogue-003 | Daily conversation (en) | `corpora/dialogue/dialogue-003-en-daily.txt` | en | greetings / preferences / plans / apologies / small talk |
| technical-006 | Local AI operations (en) | `corpora/technical/technical-006-en-local-ai.txt` | en | model serving / evaluation / hardware / memory / privacy |

All entries are authored in-repo and released under
[CC0 1.0 Universal](LICENSE). New corpora: the next number in their category.

| technical-007 | Technical Q&A long-form (en) | `reserve/` (technical-007-en-qa.txt) | en | RESERVE — the largest generated set, held out of the 3-epoch budget |
| technical-008 | Technical Q&A long-form (zh) | `reserve/` (technical-008-zh-qa.txt) | zh | RESERVE — held out of the 3-epoch budget |
| code-006 | Code concept explanations (en) | `corpora/code/code-006-en-concepts.txt` | en | concepts / trade-offs / practice |
| code-007 | Code concept explanations (zh) | `corpora/code/code-007-zh-concepts.txt` | zh | concepts / trade-offs / practice |
| assistant-006 | Task plans (en) | `corpora/assistant/assistant-006-en-plans.txt` | en | planning / step lists |
| assistant-007 | Task plans (zh) | `corpora/assistant/assistant-007-zh-plans.txt` | zh | planning / step lists |
| knowledge-005 | Fact entries (en) | `reserve/` (knowledge-005-en-facts.txt) | en | RESERVE — held out of the 3-epoch budget |
| knowledge-006 | Fact entries (zh) | `reserve/` (knowledge-006-zh-facts.txt) | zh | RESERVE — held out of the 3-epoch budget |
| dialogue-004 | Two-party exchanges (en) | `corpora/dialogue/dialogue-004-en-exchange.txt` | en | everyday chat |
| dialogue-005 | Two-party exchanges (zh) | `corpora/dialogue/dialogue-005-zh-exchange.txt` | zh | everyday chat |
