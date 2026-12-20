<!-- Source: the paper's full text, arXiv:2509.23617v1. The "best other model" column of the
table, the range of the Dice scores and the count for the cross-dataset tests are read from
the paper's Tables 1 and 2. -->

BioVessel-Net extracts the main retinal vessels from optical coherence tomography angiography (OCTA) images without any labeled data. It does not classify pixels. It describes the vessels as a graph of centerline points, each with a radius, and keeps those whose radius passes a threshold taken from vessel statistics. The paper also releases RetinaMix, a dataset of 2D and 3D OCTA images.

## The problem

Changes in the retinal blood vessels are biomarkers for glaucoma and other eye diseases. OCTA shows these vessels non-invasively and in depth, but measuring them reliably is still difficult. Most segmentation models are supervised, so they depend on large sets of manual annotations. For OCTA such annotations are very hard to produce: vessel patterns are irregular, capillary networks are dense and intersecting, and labels from different clinicians do not always agree.

The paper starts from another observation. Retinal vessels follow statistical regularities, and the way the radius changes along the branches can tell main vessels from capillaries. Segmentation can then work on the radius and not on a pixel-by-pixel mapping.

## The approach

BioVessel-Net has two parts:

- **Vessel structure refinement.** A vessel network is written as a set of centerline points, each with its 3D coordinates and its local radius. The Space Colonization Algorithm produces such a structure, and a generator turns it into a representation with the contrast and noise of real OCTA images. The generator comes from CycleGAN with two changes: the inverse generator is removed and a segmentation consistency loss is added, so that adversarial training adapts the appearance and leaves the vessel topology as it is.
- **Segmentor.** No segmentation network is trained. The points form a graph in which neighboring points are connected and every edge carries the radius as its weight. Points whose radius is below a fixed fraction of the largest radius are removed. A depth-first search then starts at the optic disc, follows the thicker vessels first and stops when no remaining segment meets the threshold. What it has visited is the main vessel tree; capillaries and noise are left out.

The threshold is the key parameter. The authors derive it from the radius statistics of the images. The values they compute for the three datasets are 0.2011, 0.2102 and 0.1982 of the largest radius, and they fix it at 0.2. They also point out that this agrees with the capillary coverage of about 18–26% reported in the ophthalmology literature, which gives the threshold a biological reading.

## The RetinaMix dataset

RetinaMix has 550 OCTA images, 2D and 3D, from 250 subjects. Both eyes of each subject were imaged, between 2023 and 2024. The subjects are 48.8% male and 51.2% female; 80.4% are white, 14.6% Black, and the rest Asian or from other groups, which is the mix of the local glaucoma clinic. The images come from an Intalight device and show vessel boundaries and capillaries more clearly than OCTA-500 and ROSE, the two public datasets used beside it. The 3D part stores the coordinates and radius of every point. The 2D annotations, which the evaluation needs, were made and verified by two glaucoma specialists.

## Experiments and results

BioVessel-Net is compared with 21 other models: convolutional and transformer segmentation networks, SAM and MedSAM, self-supervised and universal frameworks, GAN-based methods, and OCTA-Net, which was designed for OCTA. The test sets are RetinaMix, OCTA-500 and ROSE, at fields of view of 6 mm and 3 mm. All results are averages over ten-fold cross-validation.

| Test set | Best other model | BioVessel-Net |
| --- | --- | --- |
| RetinaMix, 6 mm | 96.68 (OCTA-Net) | 99.41 |
| RetinaMix, 3 mm | 96.64 (U-Net++) | 98.66 |
| OCTA-500, 6 mm | 97.65 (U-Net++) | 99.21 |
| OCTA-500, 3 mm | 98.94 (MedSAM) | 99.42 |
| ROSE, 3 mm | 97.94 (U-Net and OCTA-Net) | 99.19 |

IoU (%). The Dice scores of BioVessel-Net on the same five test sets lie between 99.33 and 99.71.

- **Across datasets.** When the model is trained on one dataset and tested on another, its IoU stays between 97.38 and 99.58. It is the highest of all models in seven of the eight combinations; in the eighth, CauSSL is slightly ahead (99.12 against 98.87).
- **Both parts matter.** On RetinaMix at 6 mm, the original CycleGAN with the depth-first search reaches an IoU of 96.23, and the modified CycleGAN with MedSAM, the best of the trained segmentors, reaches 95.33. The full model reaches 99.41.
- **The threshold.** Accuracy peaks at 0.2. At 0 nothing is filtered, and at 1 only the starting points pass.
- **Cost.** The depth-first search has no parameters and needs neither labels nor training. Its inference time is 0.018 ms on a CPU, against 21 ms for U-Net and 425 ms for MedSAM. The GAN is the only part that is trained.

## Takeaways

A prior taken from vessel statistics can stand in for pixel-level labels when the task is to segment the main vessels, and the rule it leaves behind, a radius threshold, is one a clinician can read. The authors name the limits themselves. The evaluation covers the main vessels and not the full capillary network, which is harder, above all in diseased eyes. RetinaMix is small next to population-scale collections, and other devices and clinical settings have not been tested. The threshold of 0.2 still needs clinical confirmation on a larger scale.
