# OCR to RAG

> Using OCR output for Retrieval-Augmented Generation pipelines that enable LLMs to answer questions over document collections.

## Overview

OCR-to-RAG is the pipeline pattern of converting document images and PDFs into text via OCR, chunking that text, embedding it into a vector store, and retrieving relevant chunks to augment LLM prompts. This enables question-answering, summarization, and analysis over large document collections that would otherwise be inaccessible to language models.

The quality of OCR output directly impacts RAG performance. Poor OCR creates noisy embeddings, reduces retrieval accuracy, and causes LLM hallucination. The choice of OCR engine, chunking strategy, and whether to preserve document structure all significantly affect downstream RAG quality.

## Requirements

| Requirement | Typical Specification |
|-------------|----------------------|
| **Input** | Scanned PDFs, image-based documents, mixed PDF collections |
| **Output** | Searchable vector store with document chunks |
| **OCR quality** | High accuracy with preserved structure (headings, tables) |
| **Chunking** | Semantically coherent chunks (500-1500 tokens) |
| **Retrieval** | Sub-second query latency |
| **Scale** | 1K-1M+ documents |

## Pipeline Architecture

```
OCR-to-RAG Pipeline
=====================

1. Document Ingestion
   PDFs / Images / Scans → Format detection → Queue
        |
        v
2. OCR Processing
   ┌─────────────────────────────────────────┐
   │ Native PDF → Extract text layer         │
   │ Scanned PDF → OCR (Mistral/Surya/etc.)  │
   │ Images → OCR                            │
   │ Output: Structured Markdown             │
   └─────────┬───────────────────────────────┘
             |
             v
3. Chunking
   Markdown → Heading-aware splitting → Overlap
   Preserve tables as single chunks
   Maintain metadata (page, section, source)
        |
        v
4. Embedding
   Chunks → Embedding model → Vectors
   Store with metadata in vector database
        |
        v
5. Retrieval + Generation
   Query → Embed → Search → Top-K chunks
   Chunks + Query → LLM → Answer with citations
```

## Recommended Tools

### OCR Layer

