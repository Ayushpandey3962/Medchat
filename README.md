# Medical Chatbot

A complete end-to-end Medical Chatbot using Retrieval-Augmented Generation (RAG) with LangChain, Pinecone, and Flask.

## Features
- **RAG Architecture**: Combines LLMs with vector search for accurate medical answers.
- **Pinecone Vector DB**: Efficient semantic search over medical documents.
- **Flask Web App**: Modern, responsive chat interface.
- **Premium Design**: Glassmorphism UI with smooth animations.

## Setup

1. **Clone the repository** (if not already done):
   ```bash
   git clone <repo-url>
   cd Medical-Chatbot
   ```

2. **Install Dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

3. **Environment Variables**:
   Create a `.env` file in the root directory with your API keys:
   ```
   PINECONE_API_KEY=your_key
   OPENAI_API_KEY=your_key
   ```

4. **Prepare Data**:
   - Place your medical PDF documents in the `data/` folder.
   - Run the ingestion script to process and index the documents:
     ```bash
     python store_index.py
     ```

5. **Run the Application**:
   ```bash
   python app.py
   ```
   Open your browser at `http://localhost:8080`.

## Project Structure
- `src/`: Helper functions and prompts.
- `templates/`: HTML templates.
- `static/`: CSS and assets.
- `data/`: Place PDF files here.
- `app.py`: Main Flask application.
- `store_index.py`: Script to ingest data into Pinecone.

## Note
This project is configured to run locally. AWS deployment configurations have been removed for simplicity.
