<!-- Source: the paper's full text (Information Technology and Control 54(1), 2025). The
     accuracies in the table are the bar labels of Figure 9. The two "about" values for
     Mistral-7B are read from the charts of Figures 10 and 11, which print no numbers. -->

Can one person, on a small budget, make a language model better at a particular area of mathematics? This paper generates question-and-answer data for linear algebra and abstract algebra on a synthetic-data platform, fine-tunes one large and four small language models on it, and measures both the gain in accuracy and the cost.

## The problem

Adapting a language model to a domain is usually limited by data and computing power: collecting and cleaning a dataset takes time, and fine-tuning at scale is expensive. Meanwhile general-purpose models still slip on mathematical questions. The paper asks whether AI-generated data, with the solution steps written out, is enough to fine-tune a model for mathematical question answering at a price an individual can pay.

## The approach

- **Data.** Three datasets were generated on the Gretel.ai platform from hand-written prompts and examples: about 5,000 question–answer pairs on linear algebra theorems, 3,000 on abstract algebra, and a set of linear algebra calculation problems. Every answer includes the reasoning steps, in the manner of chain-of-thought, and formulas are written in LaTeX. Generation took about three hours on the platform's free tier.
- **Models.** GPT-3.5-Turbo was fine-tuned through the OpenAI API, once on the abstract algebra data alone and once on all three datasets together. Four small open models (Llama-2-7B, Llama-2-13B, Mistral-7B-v0.1 and Bloom-7B1) were fine-tuned with LoRA through Hugging Face AutoTrain.
- **Evaluation.** Accuracy was measured before and after fine-tuning on four benchmarks: MMLU abstract algebra, Linear Algebra QA, the linear algebra questions of TheoremQA, and a set of eigenvalue and determinant problems that the paper calls MATH Linear Algebra. GPT-4 judged whether a model's answer agreed with the reference answer.

## Results

| Benchmark | GPT-3.5-Turbo | Fine-tuned on abstract algebra | Fine-tuned on all data |
| --- | --- | --- | --- |
| MMLU abstract algebra | 22.00 | 23.00 | 26.00 |
| Linear algebra theorems (TheoremQA) | 9.62 | 17.31 | 25.00 |
| Linear algebra calculations (MATH) | 8.60 | 8.90 | 10.65 |
| Linear Algebra QA | 31.84 | 34.98 | 24.22 |

Accuracy (%).

- Fine-tuning on all the synthetic data raised GPT-3.5-Turbo on three of the four benchmarks. The largest gain is on linear algebra theorems, from 9.62% to 25.00%. On Linear Algebra QA, however, this model scored lower than the original.
- The model fine-tuned on abstract algebra alone improved on the linear algebra benchmarks as well. The authors' explanation is that abstract algebra teaches structures that linear algebra shares: a vector space, for example, can be regarded as a group.
- All four small models improved. Mistral-7B gained the most: from 14.80% to about 27% on Linear Algebra QA, and from 1.95% to about 8% on the calculation benchmark. It was already ahead of the larger Llama-2-13B before fine-tuning, so model size is not the only thing that counts.
- The costs are small: 5.53 US dollars to fine-tune GPT-3.5-Turbo, 0.96 dollars and 32 minutes for Llama-2-7B, 3.15 dollars and 105 minutes for Llama-2-13B, 1.05 dollars and 31 minutes for Mistral-7B, and 1.05 dollars and 35 minutes for Bloom-7B1.

## Takeaways

Synthetic data with worked solutions is a cheap way to adapt a language model to a mathematical domain, and the choice of base model matters as much as the data: the best small model made the largest gain for about a dollar. The authors also state the limits. Generated data can carry the biases of the models that produced it, the platform exposes few settings to control it, and a fine-tuned model can still give wrong solutions, so its answers need checking. The next steps named in the paper are more areas of mathematics and more capable base models.
