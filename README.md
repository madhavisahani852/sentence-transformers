# Sentence Transformers – Embeddings, Similarity, Semantic Search & Clustering

This notebook demonstrates how to use the **Sentence Transformers** library to generate sentence embeddings and perform various Natural Language Processing (NLP) tasks such as semantic similarity, semantic search, and sentence clustering.

## Features

- Generate sentence embeddings using pre-trained transformer models
- Compute cosine similarity between sentences
- Find the most similar sentence pairs
- Perform semantic search using embeddings
- Cluster semantically similar sentences using K-Means

## Technologies Used

- Python
- Sentence Transformers
- PyTorch
- NumPy
- Scikit-learn
- Hugging Face Models

## Models Used

- `sentence-transformers/all-MiniLM-L6-v2`
- `clips/mfaq`

## Topics Covered

### 1. Sentence Embeddings
Generate dense vector representations of sentences using a pre-trained Sentence Transformer model.

### 2. Cosine Similarity
Measure semantic similarity between two or more sentences using cosine similarity.

### 3. Similarity Matrix
Create a similarity matrix to compare multiple sentences and identify the closest pairs.

### 4. Semantic Search
Encode a query and a collection of candidate answers, then retrieve the most relevant answer based on embedding similarity.

### 5. Sentence Clustering
Group semantically related sentences using the K-Means clustering algorithm.

## Installation

Install the required package:

```bash
pip install -U sentence-transformers
```

## Project Structure

```
sentence_transformers.ipynb
README.md
```

## Learning Outcomes

By completing this notebook, you will understand how to:

- Generate high-quality sentence embeddings
- Compare sentence meanings using cosine similarity
- Perform semantic search without keyword matching
- Retrieve the most relevant text using vector similarity
- Cluster sentences based on semantic meaning
- Use pre-trained embedding models from Hugging Face

## Applications

- Semantic Search
- Question Answering
- Document Retrieval
- Chatbots
- Recommendation Systems
- Duplicate Question Detection
- Text Clustering
- Information Retrieval
- Retrieval-Augmented Generation (RAG)


## References

- Sentence Transformers Documentation: https://www.sbert.net/
- Hugging Face: https://huggingface.co/
- Scikit-learn: https://scikit-learn.org/

## Author

**Madhavi sahani**
```
