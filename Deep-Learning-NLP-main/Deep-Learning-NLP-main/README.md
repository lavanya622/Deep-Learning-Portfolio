# Natural Language Processing (NLP) – Practical Implementations

## 📌 Introduction

Natural Language Processing (NLP) is a branch of Artificial Intelligence (AI) that enables computers to understand, process, analyze, and work with human languages.

This repository contains my hands-on NLP practical implementations using Python and various NLP libraries.

The main objective is to understand how raw text data is cleaned, processed, transformed into numerical representations, and used in Natural Language Processing applications.

---

## 🎯 Learning Objectives

- Understand the fundamentals of Natural Language Processing.
- Learn different text preprocessing techniques.
- Understand word, sentence, and subword tokenization.
- Perform text normalization using stemming and lemmatization.
- Generate N-grams from text data.
- Convert text into numerical representations.
- Understand Bag of Words and TF-IDF.
- Learn word embeddings and their importance.
- Implement Word2Vec and GloVe embeddings.

---

## 🛠️ Technologies and Libraries Used

| Technology | Purpose |
|---|---|
| Python | Programming Language |
| Jupyter Notebook | Practical Implementation |
| NLTK | Text Processing and Tokenization |
| Scikit-learn | Text Vectorization |
| Gensim | Word Embeddings |
| Hugging Face Transformers | Pretrained Tokenizers |
| SentencePiece | Subword Tokenization |
| StaticVectors | Pretrained Word Embeddings |

---

# 📚 Topics and Practical Implementations

## 1. Text Preprocessing

Text preprocessing is the process of cleaning raw text and converting it into a suitable format for NLP tasks.

### Techniques Implemented

**1. Lowercase Conversion**

Converts all uppercase letters into lowercase letters.

Example:

- Input: `HELLO WORLD`
- Output: `hello world`

**2. Punctuation Removal**

Removes punctuation marks such as commas, periods, and exclamation marks.

**3. Number Removal**

Removes numerical digits from text.

**4. Special Character Removal**

Removes unwanted special symbols from text.

**5. HTML/XML Tag Removal**

Removes HTML and XML tags from text using regular expressions.

**6. URL Removal**

Removes website links from text.

**7. Email Extraction**

Extracts email addresses from text using regular expressions.

**8. Email Removal**

Removes email addresses from text.

**9. Emoji Removal**

Removes emoji characters from text.

### Objective

To understand how raw and unstructured text can be cleaned before applying NLP techniques.

---

## 2. Tokenization

Tokenization is the process of splitting text into smaller units called tokens.

### Types of Tokenization

**1. Character Tokenization**

Splits text into individual characters.

**2. Word Tokenization**

Splits sentences into individual words or tokens.

**3. Sentence Tokenization**

Splits a paragraph into individual sentences.

### Subword Tokenization

Subword tokenization divides words into smaller units.

Techniques implemented:

- **WordPiece** – Used by the BERT tokenizer.
- **Byte Pair Encoding (BPE)** – Used by GPT-2 and RoBERTa tokenizers.
- **SentencePiece Unigram** – A subword tokenization approach.
- **T5 Tokenizer** – Explored using the pretrained T5 tokenizer.

### Objective

To understand how text is divided into tokens and how modern NLP models process words and subwords.

---

## 3. Text Normalization

Text normalization converts words into a standard or base form to reduce variations in text.

### Techniques Implemented

**1. Stemming**

Stemming removes prefixes or suffixes from words to obtain their root-like forms.

- Library: NLTK
- Algorithm: Porter Stemmer

**2. Lemmatization**

Lemmatization converts words into their meaningful dictionary base forms.

- Library: NLTK
- Tool: WordNetLemmatizer

### Objective

To understand the differences between stemming and lemmatization and how they help normalize text data.

---

## 4. N-gram Generation

N-grams are continuous sequences of N words generated from text.

### Types of N-grams

