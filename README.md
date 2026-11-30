# 🐾 Animal Knowledge Assistant using Retrieval-Augmented Generation (RAG)

![Python](https://img.shields.io/badge/Python-3.x-blue)
![LangChain](https://img.shields.io/badge/Framework-LangChain-green)
![ChromaDB](https://img.shields.io/badge/VectorDB-ChromaDB-orange)
![Hugging Face](https://img.shields.io/badge/Embeddings-Hugging%20Face-yellow)
![Google Gemini](https://img.shields.io/badge/LLM-Gemini%203.5%20Flash%20Lite-blueviolet)
![Project Level](https://img.shields.io/badge/Level-Beginner-success)

## 📌 Project Overview

This project is a beginner-level **Retrieval-Augmented Generation (RAG)** application developed using Python in Visual Studio Code.

The application answers questions using a predefined animal-related knowledge source provided directly as text within the Python script.

The text is divided into smaller chunks using LangChain's RecursiveCharacterTextSplitter. These chunks are converted into numerical vector embeddings using Hugging Face Sentence Transformers and stored in ChromaDB.

When a user submits a question, the application retrieves relevant text chunks through similarity search and uses Google Gemini to generate an answer based on the retrieved context.

This project demonstrates the fundamental workflow of connecting an external knowledge source with a Large Language Model (LLM).

## 🎯 Project Objectives

- Understand the fundamentals of Retrieval-Augmented Generation.
- Learn how text chunking and overlap work.
- Generate text embeddings using Hugging Face Sentence Transformers.
- Store vector embeddings using ChromaDB.
- Retrieve relevant information using semantic similarity search.
- Integrate a Large Language Model with retrieved context.
- Understand how different components work together in a RAG pipeline.

## 🛠️ Technologies and Tools Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Visual Studio Code | Development environment |
| LangChain | RAG pipeline integration |
| RecursiveCharacterTextSplitter | Text chunking |
| Hugging Face | Embedding model integration |
| all-MiniLM-L6-v2 | Text embedding model |
| ChromaDB | Vector database |
| Google Gemini 3.5 Flash Lite | Answer generation |
| ChatGoogleGenerativeAI | Gemini integration |
| python-dotenv | Environment variable management |

## 🏗️ RAG Architecture

The application follows this workflow:

**Predefined Animal Text → Text Chunking → Embedding Generation → ChromaDB Vector Storage → Similarity Search → Retrieved Context → Google Gemini → Generated Answer**

### 1. Knowledge Source Preparation

Animal-related information is provided directly as a predefined text variable within the Python script.

The knowledge source covers:

- General characteristics of animals.
- Vertebrates and invertebrates.
- Mammals.
- Birds.
- Reptiles.
- Amphibians.
- Fish.
- Insects.

### 2. Text Chunking

Implemented `RecursiveCharacterTextSplitter` from LangChain to divide the knowledge source into smaller and manageable chunks.

**Current Configuration:**

| Parameter | Value |
|---|---:|
| Chunk Size | 450 characters |
| Chunk Overlap | 80 characters |
| Length Function | `len` |
| Generated Chunks | 6 in the recorded execution |

### 3. Embedding Generation

Used the Hugging Face Sentence Transformers model:

`sentence-transformers/all-MiniLM-L6-v2`

The embedding model converts text chunks into numerical vector representations.

**Embedding Dimension:** 384.

### 4. Vector Database

Integrated ChromaDB to store text chunks and their corresponding vector embeddings.

**Persistence Directory:** `./chroma_db`

### 5. Semantic Retrieval

Implemented similarity search using ChromaDB to retrieve relevant text chunks based on user queries.

The direct similarity search experiment uses:

```python
res = vec_store.similarity_search(q, k=2)
```

The `k=2` parameter requests the two most similar results.

### 6. LLM Integration

Integrated Google Gemini through LangChain using:

- **Model:** `gemini-3.5-flash-lite`
- **Integration:** `ChatGoogleGenerativeAI`
- **Configured Temperature:** `0.5`

The integration reported that the temperature parameter is ignored because the selected model uses fixed sampling defaults.

### 7. RAG Question Answering

Used LangChain's `RetrievalQA` with the `stuff` chain type.

The retrieved context is passed to Google Gemini to generate answers based on the available animal-related knowledge.

## 💬 Sample Questions Tested

The application was tested using the following questions:

1. What is an animal?
2. What are the types of animals?
3. Is a bird an animal?

The application generated responses using the predefined animal knowledge source.

## 📚 Key Learnings

Through this hands-on project, I explored:

- How text chunking prepares information for retrieval.
- How chunk size and overlap influence document segmentation.
- How embeddings represent text numerically.
- How vector databases store and retrieve information.
- How similarity search finds relevant text chunks.
- How retrieved context is passed to an LLM.
- How LangChain connects retrieval and answer generation.

## ⚠️ Current Limitations

This is an initial learning prototype. The following limitations have been identified:

- The knowledge source is predefined directly inside Python.
- PDF and external document uploading are not implemented.
- Initial similarity-search testing returned identical content in both top-two results for one query.
- Duplicate retrieval results require further investigation.
- Document metadata and source citations have not been implemented.
- Retrieval quality has not yet been formally evaluated.

## 🚀 Future Improvements

- Investigate and resolve duplicate retrieval results.
- Experiment with different chunk sizes and overlap values.
- Implement TXT and PDF document ingestion.
- Support multiple knowledge sources.
- Add document metadata and source references.
- Explore advanced retrieval techniques such as hybrid search and reranking.
- Introduce systematic RAG evaluation.
- Develop a user-friendly interface using Streamlit.

## 📌 Project Status

**Status:** Beginner-Level RAG Learning Prototype.

Developed as part of my hands-on learning journey into Generative AI, Large Language Models (LLMs), Python and Retrieval-Augmented Generation.

## 👨‍💻 Author

**R. Praveen Kumar**

Interested in Data Analytics, Python, Machine Learning and Generative AI.

---

*Learning by building. Improving through experimentation.* 🚀