| Tool | Output Quality | Speed | Cost | Best For |
|------|---------------|-------|------|----------|
| [Mistral OCR](../models/cloud-apis/mistral-ocr.md) | Excellent Markdown | Fast | $1/1K | Best overall for RAG |
| [Surya](../models/deep-learning/end-to-end/surya.md) | Good structure | Moderate | Free | Self-hosted RAG |
| [Google Gemini](../models/cloud-apis/google-gemini.md) | Flexible | Moderate | ~$1-10/1K | Understanding needed |
| [marker](https://github.com/VikParuchuri/marker) | Excellent Markdown | Moderate | Free | PDF-to-Markdown |
| [PaddleOCR](../models/deep-learning/cnn-attention/paddleocr.md) | Basic text | Fast | Free | High volume, basic |

### Chunking and Embedding

| Component | Recommended Tools |
|-----------|------------------|
| **Chunking** | LangChain MarkdownHeaderTextSplitter, Unstructured, LlamaIndex |
| **Embedding** | OpenAI text-embedding-3-small, Cohere embed-v4, BGE-M3 |
| **Vector Store** | Pinecone, Weaviate, Qdrant, ChromaDB, pgvector |
| **Orchestration** | LangChain, LlamaIndex, Haystack |

## Implementation Guide

### Complete Pipeline with Mistral OCR + LangChain

```python
from mistralai import Mistral
from langchain.text_splitter import MarkdownHeaderTextSplitter
from langchain_openai import OpenAIEmbeddings
from langchain_community.vectorstores import Chroma

# Step 1: OCR with Mistral
mistral = Mistral(api_key="MISTRAL_KEY")

def ocr_document(pdf_path: str) -> str:
    """Convert PDF to Markdown using Mistral OCR."""
    import base64
    with open(pdf_path, "rb") as f:
        doc_data = base64.b64encode(f.read()).decode()

    response = mistral.ocr.process(
        model="mistral-ocr-latest",
        document={"type": "document_base64", "document_base64": doc_data}
    )

    return "\n\n".join([page.markdown for page in response.pages])

# Step 2: Structure-aware chunking
def chunk_markdown(markdown: str, source: str) -> list[dict]:
    """Split Markdown into heading-aware chunks."""
    splitter = MarkdownHeaderTextSplitter(
        headers_to_split_on=[
            ("#", "heading_1"),
            ("##", "heading_2"),
            ("###", "heading_3"),
        ]
    )

    chunks = splitter.split_text(markdown)

    # Add metadata
    for chunk in chunks:
        chunk.metadata["source"] = source

    return chunks

# Step 3: Embed and store
embeddings = OpenAIEmbeddings(model="text-embedding-3-small")
vectorstore = Chroma(
    embedding_function=embeddings,
    persist_directory="./ocr_vectorstore"
)

def ingest_document(pdf_path: str):
    """Full pipeline: OCR → Chunk → Embed → Store."""
    markdown = ocr_document(pdf_path)
    chunks = chunk_markdown(markdown, source=pdf_path)
    vectorstore.add_documents(chunks)

# Step 4: Query
def query_documents(question: str, k: int = 5) -> str:
    """Retrieve relevant chunks and generate answer."""
    docs = vectorstore.similarity_search(question, k=k)

    context = "\n\n".join([
        f"[Source: {d.metadata.get('source', 'unknown')}]\n{d.page_content}"
        for d in docs
    ])

    # Use any LLM for generation
    from openai import OpenAI
    client = OpenAI()
    response = client.chat.completions.create(
        model="gpt-4o",
        messages=[
            {"role": "system", "content":
                "Answer based on the provided context. "
                "Cite sources. Say 'not found' if the answer "
                "isn't in the context."},
            {"role": "user", "content":
                f"Context:\n{context}\n\nQuestion: {question}"}
        ]
    )
    return response.choices[0].message.content
```

### Table-Aware Chunking

```python
import re

def chunk_with_tables(markdown: str, max_tokens: int = 1000) -> list[str]:
    """Split Markdown preserving tables as atomic chunks."""
    # Split on double newlines but keep tables together
    blocks = re.split(r'\n\n(?!\|)', markdown)

    chunks = []
    current_chunk = ""

    for block in blocks:
        # If block is a table, keep it as a single chunk
        if block.strip().startswith('|'):
            if current_chunk:
                chunks.append(current_chunk.strip())
                current_chunk = ""
            chunks.append(block.strip())
        elif len(current_chunk) + len(block) < max_tokens * 4:
            current_chunk += "\n\n" + block
        else:
            if current_chunk:
                chunks.append(current_chunk.strip())
            current_chunk = block

    if current_chunk:
        chunks.append(current_chunk.strip())

    return chunks
```

## Best Practices

### OCR Quality for RAG
- Use Markdown-producing OCR (Mistral OCR, marker) for structure preservation
- Preserve heading hierarchy for semantic chunking
- Keep tables intact as single chunks
- Include page numbers in metadata for citation

### Chunking Strategy
- Use heading-aware splitting (not fixed character counts)
- Keep chunks at 500-1500 tokens for optimal retrieval
- Add 50-100 token overlap between sequential chunks
- Never split tables, code blocks, or lists across chunks

### Embedding and Retrieval
- Use embedding models with 8K+ token context for longer chunks
- Implement hybrid search (vector + keyword) for better recall
- Re-rank retrieved chunks before sending to LLM
- Store both chunk text and original Markdown for display

### Quality Monitoring
- Sample and review OCR output quality regularly
- Track retrieval metrics (MRR, recall@k) over time
- Monitor LLM answer quality with human evaluation
- Compare OCR engines periodically as new models release

## See Also

- [Document OCR](document-ocr.md) for general OCR pipeline guidance
- [Mistral OCR](../models/cloud-apis/mistral-ocr.md) for best-in-class Markdown output
- [Surya](../models/deep-learning/end-to-end/surya.md) for self-hosted OCR
- [Batch vs Streaming](../deployment/batch-vs-streaming.md) for processing strategies
