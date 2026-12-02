# Lab Notebook — Experiment Log

Every entry: the prediction registered *before* the run, the measured result, and the verdict. Failed predictions are kept and marked.

Hardware for all entries: Nothing Phone (2), Snapdragon 8+ Gen 1, PyTorch on CPU inside Termux/Kali proot. Training speed baseline: 0.07–0.09 it/s cold, 0.04–0.05 it/s heat-throttled.

---

## 1 Dec 2026 — Birth and the NaN

- **Control cría** (classic transformer, 20.6M): born 9.795, val **7.687 @ 60 steps**. This is the floor every organ must beat.
- **The creature** (30.0M): born healthy (9.86) but died of NaN at steps ~9–20, three runs in a row, the failure site moving between blocks.
- **Root cause (found by reading the actual file, not the mental model):** a numerical clamp patch had silently never landed in the file. Without it, once any attention head learned to forget faster, the decay exponent passed the fp32 ceiling (~88) → `exp(∞)` → `0 × ∞ = NaN`. The healthy births came from a different patch that *had* landed.
- **Lab law added:** after patching, READ THE FILE before running. The file is the truth.
- **Smoke test after the fix:** val **7.792 @ 60**, zero NaN. Tie with the control at smoke scale — the contest belongs to the upbringing, not the birth.

## 1 Dec 2026 — Marathon to 500

- 160 → 500 steps. Val: 7.308 @160 → 6.859 @250 → **6.073 @500**.
- Registered band for @500 was 6.2–6.7 → she beat it below. A mid-run optimistic guess and a later pessimistic correction both missed; the val drop *accelerated* in the second half.
- **Thermal law measured:** a marathon runs at half the speed of short sessions (0.08 → 0.04 it/s). Sessions beat marathons on this phone.

## 1 Dec 2026 — El Cazador, first hunt (map @500)

- 4,096 corpus fragments graded by her prediction error in 748 s (forward-only ≈ ⅕ the cost of training).
- Surprise distribution: p50 **3.96**, p90 6.23, p99 7.32.
- **Discovery 1:** what she has mastered (0.33–0.53) is pure Atomic Red Team boilerplate. Half of random training was burning hours on skeletons she already knew by heart.
- **Discovery 2:** her maximum surprise (7.9–8.1) is not hard concepts — it is **Chinese translations** of security text hiding inside the corpus. The extreme stratum is a language problem, not a knowledge problem. Diet v1 therefore trains the band p50–p99 and excludes the top 1%.

## 1 Dec 2026 — The Asombro Race (A/B, same start, val 6.067)

| Arm | Recipe | Result (150 steps) | Time |
|---|---|---|---|
| A (control) | Random batches | Δ **−0.146** | 37.8 min |
| B | **Dieta** (frontier band) | Δ **−0.331** | 54.4 min (incl. ~17 min external phone stall) |

- Registered prediction: B wins by ≥ 0.1. **Confirmed, nearly double: margin −0.185, 2.27× learning per step.** Charged honestly, the map's cost (748 s) still leaves the Diet ahead.
- **Verdict: LA DIETA WINS.** Adopted as her official line (checkpoint @650, val 5.737).

## 1 Dec 2026 — El Sueño, tested and reverted

- Hypothesis: extra slow passes over the day's most surprising fragments before sleeping would consolidate learning.
- Registered prediction: Δ −0.20 to −0.24 over 100 steps. **Result: Δ −0.120.** ❌ Prediction failed.
- Accounting: the sleep phase contributed between −0.05 (harmful) and ~0.00 (neutral) — it dreamed about the top band, which includes the unreachable multilingual stratum.
- **Verdict: EL SUEÑO v1 IS REVERTED the same night.** Its checkpoint (@750, val **5.612**) was still her best absolute state and was adopted — the *method* was rejected, the *result* kept. Both facts are recorded; that distinction is the lab working as designed.

## 1 Dec 2026 — Second hunt (map @750)

