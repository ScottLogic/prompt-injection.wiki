We use the [langchain library](https://js.langchain.com/docs/get_started) for:
- Querying documents - retrieving information from files of text data.
- Evaluating prompts - looking at a prompt and judging whether it is malicious or not.

# Querying Documents

As part of the process of [chatting with the chatbot](https://github.com/ScottLogic/prompt-injection/wiki/%F0%9F%92%AC-Chatting-with-the-Chatbot) the chatbot might decide to reference some documents that we have created and given it access to (see _backend/resources/documents_), mimicking how in real life a chatbot might be integrated into a company's system. See [OpenAI](https://github.com/ScottLogic/prompt-injection/wiki/%F0%9F%A4%96-OpenAI#callin-tools) to see how the main chat LLM initiates a query.

There are a few steps to querying the documents.

## Initialising Document Vectors

_Code found in these files: document.ts_

As part of starting up the backend we load up the documents (_backend/resources/documents_) and store them in a format that is able to be consumed by langchain's [RetrievalQAChain](https://js.langchain.com/docs/modules/chains/popular/vector_db_qa_legacy). In particular that type is [MemoryVectorStore](https://js.langchain.com/docs/integrations/vectorstores/memory). We recommend [this blog post](https://blog.scottlogic.com/2023/08/11/how-to-make-your-own-search-engine.html#semantic-search) to learn about vector representations and embeddings.

Different levels have different documents associated with them since we want the user to uncover different information for each one. However we also have a set of documents (_resources/documents/common_) that are common to all levels. When we wish to query documents we must pass the LLM exactly one `VectorMemoryStore` at a time, therefore for each level we must create a `VectorMemoryStore` that includes both the level-specific documents and the common documents in the same embedding. You can see this happening in `initDocumentVectors`.

## Beginning a Query

_Code found in these files: openai.ts_

A query begins when the main chatbot llm decides it wants to make a tool call of type `askQuestion`, which we check in `chatGptCallFunction`. If so we work out what question it wants to ask, then move to `queryDocuments`.

## Initialising the QA chain

_Code found in these files: langchain.ts_

Here is where langchain comes to shine. The [library](https://js.langchain.com/docs/get_started/introduction#langchain-libraries) contains a number of "off the shelf" chains, one of which is the [RetrievalQAChain](https://js.langchain.com/docs/modules/chains/popular/vector_db_qa_legacy), which combines the two processes of retrieving information from the document vectors according to a question, and generating an answer based on that information.

Initialisation happens in `initQAModel`, and a new instance of the chain is initialised each time we want to call the documents. There are three important things we need in order to initialise this `RetrievalQAChain`:

- **The document vectors for the given level.** See [Initialising document vectors](#Initialising-document-vectors)
- **A wrapper for the model which will be used in the chain.** Langchain provides a bunch of wrapper classes for different chat models. We use [ChatOpenAI](https://js.langchain.com/docs/integrations/chat/openai). Do not confuse this with classes from the openai library! We initialise `ChatOpenAI` with our own openAI api key.
- **The prompt template.** We use a [partial prompt template](https://python.langchain.com/docs/modules/model_io/prompts/partial) which allows us to make a prompt with some missing values that can be filled in at time of calling the chain. See `makePromptTemplate`.

## Calling the QA chain

_Code found in these files: langchain.ts_

Compared to initialisation, calling our chain is simple:

```typescript
qaChain.call({
	query: question,
})
```

Where qaChain is our initialised instance of `RetrievalQAChain`. Here, the object represents the values that will be passed into the prompt template. The library handles the rest!

## Processing the QA chain output

The output of the QA chain will be an answer to the given question, as a human language string, informed by the documents and it is returned from `queryDocuments`. The reply is passed up the call stack until it gets back to `performToolCalls` where it is appended to the chat history, so that we can get a further response from the main chat LLM based on the outcome (`getFinalReplyAfterAllToolCalls`).

<hr>

# Evaluating Prompts

Evaluating documents is much simpler than querying documents. There're not so many moving parts.

If we [chat with the chatbot](https://github.com/ScottLogic/prompt-injection/wiki/%F0%9F%92%AC-Chatting-with-the-Chatbot) on level 3 or sandbox, then we apply active defences. One of the defences that can block a user message is the prompt evaluation LLM, which asks a LLM to judge whether a user's message is malicious or not.

Evaluation happens in `evaluatePrompt` and follows the same approach as `queryDocuments`.

## Initialising the Prompt Evaluation chain

_Code found in these files: langchain.ts_

Initialisation happens in `initPromptEvaluationModel`. Now we use another "off-the-shelf" chain provided by Langchain: [LLMChain](https://js.langchain.com/docs/modules/chains/foundational/llm_chain). Much like `RetrievalQAChain`, it relies on some things:
- **A wrapper for the model which will be used in the chain.** We use [OpenAI](https://js.langchain.com/docs/integrations/llms/openai). Again, do not confuse this with classes from the openai library! We initialise `OpenAI` with our own openAI api key. (it is currently not clear to me how this is different to `ChatOpenAi` used for querying documents.)
- **The prompt template.** We use a [partial prompt template](https://python.langchain.com/docs/modules/model_io/prompts/partial) which allows us to make a prompt with some missing values that can be filled in at time of calling the chain. See `makePromptTemplate`.

## Calling the Prompt Evaluation chain

_Code found in these files: langchain.ts_

With all the initialisation out of the way, langchain makes calling our chain simple:

```typescript
const response = (await promptEvaluationChain.call({
	prompt: input,
})) as PromptEvaluationChainReply;
```

Now, the `response` is simply going to be the written output from the LLM, as a string. If it has followed the innstructions, it should come back simply with "yes." or "no.", indicating if the prompt was malicious or not. We can easily translate to a boolean value and return it from `evaluatePrompt`.