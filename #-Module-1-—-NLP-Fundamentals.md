# Module 1 — NLP Fundamentals
**Day 1 | 3 Hours | Beginner**

> **Instructor Note:** This module is a rapid conceptual refresher scoped strictly to NLP concepts that matter for GenAI, RAG, and Agentic AI. Skip deep-dives into standalone NLP pipelines. Teach for understanding and downstream relevance, not exhaustive coverage.

---

## Module Overview

| Section | Topic | Duration |
|---|---|---|
| 1.1 | Text Preprocessing and Representations | 40 min |
| 1.2 | Semantic Similarity and Information Retrieval | 40 min |
| 1.3 | NER, Text Classification, and NLP Evaluation | 35 min |
| 1.4 | Concept Consolidation and Bridge to GenAI | 15 min |

## Learning Outcomes

By the end of this module, participants will be able to:
- Explain why text preprocessing is necessary before feeding text into AI models
- Describe the difference between sparse (TF-IDF) and dense (embedding) text representations
- Calculate cosine similarity and explain why it matters for retrieval
- Distinguish semantic similarity from lexical similarity
- Describe how BM25 works and where it is still used today
- Explain key NLP evaluation metrics (Precision, Recall, F1, BLEU, ROUGE)
- Connect NLP fundamentals to the RAG and GenAI modules ahead

## Setup Checklist

Before class begins, verify participants have:
- [ ] Python 3.10+ installed
- [ ] VS Code installed
- [ ] A terminal / command prompt working
- [ ] pip accessible

Install required libraries (run once):
```bash
pip install nltk spacy scikit-learn numpy pandas rank_bm25
python -m spacy download en_core_web_sm
```

---

## Section 1.1 — Text Preprocessing and Representations
**Duration: 40 minutes**

### 1.1.1 Theory (15 min)

#### Why Text Preprocessing?

Computers cannot understand raw text. Before any AI or ML model can work with language, text must be converted into a form the model understands — numbers. Preprocessing is the series of cleaning and normalisation steps that transform raw text into a cleaner, more consistent form before that numerical conversion.

**Problems preprocessing solves:**
- Raw text contains noise: HTML tags, punctuation, irregular casing
- Words like "Run", "run", "running" mean similar things but look different to a machine
- Common words like "the", "is", "and" appear everywhere but carry little meaning

#### Core Preprocessing Steps

| Step | What it does | Example |
|---|---|---|
| Lowercasing | Normalises case | `"Hello World"` → `"hello world"` |
| Punctuation removal | Removes symbols | `"Hello!"` → `"Hello"` |
| Stopword removal | Removes very common words | `"the cat sat"` → `"cat sat"` |
| Tokenisation | Splits text into units | `"hello world"` → `["hello", "world"]` |
| Stemming | Cuts word to root (crude) | `"running"` → `"run"` |
| Lemmatisation | Maps word to base form (smart) | `"running"` → `"run"`, `"better"` → `"good"` |

#### Tokenisation Types

| Type | Unit | Example | When to use |
|---|---|---|---|
| Word tokenisation | Words | `["I", "love", "NLP"]` | Classic NLP |
| Character tokenisation | Characters | `["I", " ", "l", "o", "v", "e"]` | Some deep learning |
| Subword tokenisation | Word pieces | `["un", "##believ", "##able"]` | **LLMs — this is what GPT uses** |

> **Key point for this class:** LLMs use **subword tokenisation** (BPE, SentencePiece). This is why the number of tokens in a prompt is not the same as the number of words.

#### Text Representations

**Bag of Words (BoW):**
- Represent a document as a count of each word in the vocabulary
- Loses word order: "dog bites man" == "man bites dog"
- Very sparse (most values are zero)

**TF-IDF (Term Frequency – Inverse Document Frequency):**
- Improves on BoW by weighting rare words higher
- Words that appear in every document (like "the") get a low weight
- Formula:
$$\text{TF-IDF}(t, d) = \text{TF}(t,d) \times \log\left(\frac{N}{\text{DF}(t)}\right)$$
  Where:
  - $\text{TF}(t,d)$ = how often term $t$ appears in document $d$
  - $N$ = total number of documents
  - $\text{DF}(t)$ = number of documents containing term $t$

