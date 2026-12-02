# Raising an AI From Scratch on a Phone — A Lab Notebook

> No pretrained weights. No borrowed brain. Weights, vocabulary and world born on one phone, in Termux.

This repository is the public lab notebook of a small language model being **created from zero** — its own tokenizer, its own corpus, its own hybrid architecture — and trained entirely on a Nothing Phone (2) (Snapdragon 8+ Gen 1, 12 GB RAM) inside Termux/Kali. No cloud, no GPU, no fine-tuning of someone else's model.

She is a **specialist**: one world (cybersecurity — red team, blue team, identity, detection), raised to be the assistant that *does not invent*. Knowledge baked into weights is fuzzy and unfixable, so the long-term design pairs her with an exact external memory she can consult instead of hallucinating.

**Status (2 Dec 2026):** alive and training. 30.0M parameters, 900 training steps, validation loss **5.505** (born at 9.86 ≈ chance). She writes with the native structure of her world's documents and no reliable facts yet. Full log in [NOTEBOOK.md](NOTEBOOK.md).

---

## The creature

| | |
|---|---|
| Parameters | 30.0M total / ~19.3M active per token |
| Architecture | Own hybrid design: 12 blocks — 9 recurrent **state blocks** (fixed-size flowing state, silent thinking, constant cost per token) + 3 **lens blocks** (local attention, window 64, at positions 4/8/12) for exact recall |
| Knowledge layers | Mixture of experts in the state blocks: 8 experts, top-2 active |
| Vocabulary | Own byte-level BPE tokenizer, 16,384 tokens, bilingual |
| World | 32.3M-token corpus: ~92% cybersecurity (Microsoft Learn SC-900/SC-300, HackTricks, Atomic Red Team, Sigma, Elastic detection rules, LOLBAS, Impacket…) + ~8% world & logic (Simple Wikipedia slice, GSM8K) |
| Training | PyTorch on the phone's CPU, batch 16 × 256, AdamW. Checkpoints every session; a bad night rolls back to yesterday's brain |

The classic 2017 transformer exists in this lab only as the **control group** — the mirror every one of her organs must beat on measurement, or be reverted.

## The recipe — Sistema de Asombro (Surprise System)

*She only studies what surprises her.*

1. **El Cazador (The Hunter)** — a forward-only pass that grades corpus fragments by her own prediction error and persists an **ignorance map** of her world.
2. **La Dieta (The Diet)** — training batches drawn ~70% from the high-surprise frontier band + 30% random as a guard, excluding the top 1% (noise and languages she cannot read yet).
3. **The dosing law** (learned the hard way, see the notebook): the Diet is *sprint medicine* — ≤150 steps per dose, only with a freshly hunted map. As a daily diet it memorizes the menu and the model gets worse.

**Measured result:** in a controlled A/B race from the identical starting checkpoint, the Diet learned **2.27× more per step** than random sampling (−0.331 vs −0.146 validation loss over 150 steps).

## Lab rules

- **Predictions are registered before a run.** A failed prediction is published with its numbers, not buried.
- **Every organ wins its race or is reverted.** (One already has been.)
- **Audit before burning compute.** Code is read line by line — and re-read in the actual file after every patch — before any long run.
- **Failures stay in the notebook.** The night the model got *worse* by +0.856 is documented with the same care as the wins. It is the most valuable page we own.

## Current honest report card

| Faculty | Score | Note |
|---|---|---|
| Document structure & format | 8/10 | Native: real field names, verbatim URLs, well-formed IDs |
| Domain vocabulary | 7/10 | The right words in the right places |
| Grammar | 3/10 | Prose breaks at ~8–10 tokens; one fossil attractor (`is been`) tracked as a maturity marker |
| Facts | 1/10 | Invents values with perfect formatting — the exact disease the external-memory organ exists to cure |
| Conversation / instructions | 0/10 | Her world contains no dialogue yet; the teachers phase comes later |
| Q&A from her exact library — **La Voz Prestada** | **Live (v1.4)** | Answers domain questions with verbatim text from her own corpus (English and Spanish), and says "that is not in my world yet" when it holds no answer. Zero extra training — an organ transplant, not more school |

## Roadmap

- **Speed organs** (training must take minutes, not hours): grouped expert computation, chunkwise state-core training with a hand-written backward, Muon optimizer race, tiered corpus memory (Hot/Cold/Archived fragments that graduate out of the menu as they are learned)
- **Corpus v2**: deduplication and hygiene passes; a decision on the multilingual stratum (teach it or filter it)
- **Teachers phase**: verified synthetic lessons (question/answer format) so she learns to respond, not just continue text
- **C inference runner** and the **exact-memory organ**: a rule engine she consults and triggers — orders executed exactly, never hallucinated
- **The adult**: ~0.4B parameters with the winning recipe, when the recipe has earned it

---

*Built by SKY and ST — two people, one phone, zero budget. The failures are ours and they are published. The creature has no name yet; names are earned by existing, and the final call is her creator's.*
