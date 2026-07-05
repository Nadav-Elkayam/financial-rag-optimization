# Financial RAG Pipeline & Optimization (FinanceBench)

An advanced Retrieval-Augmented Generation (RAG) pipeline built to extract accurate financial insights from the FinanceBench dataset, featuring rigorous multi-dimensional evaluation and iterative improvement experiments.

## Overview
Evaluating RAG systems on financial documents requires high precision due to complex tables and dense numerical data. This project implements an production-grade RAG pipeline, benchmarks its initial baseline performance, and applies targeted optimization strategies to improve retrieval and generation quality.

## Evaluation Framework
The pipeline was rigorously evaluated across three critical dimensions:
- **Retrieval Hit-Rate:** Measuring the percentage of queries where the ground-truth context was successfully retrieved.
- **Faithfulness (Groundedness):** Ensuring the LLM's response is derived strictly from the retrieved context without hallucinations.
- **Correctness:** Verifying the accuracy of the generated answer against the dataset's ground truth.

## Optimization & Experimentation Cycles
To bridge performance gaps discovered in the naive baseline, iterative experiments were conducted:
- **Chunking Strategies:** Tuning chunk sizes and overlaps to preserve financial context and tabular structures.
- **Embedding & Retrieval Tuning:** Testing advanced retrieval parameters and top-k thresholds.
- **Generation Enhancement:** Prompt engineering and refinement iterations to eliminate formatting issues and numeric misinterpretations.

## Tech Stack
- **Development & Analysis:** Python, Jupyter Notebooks, Pandas
- **LLM & Infrastructure:** Nebius Cloud Environment