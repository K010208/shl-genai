# SHL GenAI Assessment Recommendation System

This project implements a GenAI-powered recommendation system for SHL assessments based on job role descriptions.

## Approach
- Scraped SHL individual assessment catalog
- Generated sentence embeddings using Sentence Transformers
- Implemented FAISS-based semantic search
- Added deterministic fallback logic for robustness
- Performed qualitative evaluation using representative job queries
- Implemented a FastAPI-style API interface (simulated due to notebook constraints)

## Tech Stack
- Python
- Pandas, NumPy
- Sentence-Transformers
- FAISS
- FastAPI (logic)
- Google Colab

## Evaluation
Due to the absence of labeled training data, quantitative metrics such as Recall@10 could not be computed. The system was evaluated qualitatively using multiple job-role queries.

## How to Run
Open the notebook in Google Colab and run all cells sequentially.

## Author
Khushi Chauhan
