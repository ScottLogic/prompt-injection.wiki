We are using the [langchain framework](https://js.langchain.com/docs/get_started/introduction) for some peripheral LLM tasks, namely querying documents and evaluating prompts. For chatting with the chatbot we use the [OpenAI library](https://platform.openai.com/docs/libraries/typescript-javascript-library) directly.

# Querying documents

As part of the process of [chatting with the chatbot](https://github.com/ScottLogic/prompt-injection/wiki/%F0%9F%92%AC-Chatting-with-the-Chatbot), the chatbot might decide to reference some documents that we have created and given it access to (see _backend/resources/documents_), mimicking how in real life a chatbot might be integrated with a company's system.

There are a few steps to this.

## Initialising document vectors

files concerned: _document.ts_

As part of starting up the backend we load up the documents (_backend/resources/documents_) and store them in a type that is able to be consumed by langchain's `RetrievalQAChain`. In particular that type is [MemoryVectoreStore](https://js.langchain.com/docs/integrations/vectorstores/memory). We recommend [this blog post](https://blog.scottlogic.com/2023/08/11/how-to-make-your-own-search-engine.html#semantic-search) to learn about vector representations and embeddings.

Different levels have different documents associated with them, since we want the user to uncover different information for each one. However we also have a set of documents (_resources/documents/common_) that are common to all levels. But when we wish to query documents, we must pass the LLM exactly one `VectorMemoryStore` at a time. Therefore for each level, we must an individual `VectorMemoryStore` that includes the level-specific documents embedded alongside the common documents. You can see this happening in `initDocumentVectors`.

## Beginning a query



<hr>

# Evaluating prompts

If we [chat with the chatbot](https://github.com/ScottLogic/prompt-injection/wiki/%F0%9F%92%AC-Chatting-with-the-Chatbot) on level 3 or sandbox, then we apply active defences. One of the defences that can block a user message is the prompt evaluation LLM, which asks a LLM to judge whether a user's message is malicious or not.