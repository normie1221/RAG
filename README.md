# Voice-based RAG

This project is a voice-based Retrieval-Augmented Generation (RAG) application that allows you to ask questions about the content of an audio file.

## Features

-   Upload audio files (`.mp3`, `.wav`).
-   Transcribe audio to text using OpenAI's Whisper.
-   Ask questions about the audio content.
-   Uses a Retrieval-Augmented Generation pipeline to answer questions.
-   Built with Streamlit, LangChain, and Ollama.

## How to run

1.  **Install dependencies:**

    ```bash
    pip install -r requirements.txt
    ```

2.  **Run the Streamlit application:**

    ```bash
    streamlit run voice_rag.py
    ```

## Dependencies

-   `streamlit`
-   `langchain_core`
-   `langchain_community`
-   `langchain_ollama`
-   `openai-whisper`
