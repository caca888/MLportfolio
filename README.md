# RAG techniques on Azure OpenAI

A study of 16 techniques for retrieval-augmented generation (RAG), adapted to run on
Azure OpenAI. The question behind it: which technique helps with which kind of retrieval
problem?

> The notebooks are adapted from [RAG_Techniques](https://github.com/NirDiamant/RAG_Techniques)
> by Nir Diamant. My part is the move to Azure OpenAI and working through each technique.
> Details and licence: [rag/CREDITS.md](rag/CREDITS.md).

![RAG system overview](img/rag.jpeg)

## Which technique for which problem

**The question does not match the wording of the documents**

| Technique | Idea | Notebook |
|---|---|---|
| Query transformation | Rewrite the question, make it more general, or split it into parts | [05](rag/05_query_transformation.ipynb) |
| Hypothetical document (HyDE) | Search with an invented answer instead of the question | [06](rag/06_hypothetical_Doc_Emb.ipynb) |
| Document augmentation | Store likely questions together with each text passage | [10](rag/10_Document_Augmentation.ipynb) |
| Hybrid search | Combine vector search with keyword search (BM25) | [11](rag/11_fusion_retrieval.ipynb) |

**The retrieved text lacks context or contains too much noise**

| Technique | Idea | Notebook |
|---|---|---|
| Context enrichment | Return the neighbouring passages as well | [07](rag/07_context_enrichment.ipynb) |
| Semantic chunking | Split text where the topic changes, not at a fixed length | [08](rag/08_semantic_chunking_document.ipynb) |
| Contextual compression | Keep only the parts that answer the question | [09](rag/09_contextual_compression.ipynb) |
| Reranking | Sort the first results again with a stronger model | [12](rag/12_reranking.ipynb) |

**The document collection is large or strongly connected**

| Technique | Idea | Notebook |
|---|---|---|
| Hierarchical indices | Search summaries first, then the details | [13](rag/13_hierarchical_indices.ipynb) |
| GraphRAG | Search a graph of connected concepts | [17](rag/17_graphrag.ipynb) |
| RAPTOR | Build a tree of summaries on several levels | [18](rag/18_raptor.ipynb) |

**The system should check or improve itself**

| Technique | Idea | Notebook |
|---|---|---|
| Feedback loop | Use user ratings to improve later searches | [14](rag/14_retrieval_with_feedback.ipynb) |
| Adaptive retrieval | Choose the search strategy by type of question | [15](rag/15_adaptive_retrieval.ipynb) |
| Explainable retrieval | Say why each passage was selected | [16](rag/16_explainable_retrieval.ipynb) |
| Self-RAG | Decide whether to search, then check the answer against the sources | [19](rag/19_self_rag.ipynb) |
| Corrective RAG | Rate the results and search the web when they are weak | [20](rag/20_corrective_rag.ipynb) |

## Run it

You need Python 3 and an Azure OpenAI resource with one chat model and one embedding model.

```bash
cd rag
pip install -r requirements.txt
cp .env-sample .env    # add your Azure OpenAI settings
python rag.py
```

`rag.py` builds a basic RAG system on the sample PDF and evaluates it with
[deepeval](https://github.com/confident-ai/deepeval). The notebooks use the same settings.

## Status

The code dates from November 2024 and uses the library versions from that time. Notebooks
12, 13, 15, 17, 18 and 20 did not run to the end in the last saved run and need an update.

## Author

Song Lin · [LinkedIn](https://www.linkedin.com/in/song-lin-887590234/)
