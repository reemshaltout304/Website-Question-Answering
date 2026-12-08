# Website Question Answering (QA)

## Project Overview

This project explores building a Website-based Question Answering (QA) system that extracts information from web pages and attempts to answer user questions based on the collected content.

The project uses the Youm7 (اليوم السابع) website as a source of Arabic news content and experiments with different NLP and Transformer-based Question Answering models.

## Project Workflow

1. **Web Scraping:** Extract text content from website pages using Requests and BeautifulSoup.
2. **Text Preprocessing:** Clean and collect extracted text.
3. **Text Chunking:** Split the collected content into smaller text chunks.
4. **Information Retrieval:** Experiment with BM25-based retrieval to identify relevant text chunks.
5. **Question Answering:** Use Transformer-based QA models to generate answers based on retrieved context.

## Models Explored

The notebook experiments with the following models:

- `distilbert-base-uncased-distilled-squad`
- `t5-base`
- `deepset/xlm-roberta-large-squad2`
- `asafaya/bert-base-arabic`

These experiments explore the use of different pretrained models for question answering over extracted website content.

## Technologies & Libraries

- Python
- Requests
- BeautifulSoup
- Selenium (installed in the notebook)
- Hugging Face Transformers
- PyTorch
- NLTK
- spaCy
- BM25 (rank_bm25)
- Datasets

## Example Use Case

A user asks a question about information published on the website.

The system:
- Extracts website content.
- Processes and splits the text.
- Searches for potentially relevant content.
- Passes selected context to a Question Answering model.
- Returns a predicted answer.

## How to Run

1. Open the notebook using Google Colab.
2. Install the required libraries.
3. Run the web scraping cells to collect website content.
4. Execute the preprocessing and chunking steps.
5. Run the retrieval and Question Answering experiments.
6. Enter questions and inspect the generated answers.

## Current Limitations

- The project is an experimental prototype and has not been validated as a reliable QA system.
- Some pretrained models are not specifically fine-tuned for the intended Arabic Question Answering task.
- Some model checkpoints initialize QA output layers with random weights.
- BM25 retrieval requires proper initialization and integration before the complete retrieval pipeline can run reliably.
- The current notebook does not provide a complete and validated fine-tuning pipeline.
- Generated answers may be inaccurate or irrelevant to the input question.
- Results depend on the availability and structure of the target website.

## Future Improvements

- Use Arabic Question Answering models fine-tuned on suitable datasets.
- Improve Arabic text preprocessing and chunking.
- Complete and optimize BM25-based retrieval.
- Implement a reliable end-to-end Retrieval-Augmented Question Answering pipeline.
- Evaluate answer quality using appropriate QA metrics.
- Add a user-friendly interface for asking questions.

## Project Status

Experimental Prototype – Further development and evaluation are required.

---

**Author:** Reem Shaltout

**Field:** Artificial Intelligence | NLP | Question Answering Systems
