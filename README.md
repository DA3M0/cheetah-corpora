# cheetah-corpora

The draft-head training corpora for [Cheetah](https://github.com/DA3M0/Cheetah)
— FULLY SELF-DESIGNED: every corpus is authored in-repo and released under
[CC0 1.0 Universal](LICENSE). Organized by category, numbered
within each category (`<category>-<NNN>-<name>.txt`) — the number is the
stable reference the head-farm dispatches and the trained head configs cite.

Usable for any training pipeline: distillation, draft-head training,
fine-tuning, evaluation. Plain text files, no engine-specific format.

## The categories

| Category | Language | Domain |
|----------|----------|--------|
| `technical/` | en, zh | local AI, dev tooling, systems |

New categories: a directory + the next numbers. The manifest
([MANIFEST.md](MANIFEST.md)) is the index.
