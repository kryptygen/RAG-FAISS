This is a RAG agent which runs on python. 
Langchain is used to perform extractions and chunking on the data.
Ollama embedding is used to perform the embedding on the data chunks
FAISS is the vector database which stores the embeddings and it also performs the similarity search on demand.
AWS bedrock is the provider for the LLM used in this agent. 
"prompt.xml" is the prompt template which allows the LLM to generate response correctly based on the chunk context and the user prompt