**Word Embeddings:**
- Dense vectors (e.g. 300 dimensions) that capture semantic meaning
- Word2Vec, GloVe, FastText are traditional embedding models
- Words with similar meaning have similar vectors
- Modern LLMs use their own internal embeddings — far more powerful

| Representation | Dimensions | Captures Meaning | Sparse/Dense |
|---|---|---|---|
| Bag of Words | Vocabulary size (100k+) | No | Sparse |
| TF-IDF | Vocabulary size (100k+) | Partially | Sparse |
| Word2Vec / GloVe | 100–300 | Yes | Dense |
| LLM Embeddings | 1536–3072 | Yes (context-aware) | Dense |

---

### 1.1.2 Classroom Demo — Text Preprocessing Pipeline (10 min)

**Instructor:** Type this live in VS Code or Jupyter. Talk through each step.

```python
# demo_preprocessing.py
import nltk
from nltk.tokenize import word_tokenize
from nltk.corpus import stopwords
from nltk.stem import PorterStemmer
import spacy

# Download required NLTK data (run once)
nltk.download('punkt')
nltk.download('stopwords')
nltk.download('punkt_tab')

# Load spacy model for lemmatisation
nlp = spacy.load("en_core_web_sm")

# --- Sample text ---
raw_text = "The quick brown foxes are jumping over the lazy dogs! NLP is amazing."
print(f"Original: {raw_text}\n")

# Step 1: Lowercase
lowercased = raw_text.lower()
print(f"Lowercased: {lowercased}")

# Step 2: Tokenise
tokens = word_tokenize(lowercased)
print(f"Tokens: {tokens}")

# Step 3: Remove punctuation
tokens_no_punct = [t for t in tokens if t.isalnum()]
print(f"No punctuation: {tokens_no_punct}")

# Step 4: Remove stopwords
stop_words = set(stopwords.words('english'))
filtered = [t for t in tokens_no_punct if t not in stop_words]
print(f"No stopwords: {filtered}")

# Step 5: Stemming (crude)
stemmer = PorterStemmer()
stemmed = [stemmer.stem(t) for t in filtered]
print(f"Stemmed: {stemmed}")

# Step 6: Lemmatisation (smart — using spacy)
doc = nlp(" ".join(filtered))
lemmatised = [token.lemma_ for token in doc]
print(f"Lemmatised: {lemmatised}")
```

**Expected Output:**
```
Original: The quick brown foxes are jumping over the lazy dogs! NLP is amazing.
Lowercased: the quick brown foxes are jumping over the lazy dogs! nlp is amazing.
Tokens: ['the', 'quick', 'brown', 'foxes', 'are', 'jumping', 'over', 'the', 'lazy', 'dogs', '!', 'nlp', 'is', 'amazing', '.']
No punctuation: ['the', 'quick', 'brown', 'foxes', 'are', 'jumping', 'over', 'the', 'lazy', 'dogs', 'nlp', 'is', 'amazing']
No stopwords: ['quick', 'brown', 'foxes', 'jumping', 'lazy', 'dogs', 'nlp', 'amazing']
Stemmed: ['quick', 'brown', 'fox', 'jump', 'lazi', 'dog', 'nlp', 'amaz']
Lemmatised: ['quick', 'brown', 'fox', 'jump', 'lazy', 'dog', 'nlp', 'amazing']
```

**Point out:** Stemming produces "lazi" and "amaz" — not real words. Lemmatisation produces real words. For LLM pipelines, lemmatisation is preferred when you need real words.

---

### 1.1.3 TF-IDF Demo (5 min)

```python
# demo_tfidf.py
from sklearn.feature_extraction.text import TfidfVectorizer
import pandas as pd

# Small corpus
corpus = [
    "the cat sat on the mat",
    "the dog sat on the log",
    "the cat chased the dog",
    "natural language processing is fascinating"
]

# Compute TF-IDF
vectorizer = TfidfVectorizer()
tfidf_matrix = vectorizer.fit_transform(corpus)
feature_names = vectorizer.get_feature_names_out()

# Show as DataFrame
df = pd.DataFrame(tfidf_matrix.toarray(), columns=feature_names)
df.index = [f"Doc {i+1}" for i in range(len(corpus))]
print(df.round(3).to_string())

# Show that 'the' has low weight, 'fascinating' has high weight
print(f"\nWeight of 'the' in Doc 1: {df.loc['Doc 1', 'the']:.3f}")
print(f"Weight of 'fascinating' in Doc 4: {df.loc['Doc 4', 'fascinating']:.3f}")
```

