# ragchatbot
# RAG Chatbot – Resume SearchBot

An AI-powered Resume SearchBot built using Retrieval-Augmented Generation (RAG) that allows users to upload PDF resumes and ask questions about their content. The chatbot retrieves relevant information from the uploaded documents and generates context-aware responses using a Large Language Model (LLM).

## Features

- Upload and process PDF resumes.
- Extract and retrieve relevant information from documents.
- Ask natural-language questions about resume content.
- Generate context-aware answers using an LLM.
- Semantic search for finding relevant resume information.
- Interactive user interface built with Streamlit.

## Technologies Used

- Python
- Streamlit
- LangChain
- Groq LLM
- Retrieval-Augmented Generation (RAG)
- PDF Document Processing
- Vector Embeddings and Semantic Search

## How It Works

1. Upload a PDF resume through the Streamlit interface.
2. Extract and process the document content.
3. Split the content into smaller text chunks.
4. Convert text chunks into vector embeddings.
5. Retrieve relevant chunks based on the user's question.
6. Pass the retrieved context to the LLM.
7. Generate and display a relevant response.

## Objective

To simplify resume analysis and information retrieval using AI-powered document understanding, semantic search, and natural-language question answering.

## Application

The Resume SearchBot can help users quickly find specific information from resumes without manually reading the entire document.

## Future Enhancements

- Support multiple resume uploads.
- Compare multiple resumes.
- Extract skills and qualifications automatically.
- Generate candidate summaries.
