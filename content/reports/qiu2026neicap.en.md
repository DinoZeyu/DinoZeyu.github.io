<!-- Source: the main text of the paper, arXiv:2605.26663v2 (the appendices were not used). -->

A fact-verification model has to answer "Not Enough Information" (NEI) when the evidence does not settle a claim. This paper shows that the way a benchmark builds its NEI examples decides what a model learns from them, and proposes NEI-CAP, a protocol that records that construction and tests for it.

## The problem

NEI means that the evidence at hand neither supports nor refutes the claim. To create such examples, a benchmark has to supply "insufficient" evidence, and there are many ways to do so: an empty placeholder, an unrelated passage, a retrieved passage that shares many words with the claim but misses the point, or a sentence from the cited paper that is not the rationale. All of them receive the same label. A model trained on the easy kinds can learn to spot absence, format or topic mismatch, which has little to do with judging whether related evidence is sufficient. An aggregate NEI score does not show which of the two the model has learned.

Earlier work on artifacts in fact verification looked at the claim side. This paper looks at the evidence side.

## The approach

NEI-CAP attaches to every NEI example the construction family that produced it, together with a group identifier that keeps all variants of a claim in the same split. The model never sees these two fields; they serve auditing, splitting and reporting. The protocol has five steps: construct the families, audit each one for shortcut features, validate the hard cases by human adjudication, stress-test models by training on one construction and testing on the others, and report the results per family.

The families are of two kinds. The shortcut-prone ones are the placeholder, the random irrelevant passage and the position-biased non-rationale. The hard ones keep the evidence related to the claim but incomplete: the BM25 near-miss and the cited non-rationale, with same-document, fixed-claim and missing-hop variants as further diagnostics.

The protocol is applied to SciFact, with FEVER and HoVer as external controls. Across the variants only the NEI evidence changes: every test variant contains 76 Support, 40 Refute and 61 NEI examples. Two annotators adjudicated the candidate hard examples (94.8% agreement on whether an example is valid NEI, κ = 0.743), and 89.2% of 250 BM25 and cited candidates were found to be valid NEI.

## Results

- **A matched score does not transfer.** A DeBERTa verifier trained on placeholder NEI scores an NEI-F1 of 1.000 on placeholder NEI and 0.000 on BM25 near-miss and on cited non-rationale NEI. RoBERTa and SciBERT show the same pattern, in all five seeds each.
- **The failure is confident misclassification.** On 54 human-adjudicated hard NEI examples, placeholder training gives a recall of 0.000, with 87% of the examples labeled Support. Training on random irrelevant evidence gives 0.216, and training on BM25 near-misses 0.691.
- **Mixed training helps but does not settle it.** A balanced mixture of all five families reaches a recall of 0.915 on the human-adjudicated set and an NEI-F1 of about 0.80 on the two hard families, and performance still differs from family to family.
- **Fine-tuning can remove robustness.** Qwen2.5-7B-Instruct handles hard NEI zero-shot (NEI-F1 0.793). After LoRA fine-tuning on placeholder NEI alone this falls to 0.054, averaged over five seeds. Fine-tuning on mixtures that include hard NEI keeps it above 0.81.
- **Other datasets show the same pattern.** On FEVER and HoVer, a placeholder-trained baseline scores 1.000 on placeholder NEI and 0.000 on BM25 NEI (FEVER) or missing-hop NEI (HoVer).
- **The effect is not confined to NEI.** With the claim held fixed (114 pairs), replacing the reference evidence by insufficient evidence lowers the model's confidence in the reference Support or Refute label. The construction therefore affects the whole three-way task.

## Takeaways

What the paper recommends is a reporting practice and not a new model. A report should say how the NEI examples were built, audit them for shortcuts, state which hard examples were validated by people, give per-family and worst-family scores beside any aggregate, give the rates of false Support and false Refute, and name the training regime. As a minimum, a benchmark should keep one shortcut-prone family as a control and one human-validated hard family, which carries the claims about competence.

The authors state the limits: the strongest evidence comes from SciFact, the held-out human-adjudicated split is small (54 examples), and the decoder evidence covers one model and one adaptation method.