- **Unigram** – Single word.
- **Bigram** – Sequence of two consecutive words.
- **Trigram** – Sequence of three consecutive words.

Example:

Input: `I love Natural Language Processing`

**Unigram:**
- I
- love
- Natural
- Language
- Processing

**Bigram:**
- I love
- love Natural
- Natural Language
- Language Processing

**Trigram:**
- I love Natural
- love Natural Language
- Natural Language Processing

### Objective

To understand word combinations and their use in language modeling and text analysis.

---

## 5. Text Vectorization

Computers cannot directly understand raw textual data. Text vectorization converts text into numerical representations.

### A. Bag of Words (BoW)

Bag of Words represents text based on the frequency of words in a document.

- Library: Scikit-learn
- Class: `CountVectorizer`

**Working:**

1. Collect words from the documents.
2. Create a vocabulary.
3. Count the occurrence of each word.
4. Convert documents into numerical vectors.

**Limitation:** It does not capture semantic meaning or word order.

### B. TF-IDF

TF-IDF stands for Term Frequency–Inverse Document Frequency.

It measures the importance of a word in a document relative to a collection of documents.

**Formula:**

`TF-IDF = Term Frequency × Inverse Document Frequency`

- Library: Scikit-learn
- Class: `TfidfVectorizer`

**Objective:** To understand how important words can be represented using numerical scores.

---

## 6. Word Embeddings

Word embeddings represent words as dense numerical vectors in a continuous vector space.

Unlike traditional Bag of Words, word embeddings can capture semantic relationships between words.

### A. Word2Vec

Word2Vec is a word embedding technique that learns vector representations based on surrounding word context.

- Library: Gensim

Two main architectures:

**1. CBOW (Continuous Bag of Words)**

Predicts the target word using surrounding context words.

**2. Skip-gram**

Predicts surrounding context words using a target word.

### B. GloVe

GloVe stands for Global Vectors for Word Representation.

It learns word embeddings using global word co-occurrence statistics.

In this practical, pretrained GloVe embeddings are loaded and word vectors are extracted.

### Objective

To understand how words are represented as dense vectors and how semantic relationships can be captured through word embeddings.

---

# 📂 Repository Structure

```text

    NLP/
    │
    ├── 01_NLP_Preprocessing_Tokenization.ipynb
    │
    ├── 02_N_Grams_Stemming_Lemmatization.ipynb
    │
    ├── 03_Text_Vectorization_Word_Embeddings.ipynb
    │
    ├── requirements.txt
    │
    └── README.md
```

---

# 📦 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/Deep-Learning-Portfolio.git
```

### 2. Navigate to the NLP Directory

```bash
cd Deep-Learning-Portfolio/05_NLP
```

### 3. Install the Required Libraries

```bash
pip install -r requirements.txt
```

### 4. Download Required NLTK Resources

```python
import nltk

nltk.download('punkt')
nltk.download('punkt_tab')
nltk.download('wordnet')
nltk.download('omw-1.4')
```

### 5. Launch Jupyter Notebook

```bash
jupyter notebook
```

---

# 📚 Requirements

The following libraries are used in these practical implementations:

```text
numpy
pandas
nltk
scikit-learn
gensim
transformers
sentencepiece
torch
emoji
staticvectors
jupyter
notebook
```

Install all dependencies using:

```bash
pip install -r requirements.txt
```

---

# 🚀 Future Learning Topics

The following topics will be explored as part of my continued Deep Learning journey:

- FastText
- Keras Embedding Layer
- Encoder and Decoder Architecture
- Sequence-to-Sequence Models
- Attention Mechanism
- Transformer Architecture
- BERT and GPT
- Advanced NLP Applications

---

# 🎓 Learning Journey

This repository is part of my continuous learning journey in Artificial Intelligence, Machine Learning, and Deep Learning.

I am learning each concept through practical Python implementations and documenting my progress to strengthen my understanding of Natural Language Processing.

**Learning by Doing | Exploring NLP | Growing with Deep Learning**
