## AI Product Support & Troubleshooting Assistant

An AI-powered Product Support Assistant built using Retrieval-Augmented Generation (RAG). It allows users to ask questions about product manuals and receive context-based answers using an LLM.

## Project Overview

This project uses a Lenovo ThinkPad user manual as its knowledge source. Users can ask troubleshooting questions, and the assistant retrieves relevant information from the manual to generate answers.

## Features

- PDF document loading and text extraction
- Text chunking using LangChain
- Text embeddings using HuggingFace
- Vector storage and similarity search using ChromaDB
- Context-based answer generation using Groq LLM
- Source page references
- Gradio interactive interface
- Refusal when information is unavailable in the retrieved context

## Tech Stack

- Python
- LangChain
- PyPDF
- HuggingFace Embeddings
- ChromaDB
- Groq LLM
- Gradio
- Google Colab

## RAG Workflow

1. Upload the product manual in PDF format.
2. Extract text from the PDF.
3. Split extracted text into smaller chunks.
4. Convert chunks into numerical embeddings.
5. Store embeddings in ChromaDB.
6. Retrieve relevant chunks based on the user's question.
7. Pass the retrieved context to the Groq LLM.
8. Generate an answer based on the manual.
9. Display the answer through Gradio.

## How to Run

1. Open the Google Colab notebook.
2. Install the required dependencies.
3. Upload your product manual PDF.
4. Configure your Groq API key securely using Colab Secrets.
5. Run the notebook cells in order.
6. Launch the Gradio interface.
7. Ask questions about the product manual.

## Project Files

- 'AI_Product_Support_Assistant.ipynb' – Main project notebook.

## Future Improvements

- Support for multiple product manuals.
- Improved document retrieval.
- Conversation history.
- Support for additional document formats.

## Author

Baswa Kavya

