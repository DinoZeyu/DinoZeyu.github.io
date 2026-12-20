<!-- Source: the paper's full text, arXiv:2508.03750v2. -->

GlaBoost predicts glaucoma risk from three kinds of evidence at once: the fundus photograph, the structured measurements of an eye examination, and the clinician's written description. All three are turned into features and classified by gradient-boosted trees, so the model can also show which findings its decisions rest on.

## The problem

Glaucoma is a leading cause of irreversible blindness, and it is diagnosed from mixed evidence: fundus images, anatomical measurements such as the cup-to-disc ratio, and an expert's description of the optic nerve head. Most AI systems for glaucoma are convolutional networks that read the image alone. They leave out the biomarkers and notes that ophthalmologists rely on, and they say little about why a case was flagged, which limits both accuracy and clinical trust.

## The approach

GlaBoost builds one feature vector per case from up to four sources:

- **Structured biomarkers** read from the clinical report, such as optic disc size and cup-to-disc ratio. Categories are one-hot encoded and a missing value is kept as a category of its own.
- **Image features** from a ResNet-152 pretrained on ImageNet, with its convolutional layers frozen.
- **Text features** from a frozen mBERT language model, which encodes the free-text description of the neuroretinal rim.
- **Optionally, the annotator's preliminary judgment**: a risk tier and a self-rated confidence. These are auxiliary inputs and never labels, and the paper reports results with and without them.

The features are concatenated and classified by XGBoost. The importance of each input feature can then be read from the trained trees.

## Experiments and results

Two datasets are used. The public one pairs fundus images with clinical reports in JSON. The private one comes from clinical OCT reports at UT Southwestern Medical Center: 16 biomarkers of the retinal nerve fiber layer (RNFL), the optic nerve head and the ganglion cell complex (GCC) for each eye, with diagnoses given by two board-certified glaucoma specialists. The baselines are classical machine-learning models, sequence models, vision models, dual-stream multimodal networks, and large language models of the GPT, DeepSeek and Llama families, fine-tuned with a classification head.

- With all modalities, GlaBoost reaches 98.36% accuracy (F1 98.71) on the public dataset and 98.96% (F1 98.91) on the private one. The best dual-stream multimodal network reaches 97.03% and 97.43%, and the best fine-tuned language model 97.94% and 96.34%.
- Models that see only the image are also very accurate on these datasets (the two vision transformers reach 100%), but they cannot tell which clinical findings a prediction rests on. The paper's case for GlaBoost is accuracy together with that explanation.
- On the private dataset the modalities complement each other: 95.21% accuracy from the biomarkers alone, 95.42% from the image alone, and 98.96% from both.
- The feature importances agree with clinical practice. On the public dataset the three leading features are the ISNT rule (0.518), the cup-to-disc ratio (0.214) and rim thinning (0.202). On the private dataset they are superior RNFL thickness (0.342), the horizontal cup-to-disc ratio (0.311) and average GCC thickness (0.172).

## Takeaways

For a diagnosis that clinicians make largely from structured findings, a tree model over fused features can outperform deep multimodal networks and remain inspectable. The authors name what is still open: image encoders pretrained on ophthalmic data, a biomedical language model in place of the general-purpose one, calibrated output probabilities for risk tiers, and validation on external cohorts from several sites.
