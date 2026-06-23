# AI Lab Assignment 1
## Text Vectorization & The Polysemy Barrier

### Objective
The objective of this lab is to demonstrate the limitations of Bag-of-Words (BoW) and static count vector representations in Natural Language Processing (NLP). Specifically, the experiment shows how words with multiple meanings (polysemy) are treated as identical by traditional vectorization techniques, creating incorrect mathematical relationships between sentences.

---

## Dataset

**Dataset:** Amazon Fine Food Reviews

**Source:** https://www.kaggle.com/datasets/snap/amazon-fine-food-reviews

**File Used:** Reviews.csv

The first 50,000 rows of the dataset were loaded using Pandas for analysis.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Jupyter Notebook

---

## Project Workflow

### Step 1: Data Loading
- Loaded the first 50,000 records from `Reviews.csv`.

### Step 2: Text Selection
Selected three sentences containing the word **"light"** in different contexts:

1. Light meaning low-fat, healthy, or easy to digest.
2. Light meaning illumination or visibility.
3. Another sentence where light refers to low-fat or healthy food.

### Step 3: Text Vectorization
- Used `CountVectorizer` from Scikit-learn.
- Converted the sentences into a Document-Term Matrix.
- Transformed the sparse matrix into a dense NumPy array.

### Step 4: Vector Extraction
Extracted:
- `vec_1`
- `vec_2`
- `vec_3`

representing the three sentence vectors.

### Step 5: Similarity Computation
Calculated similarity using NumPy Dot Product:

```python
np.dot(vec_1, vec_2)
np.dot(vec_1, vec_3)
```

### Step 6: Result Analysis
Compared similarity scores to understand how Bag-of-Words handles polysemous words.

---

## Key Observation

The word **"light"** appears in all three sentences.

However:

- Sentence 1 and Sentence 3 use "light" in a food-related context.
- Sentence 2 uses "light" in the illumination context.

Bag-of-Words assigns the same vector representation to the word regardless of meaning, causing false similarity between sentences that are semantically unrelated.

---

## Why This Is a Problem

Traditional Bag-of-Words models:

- Ignore word order.
- Ignore sentence context.
- Ignore semantic meaning.
- Treat identical words as identical vectors everywhere.

This creates significant limitations for:

- Search Engines
- Recommendation Systems
- Chatbots
- Question Answering Systems

---

## How Modern Generative AI Solves This

Modern Large Language Models such as:

- GPT
- LLaMA
- Gemini
- Claude

use:

### Context-Aware Embeddings
The vector representation of a word changes depending on surrounding words.

### Self-Attention Mechanism
The model examines relationships between all words in a sentence before generating embeddings.

As a result:

- "light" in a food review receives one vector.
- "light" in an illumination context receives a different vector.

This enables accurate language understanding.

---

## Conclusion

This experiment successfully demonstrates the Polysemy Barrier in traditional NLP techniques. The Bag-of-Words approach cannot distinguish between different meanings of the same word because it relies solely on frequency counts. This limitation highlights the importance of Context-Aware Embeddings and Self-Attention mechanisms used in modern Generative AI systems.

---

## Author

Jagan PS

MCA – Generative AI Lab Assignment