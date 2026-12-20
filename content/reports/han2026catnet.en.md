<!-- Source: the paper's abstract only (content/publications.yaml); the full text was not at
hand. There are no method details or numbers beyond the abstract. Rewrite this report from the
paper when it is available. -->

CAT-Net generates the text of a medical report from a medical image. It combines transformer encoders with a Triple-LSTM network. The abstract above calls the model CA-TriNet, short for Co-Attention Triple-LSTM Network.

## The problem

Writing a medical report takes specialist knowledge, and general-purpose large models often fail to capture it accurately. Medical data are also repetitive and similar from one case to the next. That makes it hard for a model to extract meaningful features, and it tends to overfit.

## The approach

CAT-Net joins transformer architectures with a multi-LSTM network. It has two modules:

- **Co-Attention module.** It links a vision transformer with a text transformer, so that medical images that resemble one another are told apart better. An adaptive weight operator picks up image labels with minor similarities and amplifies them.
- **Triple-LSTM module.** It refines the generated sentences, using targeted objects in the image.

## Results

The model is evaluated on three public datasets. According to the abstract, it outperforms state-of-the-art models in overall ability, and on some metrics it also outperforms pre-trained large language models. This overview follows the abstract, which reports no numbers.
