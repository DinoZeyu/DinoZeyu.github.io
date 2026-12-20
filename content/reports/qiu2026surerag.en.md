<!-- Source: the paper's full text, arXiv:2605.03534v2. -->

SURE-RAG is a checking layer for retrieval-augmented generation (RAG). Given a question, a candidate answer and the retrieved passages, it decides whether the passages support the answer, refute it, or are not enough to tell. The system answers only in the first case.

## The problem

A retrieved passage can be on topic and still fail to justify the answer. It may name the right entity without stating the relation that is needed, or cover one step of a multi-hop question while another step is missing. Relevance is not sufficiency.

The usual verifier scores every passage on its own and then pools the scores, and both common pooling rules break down here. Taking the maximum over-answers when one passage looks supportive but a required hop is absent. Taking the mean dilutes a single decisive refutation among neutral passages. Whether the evidence suffices is a property of the whole retrieved set.

## The approach

- **Pair-level verifier.** A DeBERTa-v3-base cross-encoder reads each (claim, passage) pair and outputs probabilities for support, refute and neutral.
- **Answer-level aggregation.** These distributions are summarized in four interpretable blocks of features: coverage (the fractions of claims that are supported, refuted or left open), relation strength (the strongest support, the strongest refutation, the mean neutrality), uncertainty (entropy, disagreement between passages, conflict between support and refutation) and, optionally, the retriever's confidence. A logistic regression over these features gives the three-way decision.
- **Selective answering.** A selective score is the probability of "supported" minus an uncertainty penalty. The system answers only when the label is "supported" and the score clears a threshold, and abstains otherwise. The calibration, the threshold and the weight of the penalty are fitted on the development split.

The pooling baselines use the same pair verifier, so the comparison isolates what the aggregation adds.

## Experiments and results

The main benchmark, HotpotQA-RAG v3, is built from HotpotQA: 4,026 examples in 900 question groups under five evidence conditions (full, partial, hard-insufficient, irrelevant, and naturally refuted, where the answer is perturbed and the original evidence kept). Constructed benchmarks can leak shortcuts, so the evaluation also includes shortcut baselines, counterfactual evidence swaps, runs without the construction-derived retrieval scores, and audits by GPT-4o.

| Verifier | Macro-F1 |
| --- | --- |
| DeBERTa, max-pooling | 0.5948 |
| DeBERTa, mean-pooling | 0.6516 |
| GPT-4o as judge (438 matched examples) | 0.7284 |
| Concat cross-encoder | 0.8888 |
| SURE-RAG | 0.8951 |
| SURE-RAG, calibrated | 0.9075 |

- SURE-RAG is far ahead of pooling over the same verifier, and on par with a cross-encoder that reads all the evidence at once, while its feature blocks can still be inspected one by one.
- Selective answering lowers the risk when the system answers few questions. At 30% coverage the share of unsafe answers is 0.1642, against 0.2588 for mean-pooling, a 37% relative reduction. At 50% and 70% coverage the advantage narrows and then disappears.
- The result does not depend on retrieval metadata. Macro-F1 is 0.8370 without the retrieval scores and 0.8347 with BM25 scores in their place. The strongest shortcut baseline, word overlap alone, reaches 0.68 of SURE-RAG's Macro-F1, so the benchmark is controlled but not free of shortcuts.
- On HaluBench, a benchmark of naturally occurring hallucinations, the ranking reverses: GPT-4o reaches 0.7389 unsafe-F1 and SURE-RAG 0.3343.

## Takeaways

Sufficiency has to be judged over the evidence set, and on a controlled benchmark a small, auditable aggregator over pair-level signals does this as well as an end-to-end encoder. The reversal on HaluBench marks the limit: verifying sufficiency under controlled conditions and detecting hallucinations in natural text are different problems. The paper also notes that its validation covers short answers only, that refutations built by swapping entities carry some noise, and that real RAG logs and long-form answers remain to be tested.
