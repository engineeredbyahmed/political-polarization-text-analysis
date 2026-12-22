<p align="center">
  <a href="https://raw.githubusercontent.com/engineeredbyahmed/engineeredbyahmed/main/Election.png"><img src="https://raw.githubusercontent.com/engineeredbyahmed/engineeredbyahmed/main/Election.png" alt="Political discourse in the 2024 US election" width="580"></a>
</p>

<h1 align="center">
Political Polarization Text Analysis
</h1>

<p align="center">
Exploring how language, network structure, and emotion shaped online political discussions during the 2024 U.S. presidential election.
</p>

<p align="center">

![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python)
![NLP](https://img.shields.io/badge/NLP-TF--IDF-success)
![Network Analysis](https://img.shields.io/badge/Network-Analysis-burgundy)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-orange?logo=scikitlearn)
![MIT License](https://img.shields.io/badge/License-MIT-green)

</p>

---

# Overview

Political polarization is often associated with disagreement, but does it also influence the way people communicate?

This project analyzes over **18,000 discussions** surrounding the **2024 U.S. presidential election** by comparing Republican-related and Democrat-related conversations collected from X (formerly Twitter).

Rather than relying on sentiment analysis alone, this project combines **natural language processing**, **network analysis**, and **emotion analysis** to investigate differences in vocabulary, influential concepts, and emotional framing.

---

# Research Question

> **How do online discussions surrounding Republicans and Democrats differ in vocabulary, central concepts, and emotional tone?**

---

# Dataset

| Source | X (Twitter) |
|---------|-------------|
| Republican-related discussions | **9,109** |
| Democrat-related discussions | **8,982** |
| Total discussions | **18,091** |

> **Note:** The dataset contains discussions *about* both political parties rather than tweets from users with verified political affiliations.

---

# Methods

The analysis combines multiple NLP and network science techniques:

- Text preprocessing
- TF-IDF
- Bigram analysis
- Co-occurrence networks
- PageRank centrality
- Louvain community detection
- NRC Emotion Lexicon

---

# Key Findings

- Republican and Democrat discussions focused on many of the same political events.
- Each discussion used **different vocabulary and central concepts**.
- Immigration and border-related terms were more influential in Republican-related discussions.
- Democrat-related discussions emphasized political institutions and public figures.
- Despite these linguistic differences, **both discussions exhibited remarkably similar emotional profiles**.

---

# Most Influential Concepts

<p align="center">

<img src="images/Republican_PageRank.png" width="48%">
<img src="images/Democrat_PageRank.png" width="48%">

</p>

PageRank was applied to semantic co-occurrence networks to identify the most influential concepts within each discussion.

Although both discussions revolved around similar political events, different concepts occupied central positions within each network.

One notable observation was that **"border"** achieved the highest PageRank score in both discussions, highlighting immigration as one of the dominant themes during the election.

---

# Emotion Analysis

<p align="center">
<img src="images/emotions_two_parties.png" width="75%">
</p>

One of the most interesting findings was that the emotional distributions of the two discussions were remarkably similar.

While vocabulary and discussion themes differed, both groups expressed comparable levels of **trust, fear, anger, anticipation, sadness, joy, disgust, and surprise**.

This suggests that participants often reacted emotionally in similar ways, even though they framed political issues using different language.

---

# Technologies

- Python
- Pandas
- Scikit-learn
- NetworkX
- Matplotlib
- NLTK
- NRC Emotion Lexicon
- Jupyter Notebook

---

# Repository Structure

```text
.
├── notebooks/
├── images/
├── README.md
├── requirements.txt
├── LICENSE
└── .gitignore
```

---

# Future Improvements

Potential extensions include:

- Topic modelling with BERTopic
- Transformer-based embeddings
- Temporal analysis of discussion evolution
- Multi-platform comparison
- User-level political affiliation analysis

---

# Author

**Ahmed Al Dulaim**

Biomedical Engineer • MSc Data Science  
University of Exeter
