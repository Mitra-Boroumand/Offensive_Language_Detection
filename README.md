# Offensive Language Detection

![Python](https://img.shields.io/badge/Python-3-blue)
![NLP](https://img.shields.io/badge/Field-NLP-purple)
![Status](https://img.shields.io/badge/Type-Academic%20Project-orange)

A Natural Language Processing project that automatically detects **offensive language** in text. It classifies short texts, such as social media posts, as **offensive** or **not offensive**.

This project was developed as part of the MSc in **Language Technologies and Digital Humanities** at the **University of Turin**, Italy.

---

## Table of Contents

- [Overview](#overview)
- [Task](#task)
- [Approach](#approach)
- [Getting Started](#getting-started)
- [Ethical Considerations](#ethical-considerations)
- [Future Work](#future-work)
- [Author](#author)

---

## Overview

Offensive language online, including insults, threats, profanity, and hate speech, is a serious problem for online communities. The volume of content is too large for human moderators to review alone, so automatic detection has become an important task in NLP.

This repository explores how computational methods can identify offensive content. It combines linguistic analysis with machine learning.

---

## Task

The task is framed as **binary text classification**:

| Label | Meaning |
|-------|---------|
| **Offensive** | The text contains insults, threats, profanity, or other offensive language |
| **Not Offensive** | The text contains no offensive language |

---

## Approach

The project follows a standard NLP pipeline:

1. **Data exploration:** analyzing the dataset, its class distribution, and typical examples
2. **Text preprocessing:** cleaning and normalizing the text (lowercasing, handling mentions, URLs, and punctuation, tokenization)
3. **Feature extraction:** turning text into numerical representations a model can learn from
4. **Model training:** training classifiers to tell offensive from non-offensive text
5. **Evaluation:** measuring performance with accuracy, precision, recall, F1-score, and a confusion matrix

Offensive-language datasets are usually imbalanced, with far fewer offensive examples. For that reason, the **F1-score** is a more reliable measure than accuracy alone.

---

## Getting Started

### Clone the repository

```bash
git clone https://github.com/Mitra-Boroumand/Offensive_Language_Detection.git
cd Offensive_Language_Detection
```

### Set up the environment

```bash
python -m venv venv
source venv/bin/activate        # On Windows: venv\Scripts\activate
```

Install the Python libraries imported in the project files, for example:

```bash
pip install pandas numpy scikit-learn nltk matplotlib jupyter
```

### Run

Open the project files and run them in order. To work with notebooks:

```bash
jupyter notebook
```

---

## Ethical Considerations

Automatic detection of offensive language affects real people, so this project keeps several risks in mind:

- **Bias:** Models can wrongly link identity terms or dialects with offensiveness. This can lead to unfair treatment of the communities these systems are meant to protect.
- **Subjectivity:** What counts as offensive depends on culture and context, and human annotators often disagree.
- **Context:** Sarcasm, quotations, counter-speech, and reclaimed words are hard for models to interpret correctly.
- **Responsible use:** Systems like this should support human moderators, not replace them.

> **Content warning:** The data used in this project may contain offensive or disturbing language.

---

## Future Work

- Fine-grained classification (for example, targeted vs. untargeted offense)
- Experiments with transformer-based models such as BERT
- Multilingual and cross-lingual offensive language detection
- Explainability methods to show which words drive the model's decisions
- Measuring and reducing bias in predictions

---

## Author

**Mitra Boroumand**
MSc student in Language Technologies and Digital Humanities, University of Turin

GitHub: [@Mitra-Boroumand](https://github.com/Mitra-Boroumand)

Feedback and suggestions are welcome. Feel free to open an issue.
