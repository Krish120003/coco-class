# 4AL3 Final Project

## Task

**Image Label Correctness Classification**

### Overview

Our project proposes building an ML model that classifies an image and label pair as relevant or irrelevant.

### Significance

Image labels, specifically ALT text on images on the web, are key to increasing accessibility. It’s easy to detect when ALT text is missing, but there is no reliable way to identify if an image is labeled incorrectly (e.g., an image of a _horse_ labeled as a _cat_).

### Challenge

We aim to build a model that processes multi-modal, non-numeric inputs — images and text — and outputs a binary classification. This requires research into methods for embedding both formats into numerical space before classification.

## Task Definition

We will use the **COCO (Common Objects in Context)** dataset ([https://cocodataset.org/](https://cocodataset.org/)), which provides image-caption pairs. Using this dataset, we will create our own labeled corpus:

- **RELEVANT (CORRECT)**: True image-caption pairs from COCO
- **IRRELEVANT (INCORRECT)**: Randomly shuffled image-caption pairs

### Input / Output

- **Input:** Image and Text Label
- **Output:** Binary classification — _CORRECT_ or _INCORRECT_

## Problem Motivation

Incorrect ALT text causes accessibility barriers. A reliable automated system to validate ALT text would significantly improve screen reader accuracy and inclusivity on the web.

The main challenges include:

- Handling vast variability in visual content and label specificity.
- Supporting multiple valid label descriptions (e.g., _apple_, _red apple_, _gala apple_).
- Converting image and text data into compatible embeddings for classification.

## Data

We will use the **COCO dataset**, which includes:

- 330K images
- 200K labeled with 5 captions each

### Dataset Augmentation

To create _negative_ examples, we will randomly pair images with captions unrelated to their true labels.  
We chose COCO for its high-quality, human-annotated labels, Creative Commons license, and academic use permissions.

We may begin with a subset for feasibility validation before scaling up to the full dataset.

### Example Pairs

- **RELEVANT:** Two examples of correct image-caption pairs
- **IRRELEVANT:** One example of mismatched image-caption pair

## Proposed Solution

We propose a **binary classifier** that determines image-caption relevance using neural embeddings for both modalities.

### Approach Options

#### **Figure A – Word2Vec + CNN**

- Encode captions using [Word2Vec (Mikolov et al., 2013)](https://arxiv.org/pdf/1301.3781)
- Encode images using a contrastive learning model inspired by [AlexNet (Krizhevsky et al., 2012)](https://proceedings.neurips.cc/paper_files/paper/2012/file/c399862d3b9d6b76c8436e924a68c45b-Paper.pdf)
- Combine these embeddings via a small neural network to predict relevance.

#### **Figure B – CLIP-based**

- Use pretrained [CLIP (Radford et al., 2021)](https://arxiv.org/pdf/2103.00020) to obtain embeddings for image and text.
- Train a lightweight neural model to predict relevance from the paired embeddings.

Both architectures embed image and text into a shared semantic space, enabling effective binary classification via a cross-entropy loss.

### Training Details

We will experiment with hyperparameters (batch size, learning rate, optimizer, etc.) to optimize performance.

## Evaluation Strategy

We will generate a balanced dataset of _RELEVANT_ and _IRRELEVANT_ pairs.  
The test split will be 20% of the data.

### Metric

- **Primary:** Accuracy
- **Reasoning:** Since negative samples are synthetically generated, the dataset will be balanced, making accuracy an appropriate measure.
- **Optional Metrics:** Precision, Recall, F1-score (for comparison).

## Libraries

- **PyTorch / Torchvision** — Deep learning and image handling
- **NumPy** — Data manipulation
- **scikit-learn** — Utilities and dimensionality reduction (PCA/t-SNE)
- **Matplotlib** — Visualization

## Inspiration

### Dataset Observation

While reviewing Google’s _Conceptual Captions_ dataset (3.3M images), we noticed inconsistent captions (e.g., a bridge labeled “... and local people to deliver a new bridge”), inspiring this project.

### Research Motivation

[McEwan & Weerts (2007)](https://doi.org/10.14236/ewic/HCI2007.64) identified poor ALT text compliance as a major accessibility issue in web development. This reinforced our desire to build a system that could automatically detect and improve caption relevance.

## Sources

- Krizhevsky, A., Sutskever, I., & Hinton, G. E. (2012). _ImageNet classification with deep convolutional neural networks._ NeurIPS 25. [Link](https://proceedings.neurips.cc/paper/2012/file/c399862d3b9d6b76c8436e924a68c45b-Paper.pdf)
- Lin, T.-Y. et al. (2014). _Microsoft COCO: Common Objects in Context._ ECCV. [Link](https://cocodataset.org/)
- Mikolov, T. et al. (2013). _Efficient estimation of word representations in vector space._ arXiv:1301.3781. [Link](https://arxiv.org/pdf/1301.3781)
- Radford, A. et al. (2021). _Learning transferable visual models from natural language supervision._ arXiv:2103.00020. [Link](https://arxiv.org/pdf/2103.00020)
- McEwan, T., & Weerts, B. (2007). _ALT text and basic accessibility._ HCI 2007. [DOI](https://doi.org/10.14236/ewic/HCI2007.64)
