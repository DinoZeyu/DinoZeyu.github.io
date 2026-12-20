<!-- Source: the paper's full text, arXiv:2510.10037v1. -->

DA-SPL writes a glaucoma diagnostic report from a fundus photograph. It pairs an attention-based image encoder with LSTM decoders, and adds a module that checks the generated text against the diagnostic labels, so that the report states the clinically important findings and does not repeat itself.

## The problem

AI for glaucoma has mostly been computer vision: screening for the disease, segmenting retinal structures, predicting progression. Such systems return a score or a segmentation map, and not the reasoning an ophthalmologist would write down. Generating the report itself has advanced for chest X-rays but hardly for glaucoma. Paired images and expert reports are scarce, and general captioning models tend to produce redundant text that gives too little weight to the findings that matter, such as optic disc cupping and retinal nerve fiber layer defects.

## The approach

DA-SPL is an encoder–decoder model with three parts:

- **Dual-attention mechanism.** The encoder is a ConViT, a vision transformer with gated positional self-attention. Its multi-head attention is re-weighted in two ways: every head has a learnable weight, and every head is also compared, by cosine similarity, with the most important head of the batch. The two weights together strengthen the heads that respond to pathological cases and weaken those that respond to normal anatomy.
- **Parallel-LSTM network.** One LSTM encodes the attended image features and two more decode the report word by word. Each decoder has its own cross-entropy loss against the reference report.
- **Label enhancement module.** The diagnostic labels are treated as the keywords of a report. A multi-label classifier reads the generated text, not the image, and its loss pushes the generator toward reports that contain the right disease-relevant terms.

The three losses are combined in a weighted sum.

## Experiments and results

The model is trained and tested on a public glaucoma dataset in which every fundus image comes with structured findings (optic disc size, cup-to-disc ratio, the ISNT rule and others) and a free-text description. It is compared with five report-generation models (CNN-RNN, CNN-LSTM, CaptionNet, AoANet and JE-TriNet), evaluated by ten-fold cross-validation, and with GPT and Llama models fine-tuned through a vision adapter.

| Model | BLEU-1 | BLEU-4 | ROUGE-L | CIDEr |
| --- | --- | --- | --- | --- |
| JE-TriNet, the strongest earlier model | 54.38 | 17.93 | 44.87 | 61.84 |
| GPT-4o, the strongest language model | 52.94 | 17.86 | 44.45 | 61.23 |
| DA-SPL | 56.97 | 18.74 | 45.08 | 62.44 |

- DA-SPL is best on five of the six reported metrics. On BLEU-3, JE-TriNet is slightly ahead (25.49 against 25.14).
- Every component raises the scores as it is added. The dual-weight attention on the ConViT backbone does better than single-weight attention, and better than a ViT backbone.
- Structured findings are a strong second input. CIDEr is 43.72 with the image alone, 52.18 with the image and the text, 58.03 with the image and the structured findings, and 62.44 with all three.
- The attention re-weighting carries over to other models: added to each of the five baselines, it improves all of them.

## Takeaways

Checking a generated report against the labels it should mention is a direct way to keep a captioning model on the clinically relevant content. The reports DA-SPL generates are shorter and simpler in wording than the references. The authors plan to enlarge and release the glaucoma corpus, to bring language models into the diagnostic reasoning, and to run clinical validation studies.
