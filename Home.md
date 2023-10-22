# Project roadmap

## 1. Environment and Setup

Right now, the project can be installed on Ubuntu Linux, or it can be run in GitHub Codespace. Ubuntu support is documented on the top level Readme page. GitHub Codespace setup documentation is not written yet (as of Oct 22, 2023). Tasks:

### 1.1. Add GitHub Codespace setup documentation
This will help developers come up to speed and do coding in GitHub Codespace.

### 1.2. Port to Windows, and add Windows setup documentation.
This will help developers working on Windows. The production setup will still be an Ubuntu setup - the Windows environment is for development only.

### 1.3. Port to Macbook environment, and add Macbook setup documentation.
This will help developers working on Mac.

## 2. Ingestion features

### 2.1. Add analytiq-docstore documentation

The analytiq-docstore format is pretty simple, but needs to be documented. The ingestion pipelines will write to the docstore directly (at least in the initial implementation). In a later phase, the ingestion pipelines can write to the docstore through new APIs we can implement.

### 2.2. Implement scraper for [Lexington Public Records Portal](http://records.lexingtonma.gov/weblink/Browse.aspx?dbid=0&cr=1).
   * Needs to save output to analytiq-docstore format

### 2.3. Implement similar scraper for https://www.lexingtonma.gov/, starting with the budget docs at https://www.lexingtonma.gov/360/Budget
   * Needs to save output to analytiq-docstore format

## 3. Parser support
### 3.1. Fix PDF parser issues where text is parsed as italics instead of plain text.

### 3.2. Add support for parsing tables (this is difficult!)

## 4. Retrieval-augmentation (RAG) features

### 4.1. Improve quality of responses, using various RAG strategies available within or outside LangChain 
   * We're not fully utilizing the LangChain strategies for chunk reranking, for example

### 4.2. Add support for OpenAI text embeddings
   * Right now, we only support the standard embedding format available in ChromaDB

### 4.3. Add support for LLama2 open source language model
   * Right now, we only support GPT4 and GPT3.5

4.4. Add support for Weaviate DB
   * Right now, we only support ChromaDB


## 5. Quality Checking 

### 5.1. Implement quality checking framework, to be able to compare programmatically different configuration choices

## 6. Documentation

### 6.1 Add user documentation

### 6.2 Add developer documentation

## 7. Productize as LexObserver web site

### 7.1. Set up either as a separate web site, or as a web site embedded within LexObserver.

### 7.2. Build public records ingestion pipeline for production.


