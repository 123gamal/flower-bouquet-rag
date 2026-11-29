# Flower Bouquet RAG

![Python](https://img.shields.io/badge/Python-3-blue) ![Streamlit](https://img.shields.io/badge/Streamlit-app-FF4B4B)

A flower image retrieval demo that indexes images from the Hugging Face `huggan/flowers-102-categories` dataset with OpenCLIP embeddings and ChromaDB, then presents query results through a Streamlit interface or CLI.

## Features

- Loads the Flowers-102 dataset and retrieves flower images by visual/text query.
- Stores image embeddings in a persistent ChromaDB collection.
- Displays retrieved images and similarity results.
- Provides a Streamlit interface with an LLM-backed response path and a command-line retrieval script.

## Tech stack

Python, Streamlit, Hugging Face Datasets, ChromaDB, OpenCLIP, Pillow, Matplotlib, and LangChain OpenAI integration.

## Project structure

```text
flower_bouquet_cli.py  CLI dataset indexing and retrieval
streamlit_app.py       Interactive image retrieval app
data/                  Generated ChromaDB storage (ignored)
dataset/               Downloaded dataset assets (ignored)
```

## Installation and setup

Install Python dependencies for Streamlit, datasets, ChromaDB, OpenCLIP, Pillow, Matplotlib, python-dotenv, and the LangChain OpenAI integration. The dataset is fetched from Hugging Face on first use. Set `OPENAI_API_KEY` in a local `.env` file if using the LLM response path; never commit that file.

## Usage

```bash
streamlit run streamlit_app.py
python flower_bouquet_cli.py
```

The first run may download the dataset and image embedding model and create local data storage.

## Screenshots

<!-- Add a screenshot of flower search results here. -->

## Author

123gamal


## Environment configuration

Copy .env.example to .env, fill in the required local values, and keep .env untracked.

