### Multi-Document LLM Workflows Using watsonx.ai
This repository contains three Jupyter notebooks demonstrating end-to-end workflows that integrate IBM watsonx.ai with LangChain for document processing, querying, and optimization. Each notebook focuses on a distinct stage in preparing and interacting with documents for large language model (LLM) applications.


### 1. Document Loader for Different Sources

This notebook introduces how to use LangChain to load and standardize documents from various sources into a unified structure suitable for watsonx.ai processing.

Key Features

Demonstrates loading text, PDF, DOCX, JSON, CSV, and Markdown files.

Includes web data ingestion using BeautifulSoup and LangChain’s WebBaseLoader.

Shows use of tools including PyPDF, PyMuPDF, Unstructured, and Docx2Txt loaders.

Loads multiple file types simultaneously and prepares them for LLM consumption.

Highlights the compatibility of LangChain document objects with IBM watsonx.ai for intelligent querying and model training.​

### 2. Put Whole Document into Prompt and Ask the Model

This notebook illustrates how to feed entire documents directly into LLM prompts to generate coherent responses using IBM watsonx.ai as the inference engine.

Key Features

Implements WatsonxLLM and ModelInference APIs for working with watsonx.ai foundation models.

Builds and configures a model with parameters such as:

Maximum tokens

Demonstrates how to pass raw documents into model prompts for inference.

Shows practical troubleshooting for authentication and token issues.

Integrates LangChain prompt templates and LLM chains for structured querying.​

### 3. Splitting Techniques for Model

This notebook focuses on improving model efficiency and relevance by splitting long documents into smaller chunks before feeding them into a model.

Key Features

Introduces CharacterTextSplitter and RecursiveCharacterTextSplitter from LangChain.

Demonstrates controlled chunk size and overlap for optimal context retention.

Explains creating Document objects with associated metadata.

Shows how segmentation enhances LLM comprehension in multi-section documents.

The processed text chunks can be used as watsonx.ai model inputs for Retrieval-Augmented Generation (RAG) or context-aware QA systems.​

## Technology Stack

IBM watsonx.ai – for model inference using foundation models.

LangChain – for document processing, chaining, and LLM orchestration.

Python (Jupyter Notebooks) – for development and experimentation.

Supporting libraries – PyMuPDF, pypdf, nltk, pandas, BeautifulSoup4, and others for cross-format loading.

#### Usage Workflow

Use Document Loader for Different Sources to load and normalize data.

Use Put Whole Document into Prompt to query or summarize documents using watsonx.ai.

Use Splitting Techniques for Model to optimize context handling and reduce token consumption.