**Instructor note:** Point out that "the" (common word) has weight 0 or very low, while "fascinating" (unique to one document) has a high weight. This is exactly the intuition behind TF-IDF.

---

### 1.1.4 Hands-on Lab 1.1 — Preprocessing Pipeline (10 min)

**Participants work independently:**

Create a file `lab_1_1_preprocessing.py`:

```python
"""
Lab 1.1 — Text Preprocessing Pipeline
Task: Build a preprocessing function and compare BoW vs TF-IDF representations
"""
import nltk
from nltk.tokenize import word_tokenize
from nltk.corpus import stopwords
from sklearn.feature_extraction.text import CountVectorizer, TfidfVectorizer
import pandas as pd

nltk.download('punkt', quiet=True)
nltk.download('stopwords', quiet=True)
nltk.download('punkt_tab', quiet=True)

# --- Your preprocessing function ---
def preprocess(text: str) -> str:
    """
    Lowercase, remove punctuation, remove stopwords.
    Return cleaned string.
    """
    tokens = word_tokenize(text.lower())
    stop_words = set(stopwords.words('english'))
    cleaned = [t for t in tokens if t.isalnum() and t not in stop_words]
    return " ".join(cleaned)

# --- Corpus: 5 sentences about AI ---
raw_docs = [
    "Artificial intelligence is transforming the world of technology.",
    "Machine learning models learn patterns from data automatically.",
    "Deep learning uses neural networks with many layers.",
    "Natural language processing helps computers understand human text.",
    "Large language models are trained on massive amounts of text data."
]

# TODO 1: Apply preprocessing to each document
processed_docs = [preprocess(doc) for doc in raw_docs]

print("=== Preprocessed Documents ===")
for i, (raw, proc) in enumerate(zip(raw_docs, processed_docs)):
    print(f"\nDoc {i+1} Original : {raw}")
    print(f"Doc {i+1} Processed: {proc}")

# TODO 2: Build BoW representation
bow_vectorizer = CountVectorizer()
bow_matrix = bow_vectorizer.fit_transform(processed_docs)
bow_df = pd.DataFrame(bow_matrix.toarray(), columns=bow_vectorizer.get_feature_names_out())
bow_df.index = [f"Doc {i+1}" for i in range(len(processed_docs))]

print("\n=== Bag of Words Matrix ===")
print(bow_df.to_string())

# TODO 3: Build TF-IDF representation
tfidf_vectorizer = TfidfVectorizer()
tfidf_matrix = tfidf_vectorizer.fit_transform(processed_docs)
tfidf_df = pd.DataFrame(tfidf_matrix.toarray().round(3), columns=tfidf_vectorizer.get_feature_names_out())
tfidf_df.index = [f"Doc {i+1}" for i in range(len(processed_docs))]

print("\n=== TF-IDF Matrix ===")
print(tfidf_df.to_string())

# TODO 4: Find the top 3 most distinctive words per document
print("\n=== Top 3 Distinctive Words per Document (TF-IDF) ===")
for i, row_label in enumerate(tfidf_df.index):
    top_words = tfidf_df.loc[row_label].nlargest(3)
    print(f"{row_label}: {list(top_words.index)}")
```

**Expected outcome:** Participants see how preprocessing changes the text, and how TF-IDF weights distinctive words higher than common words.

---

### 1.1.5 Homework 1.1

Create a file `homework_1_1.py`:

**Task:** You are given a dataset of 10 customer reviews. Your job is to:
1. Preprocess all reviews (lowercase, remove punctuation, remove stopwords)
2. Compute TF-IDF for the corpus
3. Find the top 5 most distinctive words for each review
4. Answer: which words are most distinctive for negative reviews vs positive reviews?

```python
"""
Homework 1.1 — TF-IDF Analysis on Customer Reviews
"""
reviews = [
    "This product is absolutely amazing and I love it completely",
    "Terrible quality, broke after one day, very disappointed",
    "Great value for money, works perfectly as described",
    "Worst purchase ever, complete waste of money",
    "Excellent build quality and fast delivery, very happy",
    "Product stopped working after a week, awful experience",
    "Fantastic product, exceeded all my expectations",
    "Do not buy this, it is a scam and total garbage",
    "Outstanding quality, would highly recommend to everyone",
    "Returned immediately, packaging was damaged and product was broken"
]

labels = ["positive", "negative", "positive", "negative", "positive",
          "negative", "positive", "negative", "positive", "negative"]

# TODO 1: Preprocess all reviews
# TODO 2: Compute TF-IDF
# TODO 3: Print top 5 distinctive words per review with its sentiment label
# TODO 4: What patterns do you notice in the vocabulary of positive vs negative reviews?
```

