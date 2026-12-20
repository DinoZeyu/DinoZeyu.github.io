<!-- Source: the paper's abstract only (content/publications.yaml); the full text was not at
hand. There are no method details or numbers beyond the abstract. Rewrite this report from the
paper when it is available. -->

MaBoost is a model for detecting delayed trading violations, a disclosure-compliance task in financial markets. It pairs a Mamba-based state space encoder, which reads the trading history as a sequence, with gradient boosted decision trees, which make the decision.

## The problem

Timely disclosure is essential to keeping financial markets fair. Detecting delayed trading violations at scale remains a hard sequential prediction problem.

## The approach

MaBoost splits the task into two steps:

- **Sequence representation.** A Mamba-based structured state space encoder reads the historical trading sequence. It captures long-range temporal dependencies and models the patterns of behavior over time that go with delayed disclosures. Its output is a compact representation of the sequence.
- **Decision.** An XGBoost classifier takes this representation and learns the nonlinear decision boundaries of violation detection.

Learning the temporal representation is thereby decoupled from optimizing the decision. The model captures the sequential behavioral signals and keeps strong discriminative ability on a rule-based compliance task.

## Results

According to the abstract, MaBoost achieves consistently better and balanced performance in delayed trading violation detection than traditional statistical models and deep sequence models. This overview follows the abstract, which reports no numbers.