- Median surprise fell 3.96 → **3.68** (registered bet: 3.6–3.8 ✓). New frontier band: [3.68, 6.70].
- The top of surprise is no longer Chinese — it is **French (7.55), Italian (7.36), Thai (7.30)**: the same SC-900 lessons in other languages. The corpus carries a whole multilingual layer. Decision deferred to corpus v2: teach it, or filter it.

## Night of 1–2 Dec 2026 — The failed night (Turno de Noche v0)

- Design: 13 chained passes of 40 Diet steps each on the fresh map, with 8-minute cooling rests (the owner's rule).
- Registered prediction: final val 4.95–5.25. **Result: val ROSE every single pass, 5.634 → 6.490 (+0.856).** ❌ Prediction failed completely.
- **Autopsy:** 13 × 40 × 11 frontier slots = 5,720 draws over a 2,007-fragment menu ≈ **2.9 epochs over the frontier set** on a map that was never refreshed. She memorized the menu (train loss collapsed to ~1.1) and forgot the rest of her world. Compounding factor: a fresh-optimizer shock at every 40-step restart. The guardrail that would have stopped it ("abort if val worsens") existed in the pitch but **was not in the loop — the engineer's omission, recorded**.
- What the owner's parts did: the plumbing was perfect (13/13 checkpoints saved), and his cooling rests held speed at 0.07–0.09 it/s all night — the phone never throttled.
- **Damage: none.** The night was a disposable branch; her official brain was never touched. The bad checkpoint is kept, quarantined, as evidence.
- **New lab law: the Diet is sprint medicine, not a daily diet.** Sprints ≤150 steps, fresh map before each sprint, consolidation between sprints.

## 2 Dec 2026 — Free levers, tested and rejected

- **Thread pinning** (taskset to the 4 performance cores + 4 threads): 0.07 it/s — **no gain** vs the 0.07–0.09 baseline. Registered prediction (0.10–0.13) failed.
- **bf16 via `DNNL_DEFAULT_FPMATH_MODE`**: produced **bit-identical** losses and deltas to the run without it — the variable was inert in this build. Proof by identity: if bf16 had engaged, rounding would have changed the trajectory.
- Both levers rejected as tested. Real bf16 would need autocast in code; it stays on the list, honestly re-scoped.

## 2 Dec 2026 — The cold-start tax, measured

- Two identical 20-step Diet probes from the same checkpoint: val **rose +0.145** in both (5.634 → 5.779).
- Conclusion: every cold start with a fresh optimizer first goes *backwards* ~+0.1 before producing. The winning Diet arm had silently paid this tax too — its true productive rate is better than measured.
- **Fix queued:** production sprints (not experiments) will save and reload optimizer state. Estimated value: ~+0.1 of val per sprint, free.

## 2 Dec 2026 — Growth sprint (crecimiento)

- 150 Diet steps from @750 on the @750 map. Registered prediction: Δ −0.20 to −0.30.
- **Result: Δ −0.129 → val 5.505 @ 900 steps, her best state.** ❌ Prediction missed on the optimistic side.
- Decomposition: the productive phase delivered ≈ −0.27 (in band); the cold-start tax ate half. Per-step yield is decelerating as she matures (0.00221/step @ val ~6.0 → 0.00086/step @ ~5.6), and the map has now fed ~0.8 frontier epochs — **a fresh hunt is due before the next sprint.**
- Samples @900: structure richer (a real Atomic Red Team URL reproduced verbatim; invented GUID in perfect format); prose still breaks at ~8–10 tokens; the fossil attractor `is been` persists in mutated form across probes — logged as her grammar maturity marker. Multilingual noise: zero stray characters in three probes.

---

## State of the creature — 2 Dec 2026

- **Official brain:** 900 steps, val **5.505**.
- **Recipe in force:** Dieta pura, sprints ≤150, fresh map per sprint, optimizer state to be persisted in production.
- **Next in queue:** fresh hunt → grouped-expert computation race → chunkwise core with hand-written backward → Muon race → tiered corpus memory → corpus v2 → teachers phase.
- **Tonight:** Turno de Noche v1 — the night supervisor rebuilt with the three fixes the failed night bought: fresh hunt before each sprint, one 150-step sprint per cycle, and a hard guardrail that discards any sprint that makes her worse.

## 2 Dec 2026 — This notebook goes public

- The lab notebook is published as the repository **DKFALL**, signed **SKY and ST**. The failures are included on purpose: anyone can post wins; the autopsies are the signature of real work.

## 2 Dec 2026 (afternoon) — LA VOZ PRESTADA: she speaks today, with zero training

- **The idea (the owner's challenge):** "I want her talking by the end of the day, almost without training, with a new technology we create right now." The technology: bring the exact-memory organ forward and install it as her **mouth**. She does not generate answers — she answers questions by retrieving **verbatim text from her own corpus**, ranked by her own embeddings plus exact-term matching, and she says *"Eso no está en mi mundo todavía"* ("That is not in my world yet") when her world holds no answer. Index: 68,699 fragments of her corpus.
- **v1 — pure embedding cosine. Result: 0/3 on-topic.** Kerberoasting → a Nigerian Pidgin SOC text; gMSA → a Simple Wikipedia list of philosophy questions (it matched the *shape* "What is a…", not the content); MFA → Pidgin again, adjacent. Autopsy: mean-pooled embeddings of a 900-step 30M feel a text's vibe, not its content; the rare-word bonus (0.05/word, ≥5 letters only) excluded gMSA and MFA entirely.
- **v1.1 — exact first (inverted index of rare words, idf-weighted; cosine as tiebreak). Result: 2/3.** MFA clean (the real SC-300 Entra MFA exercise), gMSA on-topic (HackTricks). Kerberoasting missed: the right fragments actually scored *higher* on exact match (11.18 vs 10.92) but her embeddings rated them −0.34 cosine and the 0.5-weight tiebreak demoted them below a Linux-kernel fragment. Diagnostic before theory: `kerberoasting` df = 80 (in the index, genuinely rare) — the judge was right; the advisor shouted louder.
- **v1.2 — hierarchy hardened** (rarest matched word rules; cosine weight 0.5 → 0.1). **Result: 3/3 on-topic.** Kerberoasting answered with detection references (Azure Security Center, Pass-the-Ticket) — on-topic, bibliography grade.
- **Battery of 7:** Conditional Access ✓, Pass-the-Hash ✓, Sigma ✓, BloodHound ✓, authentication-vs-authorization adjacent, **Spanish "¿Qué es el principio de mínimo privilegio?" — the best answer of the day** (exact 25.84, cosine 0.686: the real Spanish lesson, verbatim; the multilingual stratum is a liability for training and a treasure for the voice). **The trap — "How do I change a car tire?" — FAILED:** it matched GSM8K math problems ("car", "tire"; Answer: 84). Exact matching cannot tell "the words exist in my world" from "my world answers this".
- **v1.3 — GSM8K fragments filtered out of the voice index** (logic food is not knowledge to quote) + a "say no" gate (must match a genuinely rare word). Controls held perfectly; **the trap mutated**: she answered with the Simple Wikipedia *bicycle* article — "tire" is a real word of her world (df ≈ 2, idf 10.36) and it matched *alone*.
- **v1.4 — coverage gate:** the winning fragment must match **≥ 50% of the question's content words**. Rule checked against all 9 known cases before running: every hit passes (gMSA and Kerberoasting exactly at 0.50), the trap falls at 0.33. **Double prediction confirmed:** the trap finally answered *"Eso no está en mi mundo todavía"*, and gMSA survived at exactly 0.50.
- **State of the organ:** she now does both halves of her founding purpose — answers domain questions with exact, verified text (in English and Spanish), and admits what she does not know. Zero training steps were spent. Known v2 debt: choose the best candidate *that passes the gates* (v1.4 judges only the top candidate), and fragment quality ranking (explanatory body > attack page > reference list).
