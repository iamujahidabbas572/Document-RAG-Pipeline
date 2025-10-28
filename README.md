# Document-RAG-Pipeline

This repository contains the implementation of a Retrieval-Augmented Generation (RAG) system developed for GenAI Assignment #3. 

## Overview
The project focuses on extracting text and OCR from PDF documents, chunking them, and generating embeddings for downstream retrieval tasks. 

### Key Technologies
- **LangChain** & **FAISS**: For text processing, splitting, and vector database management.
- **PyTesseract** & **pdf2image**: For extracting text from image-based PDFs (OCR).
- **Sentence-Transformers**: Uses `all-MiniLM-L6-v2` for efficient generation of embeddings.
- **Unstructured**: For PDF parsing and metadata extraction.

## Project Structure
- `RAG.ipynb`: The main Jupyter Notebook containing the full RAG pipeline implementation.
- `GenAI_Assignment_3.pdf`: The problem statement and instructions for the assignment.
- `Data/`: Directory containing source PDF documents (e.g., Annual Reports, Financials, and Handbooks) to be processed.
- `RAG.mp4`: A video demonstration of the pipeline execution.

## Setup Instructions

1. Install the required dependencies:
   ```bash
   pip install langchain faiss-cpu openai pytesseract pdf2image sentence-transformers unstructured
   ```
2. You also need to have `tesseract-ocr` and `poppler-utils` installed on your system:
   ```bash
   sudo apt install tesseract-ocr poppler-utils -y
   ```
3. Open `RAG.ipynb` in Jupyter Notebook or Google Colab and run the cells to process the PDFs.
