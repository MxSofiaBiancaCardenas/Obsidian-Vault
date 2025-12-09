# [How to Build an Over-Engineered Retrieval System](https://towardsdatascience.com/how-to-build-an-overengineered-retrieval-system/)
- detailed and easy-to-understand article about RAG
	- [Collection of LLM resources](https://github.com/ilsilfverskiold/Awesome-LLM-Resources-List/tree/main)

## RAG Pipeline
- Query Optimizer
- Retrieve
- Rerank
- Context expansion
- LLM answer

## Methods
### Process different documents
- load and store data/documents
- they used Redis and Qdrant for data storage
	- Qdrant for 
		- semantic (searching?)
		- BM25 - a ranking function used in information retrieval, like search engines, to determine how relevant a document is to a user's search query
		- hybrid search
		- expand content fetch data from Redis
	- Redis - used for database, cache ?
- Chunking
	- it is important to understand the structure of your documents that will be chunked to avoid the risk of splitting each text the wrong way
- Ingesting tabular files
	- chunk tabular data, add context, and keep information connected with keys
	- may use semantic matching for messy queries
- Ingesting PDF docs
	- may use LlamaParse and Docling (but they are not perfect)
	- they created their own programmic logic by mapping sections and subsections for each element, and smart-merging snippets (i.e. not splitting mid-sentence)

- Building the retrieval pipeline
	- semantic, hybrid, and BM25 search (for retrieval system)
		- semantic search
			- embed dense vectors for each chunk of text using and embedding model (already did this)
				- they used OpenAI large embedding model (paid)
			- it can be useful to run multi-queries with different search methods to fetch the first chunks (though this also adds complexity)
		- hybrid and BM25 search
			- built a lexical index (sparse vectors) to support hybrid and BM25
			- BM25 works on exact tokens (for example, “ID 826384”) instead of returning “similar-meaning” text the way semantic search does
			- BM25 is token matching
			- hybrid search combines semantic and BM25
			- BM25 has issues when queries has mispellings
- multi-query optimizer
	- optimizing messy user queries by generating multiple targeted variations and selecting the right search method for each
	- Ex. 
		- Original query: why is everyone saying RAG doesn't scale? how are people fixing that?
		- Generated queries:
			- hybrid: RAG scalability issues
			- hybrid: solutions to RAG scaling challenges
- Re-rank (Adding a re-ranker)
	-  takes in several chunks and gives each one a relevancy score based on the original user query
	- you may build a custom re-ranker the understand what the queries are mostly about
- Context Expansion (Build the context)
	- need to build logic for which chunks to fetch and how (keys if they exist, or neighbors if there are any), fetch information in parallel, and then clean out the chunks further; 
	- once you have all the chunks (plus information on the documents themselves), you need to put them together, i.e. de-duping chunks, perhaps setting a limit on how far the system can expand, and highlighting which chunks were fetched and which were expanded
	- in context expansion, instead of deciding for the LLM, we send in more information so it can scan entire documents rather than isolated chunks
- Add in the LLM to answer

Their RAG latency
![[Pasted image 20251120143153.png]]


# [Agentic RAG Applications: Company Knowledge Slack Agents](https://towardsdatascience.com/agentic-rag-applications-company-knowledge-slack-agents/)

## Deployment Options
- may use serverless functions, to keep costs to a minimum
- ![[Pasted image 20251120143900.png]]

## Agent Framework Options
- LlamaIndex


## Vector Database Options
- ![[Pasted image 20251120144140.png]]
- highest potential are Weaviate, Milvus, pgvector, Redis, and Qdrant
- Qdrant and Milvus have pretty generous free tiers for their cloud options
- Cloud (for data storage)![[Pasted image 20251120144753.png]]

## LLM
![[Pasted image 20251120145008.png]]


## Architecture
- Processing documents
	- chunking (split up documents)
	- embedding
- Agent


## Techniques
- hybrid search (semantic and BM25)
- with re-ranking
	- not necessary to use a large model for re-ranking
- caching
	- cache the query’s embedding in larger systems to speed up retrieval
	- store recent source results for follow-up questions
- find a way to continuously update information
- long-term memory so it can understand past conversations
	- "For that, I’ve implemented some state by fetching history from the Slack API. This lets the agent see around 3–6 previous messages when responding"



**Prompt Caching** - exact match, exact words
**Semantic Caching** - the prompt may be in different words or different way of sentence structure, based on context


RAG technique[s](https://github.com/NirDiamant/RAG_Techniques)
Multimodal RAG from Langchain [cookbook](https://langchain-opentutorial.gitbook.io/langchain-opentutorial/19-cookbook/06-multimodal/10-geminimultimodalrag)
Upstage Document Parse
