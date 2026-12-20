<!-- Sources: the paper's abstract, the authors' talk on the paper, and the README of the
     code repository (its note on how the gold sets were selected). The result numbers are
     those of the talk; check them against the published version when it is at hand. -->

GCL trains a classifier on data that cannot be fully trusted. A small set of trusted "gold" samples is used to build an evaluator that is then frozen, and this evaluator, not the model being trained, decides how much each training sample may change the model.

## The problem

Real training sets contain wrong labels, degraded inputs (blur, low brightness, sensor noise), or both. Standard training gives every sample the same say in the gradient, so the network ends up fitting the bad samples as well. Most remedies, such as robust losses, loss correction, small-loss sample selection, co-training and meta-learned reweighting, judge the reliability of a sample with the same training process that learns from it: by its own loss, or by a second network trained on the same data. When the supervision is corrupted, that judgment can drift in the direction of the corruption.

GCL takes the judgment out of the training loop. Reliability is assessed by a reference model that never sees the mixed-quality data.

## How GCL works

1. **Gold set.** An external judge scores clean image–label pairs for reliability (GPT-4o-mini in the experiments; expert annotation or rule-based checks could take its place). The highest-scoring pairs of each class form the gold set and the rest becomes the training set, so the two share no sample.
2. **Reference model.** A model trained on the gold set alone has two uses: it initializes the learner, and a frozen copy of it becomes the evaluator.
3. **Gold-consistency score.** For each training sample, the frozen evaluator combines two signals: the probability it assigns to the sample's observed label, and the cosine similarity between the sample's features and the gold prototype of that class (the mean feature of its gold samples). A coefficient β sets the balance between the two.
4. **Critical controller.** A smooth, tanh-shaped function turns the score into a gradient weight between zero and one. The weight is never negative, so an unreliable sample is down-weighted or ignored, and is never used to push the model against its own label.
5. **Gold stability loss.** Every update also includes the learner's loss on a mini-batch of gold data, which keeps the learner anchored to trusted knowledge while it adapts to the mixed data.

Labels are never rewritten, no noise transition matrix is estimated, and there is no bilevel optimization. The added cost is one forward pass of the frozen evaluator per mini-batch.

## Experiments and results

The experiments use two image datasets, STL-10 (10 classes) and Flower-102 (102 classes). The gold sets hold 3,120 and 1,204 images; the code repository documents how they were selected. The training set of each dataset is corrupted in seven ways: label shuffling (20% of the labels), Gaussian blur, reduced brightness, additive Gaussian noise, and each of these three feature corruptions combined with label shuffling. The test set stays clean. Every method uses the same three-block CNN, and accuracy is averaged over three seeds.

| Corruption of the training set | STL-10 | Flower-102 |
| --- | --- | --- |
| Label shuffling | 62.06 → 71.86 | 47.28 → 57.81 |
| Gaussian blur | 25.53 → 63.62 | 41.03 → 57.75 |
| Reduced brightness | 67.21 → 73.19 | 43.86 → 62.25 |
| Gaussian noise | 43.94 → 67.36 | 50.46 → 62.19 |
| Blur + label shuffling | 25.47 → 63.60 | 38.08 → 52.60 |
| Brightness + label shuffling | 60.04 → 70.40 | 34.82 → 55.83 |
| Noise + label shuffling | 44.44 → 66.72 | 44.19 → 56.26 |
| Trained on clean data | 69.31 | 55.96 |

Accuracy on the clean test set (%): the same network trained on the corrupted set without GCL → with GCL.

- GCL improves on noisy training in all 14 settings, by 18.1 percentage points on average. The gain is largest where the corruption hurts most: with blur on STL-10, accuracy returns from about 25% to about 64%.
- In every setting GCL recovers more than 80% of the accuracy lost to the corruption, and in 8 of the 14 it ends above the model trained on clean data.
- In the ablation, removing the gold stability loss lowers accuracy in all 14 settings, by 6.4 points on average, more than removing any other component. Dropping one of the two consistency signals costs less (2.9 points without the prediction term, 1.2 without the prototype term), and the two together do better than either alone in most settings.

## Takeaways

Deciding how far to trust a sample and learning from it are two jobs, and GCL gives them to two models. A frozen evaluator built from a small trusted set, a non-negative weight and an anchor to the gold data recover most of what corrupted supervision costs, inside one ordinary training loop. The directions the authors name for future work are building gold sets at scale, refining the trusted reference during training, and extending the idea to multimodal learning, foundation-model adaptation and federated learning.
