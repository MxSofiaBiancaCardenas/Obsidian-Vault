# Possible AI Implementations:
1. Create an efficient knowledge base with: 
	1. AHA Reports 
	2. OSHA standards 
	3. Manuals 
2. ~~Give AI suggestions for AHA report’s controls using the knowledge base~~ 
	1. ~~Drag and drop (frontend)~~ 
	2. ~~Convert to markdown (backend)~~ 
3. Text to speech for PowerPoint presentations 
    
4. User Interface 
	1. Simple (like ChatGPT) 
	2. Mobile Responsive 
	3. Hosted on a link where anyone can access 
	4. Drag and drop feature for word documents 
	5. Feature: 
		1. Convert to audio 
		2. Generate mp3 file 
		3. Analyze Document 
		4. Give suggestions (text generation)


# Roadmap

![[Pasted image 20251119145716.png]]


# My notes:
- [upload own add-in in word](https://github.com/OfficeDev/Word-Scenario-based-Add-in-Samples/tree/main/Word-Add-in-AIGC)
- text-to-speech
	- for drag&drop feature in ui (presentation files) muna
		- output muna
	- [transformers tts](https://huggingface.co/docs/transformers/en/tasks/text-to-speech)
	- [parler-tts](https://huggingface.co/collections/parler-tts/parler-tts-fully-open-source-high-quality-tts)
- DigitalOcean
	- [Build An AI Customer Support Agent With GPT-OSS](https://www.linkedin.com/pulse/build-ai-customer-support-agent-gpt-oss-digitalocean-d3jfc/)
	- [How To Build An AI Agent Or AI ChatBot Using GenAI Platform On DigitalOcean & Add It To Your Website](https://www.youtube.com/watch?v=tr51qNg4rL4&t=2s)
	- supports Redis (open source database)

- [How to Build a Production-Ready RAG AI Agent in Python](https://www.youtube.com/watch?v=AUQJ9eeP-Ls)
	- Tools
		- Python (stack) - dedicated coding environment
		- Streamlit (frontend)
		- Qdrant - specific vector database which you can run locally
			- vector database - store all of the data in a vector format
		- Inngest - orchestration and observability
			- Orchestrate - manage and organize all of the steps that are happening inside of the AI application
			- a dashboard that shows all function runs
				- Execution time for each step
				- Input/output data at every stage
				- Error logs and stack traces
				- Ability to manually invoke functions for testing
		- LlamaIndex - ingesting PDFs
		- OpenAI - AI components, for LLM
	- Process
		- Project setup and dependencies
		- API Setup
		- Inngest Dev Server Setup
		- Vector Database Setup
			- setup using qdrant
		- Loading and Chunking PDFs
			- using llmaindex
		- Querying our VectorDB
		- Adding the frontend
		- Rate limiting, throttling & concurrency

- [Tools for building AI agents](https://www.reddit.com/r/AI_Agents/comments/1il8b1i/my_guide_on_what_tools_to_use_to_build_ai_agents/)
	- GPTs
	- n8n
		- open-source(?) and no code platform for workflow automation
		- can be used to build workflows that incorporate AI, such as using a large language model (LLM) chain, with added control for data validation and monitoring
	- CrewAI (Python)
		- python-based multi-agent orchestration framework for automation of multiagent workflows
	- CursorAI
		- IDE like VSCode
	- Streamlit
		- for UI 
		- a python package for building simple web UIs



- Reasearch if ChromaDB has cache
	- semantic cache in RAG [article](https://www.crossml.com/semantic-cache-to-improve-rag-system/) that uses chromaDB

- FAISS - opensource lib like chromadb


### RAG features from udemy
- re-ranking
- query re-writing
	- hit or miss if used alone
	- that's why he merged the chunks of rewritten question and original question then reranked it in fetch_context
- query expansion (i think this is context expansion)
- multiprocessing

Current RAG features
- re-ranking (uses llm)
- query re-writing (uses llm)
	- with merging the chunks of rewritten question and original question then reranking it
- caching
	- semantic search in the cache stored using ChromaDB and its similarity search built in function

### Notes for Current RAG
- no need to use `from langchain_core.messages import SystemMessage, HumanMessage` because make_rag_messages is mor accurate
	- SystemMessage, HumanMessage
		- Ignores history
		- Ignores retrieved chunks
		- No reranking/rewriting

- in langchain, the model should be openai/gpt-oss-20b only
- in litellm, the model should be groq/openai/gpt-oss-20b
- the gpt-oss from Groq is a tool-enabled model
	- may use Groq built-in tool
	- the completion is used for reranking and query rewriting
- caching
	- LangChain InMemoryCache
		- Stores cached LLM results in **RAM** while your program is running
		- Temporary — all data is lost when the program exits
	- LangChain SQLiteCahce
		- creates .db file
		- does not perform semantic caching only exact match caching (only prompt caching?)\
	- GPTCache
		- can do semantic caching?
	- litellm has built-in cache??
		- Redis Cache
		- Qdrant semantic cache
	- FAISS and Chroma[DB](https://huggingface.co/learn/cookbook/en/semantic_cache_chroma_vector_database)
		- ChromaDB = Vector Database
		- FAISS = Search Engine inside the database
	- ChromaDB can do semantic caching?