---

## Section 1.2 — Semantic Similarity and Information Retrieval
**Duration: 40 minutes**

### 1.2.1 Theory (15 min)

#### Cosine Similarity

Cosine similarity measures the angle between two vectors in a high-dimensional space. It answers: "do these two texts point in the same direction of meaning?"

$$\text{cosine\_similarity}(A, B) = \frac{A \cdot B}{\|A\| \cdot \|B\|}$$

- Value range: -1 to 1 (for text embeddings: 0 to 1)
- 1 = identical direction (same meaning)
- 0 = perpendicular (no relationship)
- -1 = opposite direction (rare for text)

**Why cosine and not Euclidean distance?**
- Euclidean distance is affected by the magnitude (length) of the vector
- A long document and a short document about the same topic will have very different magnitudes
- Cosine similarity only cares about direction, not magnitude — it is length-normalised

#### Semantic Similarity vs Lexical Similarity

| Type | What it measures | Example: "car" and "automobile" |
|---|---|---|
| Lexical similarity | Exact word overlap | Low — different words |
| Semantic similarity | Meaning similarity | High — same concept |

**This is critical for RAG.** A user query and a document chunk may use completely different words but mean the same thing. Only semantic similarity (via embeddings) can capture this.

#### Distance Metrics Summary

| Metric | Formula | Best for |
|---|---|---|
| Cosine | Angle between vectors | Text similarity (standard) |
| Euclidean | Straight-line distance | Image embeddings, spatial data |
| Manhattan | Sum of absolute differences | High-dimensional sparse data |
| Dot product | $A \cdot B$ | When vectors are normalised |

#### Inverted Index

An inverted index is the data structure behind all keyword search engines (Elasticsearch, Azure AI Search in keyword mode).

```
Document 1: "the cat sat on the mat"
Document 2: "the dog sat on the log"

Inverted index:
  "cat"  → [Doc 1]
  "dog"  → [Doc 2]
  "sat"  → [Doc 1, Doc 2]
  "mat"  → [Doc 1]
  "log"  → [Doc 2]
```

When you search "cat sat", the engine looks up both terms in the inverted index, finds the documents containing them, and ranks by overlap.

#### BM25 — Best Match 25

