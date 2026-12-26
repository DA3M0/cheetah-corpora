# cheetah-corpora

Curated, license-clean text corpora with measured quality metadata —
usable for ANY training pipeline: distillation, draft-head training,
fine-tuning, evaluation. Plain text files, no engine-specific format.

Originated as the training home for [Cheetah](https://github.com/DA3M0/Cheetah)'s
draft heads (the head-farm's dispatches reference corpora from this repo,
and the harness's held-out proxy measures what each corpus is worth) —
but the corpora are deliberately general: bring your own training, bring
your own distribution. The self-designed category exists exactly for
that.

## The two categories

| Category | License rule | Use |
|----------|--------------|-----|
| **Externally licensed** | Public-domain / permissive only (the manifest records every source and license) | The general language base |
| **Self-designed** | Fully owned (the contributor's own text) | The distribution the deployment wants |

Copyrighted material NEVER enters: the repo redistributes the corpora and
the trained heads embed the distributions — the manifest's license column
is the safety lock.

## The dispatch usage

The [head-farm workflow](https://github.com/DA3M0/Cheetah/actions/workflows/head-farm.yml)
takes a corpus reference; the corpora here are the curated, versioned home.
See Cheetah's [head distribution design](https://github.com/DA3M0/Cheetah/blob/main/docs/PLAN_REDUCTIONS.md)
for the full acquisition ladder.

## The manifest

Every corpus carries one line in [MANIFEST.md](MANIFEST.md): the name, the
path, the language, the domain, the license, the source and the size.
