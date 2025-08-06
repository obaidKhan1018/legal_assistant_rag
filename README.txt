
README

This project was created as part of a task given to me for my second interview. The goal was to build a legal assistant that can retrieve rulings and summaries from 2024 Ontario Superior Court (ONSC) cases using semantic search.

The system reads PDF case files, extracts the case name and citation, and prepares the text for better search results. I added eight sample legal questions to each document to improve how well the system responds to user queries. The documents are split into chunks and embedded using OpenAI's text-embedding-3-small model. These embeddings are stored using FAISS.

After the setup, users can ask questions like "What was the ruling in Peraziana v. Savage, 2024 ONSC 217?" and the system will retrieve relevant chunks and generate an answer using GPT.

The question-answering is handled using LangChain’s RetrievalQA with a custom prompt. The model answers strictly based on the provided context.

Instructions

1. Install the required libraries:
pip install langchain-openai langchain langchain_community jq pypdf faiss-cpu

2. Place the PDF files in your working directory (such as /content/ if using Colab)

3. Run the notebook: legal_assistant_canada.ipynb

4. After embedding the documents, run a query like:
query = "What was the ruling in Peraziana v. Savage, 2024 ONSC 217?"
result = qa_chain.invoke({"query": query})
print(result["result"])

This will return the ruling if it is found in the document, along with the source.

Notes

- The system works best with citation-based queries that include the case name or citation number
- If the prompt is too strict, the model might say "The documents do not contain an answer" even if the answer is there
- FAISS embeddings are saved in a folder called faiss_index, and can be reloaded later

This project shows how RAG (retrieval-augmented generation) can be applied to legal documents for fast and accurate answers.