BM25 is the gold-standard keyword search algorithm. It improves on TF-IDF for retrieval by:
- Capping the effect of very frequent terms (term frequency saturation)
- Normalising for document length (longer documents don't automatically win)

$$\text{BM25}(D, Q) = \sum_{t \in Q} \text{IDF}(t) \cdot \frac{f(t,D) \cdot (k_1 + 1)}{f(t,D) + k_1 \cdot (1 - b + b \cdot \frac{|D|}{\text{avgdl}})}$$

**In plain English:** BM25 ranks documents by how well they match a query's keywords, while penalising documents that are unusually long.

> **Why this matters for RAG:** Azure AI Search uses BM25 for keyword search in hybrid retrieval. You do not need to implement it yourself — but you need to understand why it behaves the way it does.

---

### 1.2.2 Classroom Demo — Cosine Similarity (10 min)

```python
# demo_cosine_similarity.py
import numpy as np
from sklearn.metrics.pairwise import cosine_similarity
from sklearn.feature_extraction.text import TfidfVectorizer

def cosine_sim_manual(vec_a, vec_b):
    """Manual cosine similarity calculation"""
    dot_product = np.dot(vec_a, vec_b)
    magnitude_a = np.linalg.norm(vec_a)
    magnitude_b = np.linalg.norm(vec_b)
    if magnitude_a == 0 or magnitude_b == 0:
        return 0.0
    return dot_product / (magnitude_a * magnitude_b)

# --- Simple 2D example first (draw on whiteboard) ---
print("=== Simple 2D Example ===")
a = np.array([1, 0])   # points right
b = np.array([1, 1])   # points up-right at 45°
c = np.array([0, 1])   # points up

print(f"Similarity(a, b) = {cosine_sim_manual(a, b):.3f}")  # ~0.707
print(f"Similarity(a, c) = {cosine_sim_manual(a, c):.3f}")  # 0.0
print(f"Similarity(a, a) = {cosine_sim_manual(a, a):.3f}")  # 1.0

# --- Text similarity using TF-IDF vectors ---
print("\n=== Text Cosine Similarity ===")
sentences = [
    "I love machine learning",           # query
    "I enjoy deep learning",             # semantically close
    "The stock market fell today",       # semantically different
    "Machine learning is something I love",  # lexically similar to query
]

vectorizer = TfidfVectorizer()
tfidf_matrix = vectorizer.fit_transform(sentences)

query_vec = tfidf_matrix[0]
print(f"Query: '{sentences[0]}'")
for i in range(1, len(sentences)):
    sim = cosine_similarity(query_vec, tfidf_matrix[i])[0][0]
    print(f"  vs '{sentences[i]}': similarity = {sim:.3f}")
```

**Instructor note:** Point out that "I enjoy deep learning" has low similarity with TF-IDF even though it's semantically close — because TF-IDF only looks at word overlap. This is exactly why we need **embedding-based** semantic similarity for RAG.

---

### 1.2.3 Classroom Demo — BM25 Search (10 min)

```python
# demo_bm25.py
from rank_bm25 import BM25Okapi
from nltk.tokenize import word_tokenize
import nltk
nltk.download('punkt', quiet=True)
nltk.download('punkt_tab', quiet=True)

# Document corpus
documents = [
    "Azure OpenAI provides access to powerful language models",
    "LangChain is a framework for building LLM applications",
    "Retrieval augmented generation improves LLM accuracy with external knowledge",
    "Vector databases store embeddings for semantic search",
    "Python is a popular language for machine learning",
    "Azure AI Search supports vector search and hybrid search",
    "BM25 is the standard algorithm for keyword-based document retrieval",
]

# Tokenise documents for BM25
tokenised_corpus = [word_tokenize(doc.lower()) for doc in documents]
bm25 = BM25Okapi(tokenised_corpus)

# Search queries
queries = [
    "Azure language models",
    "search embeddings",
    "LLM framework",
]

for query in queries:
    tokenised_query = word_tokenize(query.lower())
    scores = bm25.get_scores(tokenised_query)
    top_indices = sorted(range(len(scores)), key=lambda i: scores[i], reverse=True)[:3]
    
    print(f"\nQuery: '{query}'")
    print("Top 3 results:")
    for rank, idx in enumerate(top_indices, 1):
        print(f"  {rank}. [{scores[idx]:.3f}] {documents[idx]}")
```

---

### 1.2.4 Hands-on Lab 1.2 — Build a Simple Search Engine (5 min)

```python
"""
Lab 1.2 — Simple Keyword Search Engine with BM25
"""
from rank_bm25 import BM25Okapi
from nltk.tokenize import word_tokenize
import nltk
nltk.download('punkt', quiet=True)
nltk.download('punkt_tab', quiet=True)

# Your knowledge base
knowledge_base = [
    "Python is a high-level programming language known for its simplicity.",
    "Azure OpenAI Service provides REST API access to OpenAI's models including GPT-4o.",
    "LangChain helps developers build applications powered by large language models.",
    "Docker is a platform for building, shipping, and running applications in containers.",
    "Git is a distributed version control system for tracking code changes.",
    "Azure AI Search is a cloud search service with built-in AI capabilities.",
    "Prompt engineering is the practice of designing effective inputs for language models.",
    "Fine-tuning adapts a pre-trained model to a specific task using labelled data.",
    "Vector embeddings are numerical representations that capture semantic meaning.",
    "RAG combines retrieval with generation to ground LLM responses in real data.",
]

# Build BM25 index
tokenised_kb = [word_tokenize(doc.lower()) for doc in knowledge_base]
bm25 = BM25Okapi(tokenised_kb)

def search(query: str, top_k: int = 3) -> list:
    """Search the knowledge base using BM25."""
    tokenised_query = word_tokenize(query.lower())
    scores = bm25.get_scores(tokenised_query)
    top_indices = sorted(range(len(scores)), key=lambda i: scores[i], reverse=True)[:top_k]
    return [(scores[i], knowledge_base[i]) for i in top_indices]

# TODO: Test these queries and observe results
test_queries = [
    "how to deploy with Docker",
    "Azure language models API",
    "what is prompt engineering",
    "embedding semantic search",
]

for query in test_queries:
    print(f"\n--- Query: '{query}' ---")
    results = search(query, top_k=3)
    for score, doc in results:
        print(f"  [{score:.3f}] {doc}")
```

---

### 1.2.5 Homework 1.2

**Task:** Build a comparison between BM25 keyword search and cosine similarity on TF-IDF vectors.

1. Use the knowledge_base from Lab 1.2
2. Build both a BM25 index and a TF-IDF cosine similarity search
3. Run the same 5 queries against both
4. Compare results: which performs better and why?
5. Write your observations in comments

---

## Section 1.3 — NER, Text Classification, and NLP Evaluation
**Duration: 35 minutes**

### 1.3.1 Theory (15 min)

#### Named Entity Recognition (NER)

NER is the task of identifying and classifying named entities in text.

**Common entity types:**
| Label | Entity Type | Example |
|---|---|---|
| PER | Person | "Satya Nadella" |
| ORG | Organisation | "Microsoft" |
| LOC | Location | "Seattle" |
| DATE | Date/Time | "January 2024" |
| MONEY | Monetary value | "$500 million" |
| GPE | Geopolitical entity | "United Kingdom" |

**Approaches:**
1. **Rule-based:** Regex patterns, dictionaries (fast, brittle)
2. **ML-based:** CRF, BiLSTM models trained on labelled data
3. **LLM-based:** Ask GPT-4o to extract entities (flexible, powerful, expensive)

#### Text Classification

Text classification assigns a label to an entire text document.

**Pipeline:**
```
Raw text → Preprocessing → Feature extraction → Classifier → Label
```

**Common applications:**
- Sentiment analysis (positive/negative/neutral)
- Topic classification (finance, tech, sports)
- Intent classification (for chatbots)
- Spam detection

#### NLP Evaluation Metrics

**For classification tasks:**

$$\text{Precision} = \frac{\text{True Positives}}{\text{True Positives} + \text{False Positives}}$$

$$\text{Recall} = \frac{\text{True Positives}}{\text{True Positives} + \text{False Negatives}}$$

$$F1 = 2 \times \frac{\text{Precision} \times \text{Recall}}{\text{Precision} + \text{Recall}}$$

**Intuition:**
- **Precision** = "Of everything I said was positive, how many actually were?"
- **Recall** = "Of everything that actually was positive, how many did I find?"
- **F1** = Harmonic mean — penalises large gaps between precision and recall

**For text generation (used in GenAI evaluation):**
| Metric | What it measures | Used for |
|---|---|---|
| BLEU | N-gram overlap between output and reference | Machine translation |
| ROUGE-1 | Unigram recall (word overlap) | Summarisation |
| ROUGE-2 | Bigram overlap | Summarisation |
| ROUGE-L | Longest common subsequence | Summarisation |

> **Bridge to Module 6:** You will use these same metrics when evaluating RAG outputs and GenAI-generated text. Understanding them now will make Module 6 much easier.

---

### 1.3.2 Classroom Demo — NER with spaCy (10 min)

```python
# demo_ner.py
import spacy

nlp = spacy.load("en_core_web_sm")

# Sample texts
texts = [
    "Microsoft CEO Satya Nadella announced Azure AI services at their headquarters in Redmond, Washington on Monday.",
    "The acquisition of Activision Blizzard by Microsoft for $68.7 billion was approved in October 2023.",
    "OpenAI, backed by Microsoft, released GPT-4o in San Francisco last year.",
]

for text in texts:
    doc = nlp(text)
    print(f"\nText: {text}")
    print("Entities found:")
    for ent in doc.ents:
        print(f"  [{ent.label_:6}] '{ent.text}'")
    
    # Visualise in terminal (optional)
    entity_text = text
    for ent in sorted(doc.ents, key=lambda e: e.start_char, reverse=True):
        entity_text = entity_text[:ent.start_char] + f"**[{ent.label_}:{ent.text}]**" + entity_text[ent.end_char:]
    print(f"Annotated: {entity_text}")
```

**Expected output discussion:** Point out that spaCy correctly identifies persons, organisations, and locations. Also show where it might fail (e.g., new product names it hasn't seen before). This motivates LLM-based NER for complex/novel domains.

---

### 1.3.3 Classroom Demo — Evaluation Metrics (5 min)

```python
# demo_evaluation_metrics.py
from sklearn.metrics import precision_score, recall_score, f1_score, classification_report

# Ground truth labels (actual)
y_true = [1, 0, 1, 1, 0, 1, 0, 0, 1, 1]  # 1 = positive, 0 = negative

# Model predictions
y_pred = [1, 0, 1, 0, 0, 1, 1, 0, 1, 0]  # Model got some wrong

precision = precision_score(y_true, y_pred)
recall    = recall_score(y_true, y_pred)
f1        = f1_score(y_true, y_pred)

print(f"Precision: {precision:.3f}")
print(f"Recall:    {recall:.3f}")
print(f"F1 Score:  {f1:.3f}")

print("\n--- Full Classification Report ---")
print(classification_report(y_true, y_pred, target_names=["Negative", "Positive"]))

# Explain trade-off
print("\n--- Precision vs Recall Trade-off ---")
print("High Precision model (conservative — only predicts positive when very sure):")
y_pred_high_precision = [1, 0, 1, 0, 0, 1, 0, 0, 1, 0]
print(f"  Precision: {precision_score(y_true, y_pred_high_precision):.3f}")
print(f"  Recall:    {recall_score(y_true, y_pred_high_precision):.3f}")

print("\nHigh Recall model (aggressive — predicts positive broadly):")
y_pred_high_recall = [1, 1, 1, 1, 0, 1, 0, 1, 1, 1]
print(f"  Precision: {precision_score(y_true, y_pred_high_recall):.3f}")
print(f"  Recall:    {recall_score(y_true, y_pred_high_recall):.3f}")
```

---

### 1.3.4 Hands-on Lab 1.3 — Text Classification and Evaluation (5 min)

```python
"""
Lab 1.3 — Sentiment Classification and Evaluation
"""
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import classification_report
from sklearn.model_selection import train_test_split

# Training data: product reviews
reviews = [
    ("This product is excellent and works perfectly", 1),
    ("Absolutely love this, highly recommended", 1),
    ("Great quality, fast delivery, very satisfied", 1),
    ("Fantastic product, exceeds expectations", 1),
    ("Works as described, good value", 1),
    ("Perfect, exactly what I needed", 1),
    ("Terrible product, broke immediately", 0),
    ("Waste of money, very disappointed", 0),
    ("Does not work at all, awful quality", 0),
    ("Completely useless, do not buy", 0),
    ("Poor quality, returned immediately", 0),
    ("Nothing like the description, total scam", 0),
    ("Mediocre product, nothing special", 0),
    ("Okay but not great, expected better", 0),
]

texts, labels = zip(*reviews)

# Split into train/test
X_train, X_test, y_train, y_test = train_test_split(
    texts, labels, test_size=0.3, random_state=42
)

# Vectorise
vectorizer = TfidfVectorizer()
X_train_vec = vectorizer.fit_transform(X_train)
X_test_vec = vectorizer.transform(X_test)

# Train classifier
clf = LogisticRegression(max_iter=1000)
clf.fit(X_train_vec, y_train)

# Evaluate
y_pred = clf.predict(X_test_vec)
print("=== Classification Report ===")
print(classification_report(y_test, y_pred, target_names=["Negative", "Positive"]))

# Test on new reviews
new_reviews = [
    "This is the best thing I have ever bought",
    "Stopped working after 2 days, very bad",
    "Decent product but could be better",
]

new_vec = vectorizer.transform(new_reviews)
predictions = clf.predict(new_vec)
for review, pred in zip(new_reviews, predictions):
    label = "POSITIVE" if pred == 1 else "NEGATIVE"
    print(f"  [{label}] {review}")
```

---

### 1.3.5 Homework 1.3

**Task:** Improve the sentiment classifier.
1. Add more training data (at least 10 more examples per class)
2. Try changing the vectoriser to use bigrams: `TfidfVectorizer(ngram_range=(1,2))`
3. Compare F1 scores before and after
4. Use spaCy NER to extract all named entities from the reviews
5. Document your findings: did bigrams help? Why or why not?

---

## Section 1.4 — Concept Consolidation and Bridge to GenAI
**Duration: 15 minutes**

### 1.4.1 End-to-End NLP Pipeline Recap (5 min)

```
Raw Text
   ↓
Preprocessing (lowercase, tokenise, remove noise)
   ↓
Feature Extraction (BoW / TF-IDF / Embeddings)
   ↓
Model (Classifier / NER / Retrieval)
   ↓
Evaluation (Precision / Recall / F1 / BLEU / ROUGE)
   ↓
Output
```

**How each step connects to the rest of the programme:**

| NLP Concept | Where it reappears |
|---|---|
| Tokenisation (subword) | Every LLM interaction — tokens drive cost |
| TF-IDF / BM25 | Hybrid search in RAG (Module 4) |
| Cosine similarity | Vector retrieval in RAG (Module 4) |
| Word embeddings | LLM embeddings in Module 2, RAG in Module 4 |
| Precision / Recall / F1 | RAG retrieval evaluation in Module 6 |
| BLEU / ROUGE | GenAI generation evaluation in Module 6 |
| NER | Information extraction agents in Module 5 |

### 1.4.2 Key Takeaways (5 min)

**5 things to remember from this module:**

1. **Tokenisation matters:** LLMs count tokens, not words. Subword tokenisation is why a prompt can be surprisingly long or short in tokens.

2. **Sparse vs Dense representations:** TF-IDF/BM25 = sparse, keyword-based. Embeddings = dense, semantic. RAG uses both.

3. **Cosine similarity is the backbone of vector search.** When you send a query to Azure AI Search in vector mode, it is computing cosine similarity between your query embedding and all document embeddings.

4. **Semantic ≠ Lexical.** A user query and the answer may share no words in common. That is why embedding-based retrieval exists.

5. **Evaluation metrics are reused in GenAI.** Precision/Recall for retrieval. ROUGE for generation. F1 for overall quality.

### 1.4.3 Open Q&A (5 min)

**Common questions to prepare for:**

- *"Why do we still use BM25 if embeddings are better?"*
  BM25 is faster, cheaper, and better for exact keyword matches. Hybrid search (BM25 + vector) beats pure vector search in most enterprise scenarios.

- *"Do LLMs do their own tokenisation?"*
  Yes — each LLM has its own tokeniser (e.g., tiktoken for GPT). The tokenisation step is built into the model's preprocessing. You don't do it manually when calling the API.

- *"Is preprocessing still needed when using LLMs?"*
  Less so for the prompt itself, but still important for data preparation in RAG ingestion pipelines.

---

## Module 1 — Summary Reference Card

| Concept | One-line explanation |
|---|---|
| Tokenisation | Splitting text into tokens (characters, words, or subwords) |
| Stopwords | Common words (the, is, and) that carry little meaning |
| Stemming | Crude root extraction — "running" → "run" (may not be a real word) |
| Lemmatisation | Smart root extraction — always returns a real word |
| Bag of Words | Count-based text representation, ignores word order |
| TF-IDF | Weighted BoW — rare words score higher than common words |
| Word embeddings | Dense vector representations that capture semantic meaning |
| Cosine similarity | Angle-based measure of similarity between two vectors |
| Inverted index | Data structure for fast keyword lookup |
| BM25 | Gold-standard keyword search algorithm |
| Precision | Of what I predicted as positive, how many were correct? |
| Recall | Of all actual positives, how many did I find? |
| F1 | Harmonic mean of precision and recall |
| BLEU | N-gram overlap metric for generation (translation) |
| ROUGE | Recall-based metric for generation (summarisation) |

---

## Lab Files Summary

| File | Purpose | When |
|---|---|---|
| `demo_preprocessing.py` | Instructor demonstration | Section 1.1 |
| `demo_tfidf.py` | TF-IDF demonstration | Section 1.1 |
| `lab_1_1_preprocessing.py` | Hands-on practice | Section 1.1 |
| `homework_1_1.py` | Take-home exercise | After Day 1 |
| `demo_cosine_similarity.py` | Cosine demo | Section 1.2 |
| `demo_bm25.py` | BM25 demo | Section 1.2 |
| `lab_1_2_search.py` | Search engine lab | Section 1.2 |
| `demo_ner.py` | NER demonstration | Section 1.3 |
| `demo_evaluation_metrics.py` | Metrics demonstration | Section 1.3 |
| `lab_1_3_classification.py` | Classification lab | Section 1.3 |
| `homework_1_3.py` | Take-home exercise | After Day 1 |
