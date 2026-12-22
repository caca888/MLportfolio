# Credits

The notebooks and helper code in this folder are adapted from
**[RAG_Techniques](https://github.com/NirDiamant/RAG_Techniques) by Nir Diamant**.
The techniques, the structure of most notebooks, `helper_functions.py`, the evaluation
script, the question set and the sample PDF come from that project. Its licence is in
[LICENSE](LICENSE).

## What I changed

- Moved the language model and embedding calls to **Azure OpenAI**, with all endpoints and
  deployments read from environment variables
- Adapted the evaluation script to an Azure OpenAI model
- Rewrote and shortened explanations while working through each technique

## Which notebook comes from where

| Notebook here | Original |
|---|---|
| 05_query_transformation | query_transformations |
| 06_hypothetical_Doc_Emb | HyDe_Hypothetical_Document_Embedding |
| 07_context_enrichment | context_enrichment_window_around_chunk |
| 08_semantic_chunking_document | semantic_chunking |
| 09_contextual_compression | contextual_compression |
| 10_Document_Augmentation | document_augmentation |
| 11_fusion_retrieval | fusion_retrieval |
| 12_reranking | reranking |
| 13_hierarchical_indices | hierarchical_indices |
| 14_retrieval_with_feedback | retrieval_with_feedback_loop |
| 15_adaptive_retrieval | adaptive_retrieval |
| 16_explainable_retrieval | explainable_retrieval |
| 17_graphrag | graph_rag |
| 18_raptor | raptor |
| 19_self_rag | self_rag |
| 20_corrective_rag | crag |
