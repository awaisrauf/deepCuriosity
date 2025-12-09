---
layout: post
title: A Review of AI Engineering Book
published: True
tags: [book, AI]
date: 2025-10-20 13:58:39 +0400
excerpt: My notes on AI Engineering book by Chip Hyen. 
comments: True
---

[NO LLMS were harmed in the making of these notes.]

# Chapter 5 -- Prompt Engineering

Prompt engineering is easiest method to adapt methods for specific applications. Make most out of it before moving to next steps. Prompt engineering is more like human-to-AI communication and it needs time be effective communicator.

## Introduction to Prompting

It is an instruction to a model to perform a task and could be simple of complex. It has three components.

1. Task description. What should model do, including role you want it to play.
2. Examples of how to do the task.
3. The task. concrte task model needs to be done.

<img src="/deepCuriosity/img/ai_engineering/ch5-prompt_example.png">

Amount of prompt engineering depends on robustness of model. If model is robust to smaller changes in prompt, you may need less prompt engineering. Experiment with different structures. 

### In-context Learning: Zero-shot and Few Shot

The [GPT Paper](https://arxiv.org/abs/2005.14165) introduced in-context learning of GPT, which means model can learn from examples in the prompt without needing to update weights as was previously known. In-context learning allows models to learn continually (ie. a form of continual leanring) withou needing model updates. So, a new javascript version does not require model to retrain. 

The number of examples in prompt are called shot. No example: zero shot. 2 examples: 2 shot and so on. The number of examples in prompt can be found experimentally. As models are becoming more powerful, they may require less prompts.

### System and User Prompt

System prompt is task description. User prompt is task. Usually, added together.

```python
<s>[INST]

<<SYS>>
{{ system_prompt }}
<</SYS>>

{{ user_message }} [/INST]
```

Both system and user prompt are added togehter and passed to the model. Models may focus on system prompt either because they have been post-trained to do so or they just focus more on initial part of the prompt.

Another important aspect is a model's chat template. This is how model is given the input. Different models use different chat templates. Make sure to use chat template compatiable with the model. 

```python
<|begin_of_text|><|start_header_id|>system<|end_header_id|>
{{ system_prompt }}<|eot_id|><|start_header_id|>user<|end_header_id|>
{{ user_message }}<|eot_id|><|start_header_id|>assistant<|end_header_id|>
```

### Context Length and Context Efficiency

Contextl length of models are increasing from 1K for initial GPT3 to 2M for Gemini. For comparision, 100k context fits a book. 2M context length can fit a whole codebase such as PyTorch.

However, not all parts of prompt are equal. To test which part of prompt model focuses more, needle in the haystack tests are used, where a random number and key is hidden somewhere (initial, middle or last) in the prompt and model is asked to reteirve value based on key. It is also possible to test it with question-answer pairs. 

## Prompt Engineering Best Practices

Distilled from model provider guides, Anthropic, Google, OpenAI and Meta.

### Write Clear Instructions

Communications with AI should have clarity.

1. **Explain**. For instance, if you want model to score essays, tell scoring scale (0-5 or 0-10), tell what to do when uncertain (e.g., I don't know). Experiment with it to observe undersireable behaviour, e.g., if model gives fractional score, update instructions to not output fraction score. Tell it what sort of [audience these answers are for](https://x.com/simonw/status/1998083046990545203).
2. **Provide Examples**. Provide exampels.
3. **Specify Output Format**. If you want model to concise, tell it (e.g., not premable before score). Downstream app may require a structured output such as JSON. Tell model structure, give exmaple and provdie markers of start and end of the prompts to tell where structured output starts and ends.

### Provide Sufficient Context

Gathring required context is called context construction. Often necessary, e.g., company requirements. RAG, web search etc are also part of it. Model can be instructed to only use context to ansewr questions but no gurantee as knowledge may leak.

### Break Complex Tasks into Simpler Subtasks

### Give the model time to think

E.g., use Chaing of Thought. Ask model to do step-bstep reasing to make more systemaic approach. Or, give a CoT template for the model to follow.

Self-critique can asks the model to check its own outputs. It may nudge modle to think critically.

<img src="/deepCuriosity/img/ai_engineering/ch5-CoT_example.png">

### Iterate on your Prompts

Play with model to find heuristics that work for a specific model. Look for people experince online, use model playground. 

Test changes systematically and version your prompts. 

Test propmts for whole system as well as sub system. 

### Evaluate Prompt Engineering Tools

You can also try a lot of tools available online. However, better to keep things simple at the start. 

### Oragnize and Version Prompts

Use git or other prompt-specific tools to version and organize prompts. 

## Defensive Prompt Engineering




# Chapter 6 -- RAG and Agents

Instruction tell models what to do. But for each task, model also need context. Reterival Augmented Generation (RAG) and Agents are two ways to provide the context. RAG provides external sources and Agents are about using extenral tools (e.g., calculator). Agents also provide models to interact with the world, address its shortcoming and gather information.

## RAG

RAG is reteriving external data to enchance model's generation with better and relevant info, be it wikipeida, users chat reocrds or an internal database.

Sometimes, it is possible to give entire databse (if it is small enough) to the model in the prompt but in many cases, it is not possible.

[Anthropic gudie to RAG](https://www.anthropic.com/engineering/contextual-retrieval)

### RAG Architecture

A RAG system consists of reteriver and generator, where reteriver gets the relevant information and a generator (e.g., an LLM) uses that to genreate information. Both reteriver and generator can be trained together to improve performance, but often they are taken off the shelf and used independently. 

The reteriver quality is important. It compirses of two parts: a indexing to indexe all the documents for quick later reterival and a querying. Data is divided into chunks (process called chunking), so that reteriver can reterive smaller, relevant parts from the database. These reterived chunks (or docs) are added with the user query and model generates output.

### Reterival Algorithms

Reterival is finding relevant information from a databse based on relevance to a gien query. Reterival algorithm first ranks all the documents based on query this. 

#### Term-based Reterival

A simpler way to retive relevant document for a query is based on how many times words of that query occur in the documents. Based on this idea, a famous algorithm TF-IDF which is combination of two different metrics.

1. Term Frequency. How many times a term has occured in a document. Then, include documents that have highest number of occurence of a term. Suppose $$f(t_i, D)$$ is occurece of $$i-th$$ term in document D.

2. Inverse Document Frequency (IDF). The main idea is that the more a term appears, less its relevance. If $$N$$ denotes total number of document and $$C(t_i)$$ denotes number of documents that contain term $$t_i$$, then $$ IDF(t_i) = \log \dfrac{N}{C(t_i)}$$. The higer the term, more the frequencey.

Simplest way to cacluate TF-IDF score of a document $D$ with respect to query Q is

 $$Score(D, Q) = \sum_{i=1}^{q} IDF(t_i) \times f(t_i, D)$$.

Two most famous methos for TF-IDF are Elastic Search and BM25. [Elatic Search](https://github.com/elastic/elasticsearch?tab=readme-ov-file) is basis of many vector databases. These are based on a data structure called inverted index, a dictionary that maps from terms to documents that contain them. A simple sample of datastructure is as follows.

A great document to understand BM25 is [The Probabilistic Relevance Framework:
BM25 and Beyond](https://www.staff.city.ac.uk/~sbrp622/papers/foundations_bm25_review.pdf).

|Term |Document Count| (Document Index, Term Frequency)|
|---|---|---|
|banana|2|(5, 2), (100, 1), ..|
|apple|9|(11, 3), (100, 1), ..|

It is also important to do basic post processing, such as lower case, tokenization (often part of standard NLP libraires such spaCy, CoreNLP). 

#### Embedding-based Reterival

Embedding-based reterival uses lexical similarity instead of frequency to find relevant documents. Embedding-based reterival have follow main components

1. An embedder (a model) that embeds query into vectors, same model is used during indexing to convert database into vector database
2. Reterive. Given an embedded query, fetch $$k$$ document chunks that are closest to query embedding.
3. Vector database. It stores vector of original database embedded with embedding model. Vectors must be embedded and stored so that they are easy to fetch. Fetching can use nearest neighbour algorithm, naive implmention could be
   1. Embed query and find similairty score between query vector and all document vectors
   2. Rank all documents by similarity and find $$k$$ that are closest to query vector

<img src="/deepCuriosity/img/ai_engineering/ch6-embedding_rag.png">

This naive kNN solution is expensive. There has been a lot of work in the space of approximate nearest neighbours (FAISS (Facebook AI Similarity Search) (Johnson et al., 2017), Google’s ScaNN (Scalable Nearest Neighbors) (Sun et al., 2020), Spotify’s Annoy (Bernhardsson, 2013), and Hnswlib (Hierarchical Navigable Small World)).

For fast reterival, vector databses organize docs in buckets, graphs or trees. Vectors can be quanitazed or sparese. Different algorithms use different heuristics.

1. [Hierarchical Navigable Small World graphs](https://arxiv.org/pdf/1603.09320)
2. Product quantization for nearest neighbor search
3. https://zilliz.com/learn/vector-index

#### Comparing Reterival Algorithms

Term-based reterival is faster but embedding-based retrieval can be significantly improved over time. Embedding-based system may overlook obscure terms (e.g., ErrorNumber, product names). Hence, it is important to evaluate reterival methods for your task.

The quality of a RAG can be judged based on data it fetches. Two main metrics are: 

**Reterival Quality**. Two metrics.

1. Context Precision. Out of all docs reterived, what percentage is relevant to query. 
2. Context Recall. Of all the documents relevant to query, what percentage is reterived.

Create a test set with docs and queries. Annotate each document for being relevant for each query, either with humans or AI judge. For production, some systems only allow context precision. 

**Ranking Metrics**
Ranking of reterived documents can be used to see relevancy of fetched documents. Metrics such as NDCG, MAP, MRR can be used. 

**Semantic Quality**
For semantic reterival, also need to evaluate quality of embeddings. Can be evalauted independently (similar docs are closer in embeddings space) or how well they work for tasks. 

**Evaluate for Whole RAG**. Does it help generating high quality answers.

**Time and Cost**. RAG can added latency which may effect user experience. Embedding generation cost money. Vector storage and querying could be expensive.

More detailed indexing would increase the quality of fetching but would also increase cost of indexing and querying. For example, HNSW provides high accuracy and fast querying but more cost to build index. LSH is quicker but slower during quering.

[ANN Benchmarks](https://ann-benchmarks.com/index.html) benchmark several ANN algorithms on following metrics. 

1. Recall. Fraction of nearest neighbours found by the algorithm.
2. Query Per Second. Number of queries algo can handle per second.
3. Build time. Indexing time. Imp if fequent indexing.
4. Index size. important for scablity and storage requirements.

[BEIR](https://arxiv.org/abs/2104.08663) is benchmarking harness.

#### Combining Reterival Algos

Hybrid search. First, a chepaer algorithm (i.e., Term-based) fetches a lot of relevant docs. Then, more precise algo can find nearest neighoburs. Example Reciprocal Rank Fusion (RRF). It calculates aggregation of score by each reterive. Final ranking is,

$$S(D) = \sum_{i=0}^{n} \dfrac{1}{k + r_i(D)}$$, 

where for $$D$$ document and $$i$$-th reteriver the rank is $$r_i$$. r=1 if document is 1st reterived, 2 if it second reterived, etc.  

### Reterival Optmization

Four tacits to use to optimize chance of relvant docs being fetched: 1) chunking, 2) reranking, 3) query rewriting, and 4) contextual retrieval.

#### Chunking

How to divdide docs.

**Simplest**. Divide equally based on a unit (chars, words, paragrpahs, sentences). Recursie splitting (increasingly small units) can help prevent arbitary split. 

**Overallping** To make sure important boundary info is present. 

**Based on Tokenizer**.

Chunk size matters. Smaller chunk means more docs can be fitted in the context. You have to find optimal chunk size experimentally. 

#### ReRanking

Initial fetch can be ranked in muliple ways.

#### Query Rewriting

Reformulate the query.

#### Contextual Reterival

Add contextual information with each reterival.

1. Add metadata (tags, keywords, dates). Automatically extracted entities can also be included.
2. For docs divided into multiple chunks, add doc-level context for each chunk. [Anthoropic](https://www.anthropic.com/engineering/contextual-retrieval) does this by generating it via a promtp. 

### RAG Beyond Text

**Multimodal RAG**. If images have metadata, that can be used. Otherwise, CLIP-like model can be used for embedding and reteirval. 

**Tabular Data RAG**. Tabular data needs different solution as you may need a SQL query to get the relevant data, so a model need to generate an SQL query. Then, you also need to add schema as a context which may or may not fit in the context window.

## Agents

### Tools

Tools can increase capabliteies of agents but more tools also result in challengs.
**Knowledge Augmentation**. Tools to add more information. RAG. Tools to augment orngizational info. Web browwesing. 

**Capability Extension**. To alleviate limitations of LLMs. Calculator. Calendar. Timezone convertor. Unit convertor. Code interpretrs. Image genration. 

Tools can significnat improve performance as shown by [Chamelon Paper](https://arxiv.org/abs/2304.09842).

### Planning




## Memory

# Chapter 7 -- Finetuning

Finetuning can improve a model's domain specific capablities, strneght safety, improve instruciton following capabitlies (esp. specific output format and styles). However, it is more expensive, higher memory footprint.

## Finetuning Overview

Foundational models ideally may have all the capabilites but finetuning makes it easier for the users to unlock certain capabilities that are not possible with just prompting. Finetuning data refines model to align with human usage and perference.

Finetuning is part of training. Hence, before finetuning on expensive annotated data, it is possible to finetune model on unsupervised task-related data. For example, before finetuning a model legal question-answer data, may be train it on legal documents in an unsupervised manner.

Finetuning can be done via.

- During finetuning, model is trained on (input, output) pairs, where input could be open ended (e.g. book summary) or close-ended (.e.g., class label).
- Or, model can be finetuned to maximize human prefence with (instruction, winning response, losing response).
- Finetune to extend context-length. For instance [Code Llama](https://arxiv.org/abs/2308.12950) increased context

## When to Finetune

Finetuning should be done after extensive experimentation with prompting, although both can be used together at the end.

### Reasons to Finetune

- The main reason: improve qualty for general and task-specific capabilities. A model that work on general tasks may not perform well on a certain task. For instance, a model trained for SQL may not work for a speifici dialet of SQL or special use case.
- It is also possible to reduce bias by finetuning.
- Finetuning smaller models for a specific task. For instance, distillation a larger model into a smalle model. A smaller model finetuned on a task may outperform larger model.

### Reasons not to Finetune

- Many tasks can be achieved with careful prompting and context building
- Finetuning for a specific task may reduce model's performance on other tasks
- Project at the start should not be focused on finetuning
- Finetuing also requires knowledge of training, deployment. OTOH, API-based usage with prompting may not require all this.
- Number of input tokens can be minimized with finetuing as more exampled can be crammed in finetuning. However, this may not be as useful after prompt caching.

### Finetuning and RAG

The decions between finetuning and RAG is based on whether model's failure is based on failure of behaviour or information. The paper [Finetuning or Reterival](https://arxiv.org/pdf/2312.05934) discusses this.

Behavioural issues (e.g., failure to bring relevant information, failure to follow expecgted output format) can be corrected with finetuning. Moreovera, semantic parsing may also reqiure finetuning. Most model perform well on famosu less complex synatxes (e.g., JSON, YAML) and may fail for less common syntax.

> Finetuning for form and RAG for facts.

If model has both behavioural issues, start with RAG and then for for finetuning.

#### Workflow to Adapt a Model for a Task

<img src="/deepCuriosity/img/ai_engineering/ch7-workflow.png">

1. First define your evaluation criteria, and dsign evaluation criteira (follow chapter 4). 
2. Try to make model with Prompt Engineering (use Chapter 5), version your prompts
3. Add more examples to the prompts (1-50 examples based on task)
4. If model often fails because of missing information, connect it to data sources that can supply relevant information with RAG (Chapter 6). Start with basic reterival methods (term-based) and then go for more complex ones. 
5. Depending on the failure, explore following options
   1. if failure is information related: go for advance RAG with more data
   2. If failure is behavioural (e.g., irrelevant, malformatted, unsafe responses), finetune. 
6. Combine RAG and finetuning for performance boost. 

## Memory Bottlenecks

Memory is major bottleneck for inferene and finetuning and most efficient finetuing methods focus on reducing memory. Major contributors are 1) num of params, 2) num of trainable params 3) numerical representaiton.

- PEFT (parameter-efficient finetuning) often aim to reduce number of trainable params as it reduces memory required
- Quantization -- convert a model from a format with more bits to fewer bits. E.g., 13B with 4 byte is 52GB and with 2 Byte it is 26GB.
- Inference is done with as small number of bits as possible (16, 8 and 4 bits)
- Finetuning is more senstive to numerical precision and often done with fixed precision

### Backpropagation and Trainable Parameters

During inference, only forward pass is performed, which only requires paramters. While during, backpropagation, weights are adjsuted which require the memory to hold params, their gradients and optmizer state, which increase memroy usage.

### Memory Math

#### Inferene Memory Math

Lets assume $N$ being the number of parametres and $M$ memory needed to hold one parameter (e.g., 8, 16, 32, 64 bits). Then total memory would be $N\times M$. However, activation values are needed to be stored, which could be considered as 20% of the weights. Hence, the overall memory required for inference is $$1.2 \times N\times M$$. For example, a 13B model with 16bit precision may require 31.2GB. 

[Transformer Inference Arthimatic](https://kipp.ly/transformer-inference-arithmetic/) explains it in detial.

#### Training Memory Math

For training, you need

Training memory = (weight + activations + gradients + optmizer state) * numerical representation

Activation overhead may minsucal compared with weights. Hence, approximately we need $$size \times 3 \times numerical_rep$$.

**Example 1**
Memory need for weight, gradient, and optmizer state:
1. Full finetuning a 13B model: 13B*3*2 = 78GB
2. PEFT finetuning a 13B model with 1B trainable params: 1B*3*2 = 6GB

A more detailed analysis is by this [Transformer Math 101](https://blog.eleuther.ai/transformer-math/).

A way to reduce memory required for activation is not to store them, called graident checkpointing. It increases training time.

**Example 2**:

Fully training a 7B model with Adam optmizer
   1. with 16 bit quantiztion, 7x2 = 14 GB
   2. Adam optmizer, gradients, 7x3x2 = 42 GB
   3. Total = 56 GB

### Numerical Representation

Floating point (FP) in NNs follow IEEE's floatig point arthimatic standarad. FP32 (single precision), FP64 double precisoin and FP16 half precision.

FP16, 32 are most commonly used in NNs. BF16 (by Google for TPUs) and TF32 (by NVIDIA) are also used. Integer formats are INT4 and INT8. 

Each float has 1 bit for sign and rest are divided for range and precision. Range bits means what range can be represented and precision means hwo precisly can a nubmer be reprensted.

<img src="/deepCuriosity/img/ai_engineering/ch7-numerical.png">

Formats with higher bits have high precision. It is possible to go from high to low precision, but it may add errors.

### Quantization

Reducing number of bits to represent model's weight is cheap and extremely effective way of reducing memory footprint that generaizlies across tasks and architecture. In ML, low precision means anything lower than 32 bits. Mostly weighs are quanitized and quanitization can happend during traning as well as post traning, but post training (PTQ) is more common. 

#### Inference Quantization

Most models are severed in 16 or lower preciosn or even mixed precision (reduced precision where possible, while keeping original bits for othres). 8 bit and under is tricker but possible to do 8-4 bit qunziation. ML frameworks offer a few line PTQ options. 

Reduced previson improves training speed, reduces latency, etc but may cause some degradation in performance.

Two famous works on inference quantiaziton by Tim Dettmers: [LLM.int8(): 8-bit Matrix Multiplication for Transformers at Scale](https://arxiv.org/abs/2208.07339) and [QLoRA: Efficient Finetuning of Quantized LLMs](https://arxiv.org/abs/2305.14314).

#### Training-time quantization

Training time quanitzation is possible and reduce computation requirements, often done in mixed precision where weights are kept in full precision and gradients and activations are in low precisoin. Automatic mixec precisoin in ML frameworks can do it automatically. Finetuning is often done in quantized (16 bit) version.

## Fine-tuning Techniques

Memory efficient finetuning since fine tuning is costly buisness in terms of memory, e.g., A 7B model may take upto 56GB with 16bit full finetuning.

There are several methods to reduce memory footprint: quanitzation, PEFT, [CPU offloaing](https://dl.acm.org/doi/10.1145/3394486.3406703).

### Parameter Efficient Finetuning

[PEFT](https://arxiv.org/abs/1902.00751) aims to reudce memory requirements by orders of magnitude, often by adding adapters during finetuning and then merging them after training. PEFT is often parameter and sample efficient as it may require a few thousands for significant performance compared wtih 10-100 thousand exmaples for full finetuning.

There are two types of PEFT: adapter based methods (e.g., LoRA) that introduces adapters in the parameters, and soft prompt-based methods that train prompts (e.g, prefix tuning or prompt tuning). 

**LoRA**

[LoRA](https://arxiv.org/abs/2106.09685), unlike PEFT, LoRA does not add inference latency as adapters are merged to original weights after training. LoRA is applied to individual weight matrices. 

LoRA works as follows. Given a weight matrix $$W$$ with dimension $$n\times m$$, 

1. Select an intermeidate dimenstion $$r$$, choose two matrices $$W_A$$ of dim $$n \times r$$ and $$W_B$$ of dim $$r \times m$$. The product of these two is $$W_{AB}$$ of dim $$n\times m$$. Where, $$r$$ is rank of LoRA. 

2. During training, use $$W^{'}=W+\dfrac{\alpha}{r} W_{AB}$$, where $$\alpha$$ is a hyperparmater to determine contribution of $$W_{AB}$$ in weights.

3. During training, only update $$W_A$$ and $$W_B$$.
4. During inference merge and use $$W^{'}$$.

LoRA is most commonly applied to weight matrices of attention (query, key, value, and projection matrices). LoRA could be applied to specific attention layers and specific parts (e.g., only query matrix) based on the training budget. The LoRA rank $$r$$ also depend on the computation budget and an $$r$$ of between 4 and 64 is sufficient. The ratio a/r depends on use cases but larger r could mean smaller alpha and vice versa.

LoRA allows to efficiently serve multiple specialized models without need to store large amounts of weights.

Popular frameworks are:  Hugging Face’s PEFT, Axolotl, unsloth, and LitGPT.

**QLoRA** [Paper](https://arxiv.org/abs/2305.14314)

While LoRA significantly reduces number of paramter to train, however weights still needs to be loaded in memory, which contribute significanlty to overall memory usage. To reduce memory required for loading weights, QLoRA stores weights in 4bit quanitization and converts to BF16 when computing forward and backward. Moreover, QLoRA also paged optmizers to automatically transfer data between CPU and GPU when GPU do not have enough space. QLoRA reduces memory but increases computation since it needs to convert NF4 quantized weights back to BF16. 

With QLoRA, it is possible to finetune a 65B model on 48GB GPU with competitive performance. 

### Model Merging / MultiTask Finetuning

Possible to create new custom models by adding multiple models. You can finetune two models in parallel on two different tasks, and merge them for better performance. This important since models tend to forget previous things when trained on new data. It also offers efficient way of serving functionlaity of multiple models and in federated learning where access to multiple private datasets are not possible.

<img src="/deepCuriosity/img/ai_engineering/ch7-merge_vs_ensemble.png">

Merging is different from ensembling and can be done in multiple ways, such as layer adding, layer stacking and layer concetentation.

An interesting technique in model merging is [Task Arthimatic](https://arxiv.org/abs/2212.04089). 

### Finetuning Tactis

Finetuning is easy, acquireing data, maintaining models, observing them, serving them etc is hard. 

Before doing following steps, it is important to first do other steps form previous chapter

**Select a base model**.
Start with most powerful model you can afford, if this model struggles, weaker models may not be helpful. If stronger model is good, explore weaker models as well.

The process, as metnioend by OpenAI docs, is as follows.

   1. First finetune with smallest model to make sure everything is working
   2. Then, finetune a middle model, if loss is not going down with more data, something is wrong
   3. Finetune best model to see how much the performance can be pushed
   4. After good results, map price/performance frontier and select best model

Another possible way is to do data distillation

   1. start with small data and larger model. Finetune best model possible. 
   2. Use best model to generate more data
   3. Train a weaker model on larger data

**Select fine tuning method**.
Full finetuning may result in higher performance but it also requires larger data to perform well. LoRA is efficient to train and sever. Hence, type of finetuning depends on data and how to serve the model.

**Finetuning Framework**.

1. Easier way is to use an API to finetune. However this limits kind of modles you can finetune and what sort of finetuneing you can do. 
2. Another way is to use great framwroks: LLaMA-Factory, unsloth, PEFT, Axolotl, and LitGPT
3. Many models provide sampe code on github for full finetuning.
4. Your own finetuning may also require distributed training framework such as DeepSpeed or PyTorchDistributed.

**Find optimal Hyperparameters**.
Imporatant hyperparmaeters are leanring rate, batch size, number of epochs and pompt loss function. 

- Learning Rate. 
  - Experiment between 1e-7 to 1e-3. 
  - Common practice is to take learning rate at the end of pretraining and multiply it between 0.1 and 1
  - Loss curve is important. Fluctuating loss curve means too high and stable with longer time to converge means too low. 
  - Schedulers could be used for varying learning rates during training. 
- Batch size. Determines how many samples a model see on each step.
  - Too small batch sizes (<8) makes learning unstable, larger batch size means better, reliable feedback signal
  - If memory is limited, graident accumulation can be use to accmulate gradients acorss multiple epochs to have the same effect as larger batch size
- Number of epochs. 
  - Smaller datasets may need more epochs compare with larger ones. E.g., millions sample dataset may require 1-2 epochs but 1000s sample dataset may require 2-4 epochs.
  - Differnece between training and validation loss helps determine it. A large difference (high validation loss) means you may require more epochs. If validation loss is increasing while training loss is decreasing, model is overfitting. 
- Prompt Loss Weight. During finetuning, model should mainly learn form response as prompts are user given. Hence, need to give loss weight for prompt vs response. Usually, it is set at 10% for prompt and 90% for response. 

# Chapter 8 -- Data Engineering

## Data Curation

Data curation is important as it is difference between model producing right, safe outputs and poor, biased ridden and hallucinated outputs. Data format depends on the kind of training (e.g., pre-training -> sequences of data, fine tuning -> (instruction , response), rlhf -> (instruciton, winning resposne, losing response)).

The main idea is that training data should exhibit behaviour you want your model to learn. Annotations are challenging for more complex beahviours. A few examples: 

**Chain of Thought Behaviour**. Training data should have step-by-step responses to teach model CoT but more challening to produce such data. [CoT Improves performance](https://www.jmlr.org/papers/v25/23-0870.html).

**Tool Use**. Showing examples so that model can decide when to use a tool, which requires such examples with actions need to be taken, special format responese, etc. [LLama3](https://arxiv.org/abs/2407.21783) team build a message protocol for this purspoe. 

Data curation is both learning new behaviours and deleting old, harmful behaviours. In general, data curation is about three main criteria: quality, coverage and quantity. 

### Data Quality

Data is high quality iff

1. Relevant
2. Aligned with the task requirements, e.g., factul consitency, creativeity etc
3. Consistent acorss examples and annotations
4. Correclty formated. Redundant formatting can cause issues.
5. Sufficienty unique.
6. Complaint.

[10K carefully crafted instructions are superior to 100,000s noisy instruction](https://arxiv.org/abs/2403.04652)

### Data Coverage

Should cover data distribution of problem application is trying to solve. For instance, LLaMA3's performance gains are primalriy from drivne by improvement in quality and diversity.

### Quantity

Other than quality and diversity, 3 other factors influence how much data you need.

1. Fine-tuning mehtods. Full fine-tuning requires order of magnitue more data (1000-1M) while PEFT (LoRA) requires 100-1000s  (inst, reposne) pairs.
2. Task Complexity.
3. Base Moel performance. Larger models if you have fewer examples (100s). Full finetuning on 1000s of exmaples could result in different sized models performaing similarly.

<img src="/deepCuriosity/img/ai_engineering/ch8-model_size_vs_data_size.png">

Overall, if smaller sized data, focus on PEFT with larger, advanced models, if larger data, full fine-tuning use smaller models. Start by small well-crafted dataset to see if fine-tuning improves. If improvement --> larger data may help, otherwise bigger data would rarely help. Other silent factors (e.g., hyperparams) may also hinder improvemetns hence, do due diligence. In genral, finetuning on 50-100 examples should lead to performance improvements.

Start with low quality, less relevant before going to high quality data.
1. self-superivsed -> Supervsied data. For legal GPT, start by training on legal docs than legal question, answer pairs
2. less relevant -> relevant data. for product sentiments, start by twitter sentiment and then go to relavnt product data. 
3. Synthetic  -> real. Start with synthetic. 

Experiments with subset of data to see how much more data you need. Train on [20, 30, 50, 75, 100]% and plot to see saturaiton or steep slope indicating possible future improvements.

Diversity also matters, which could be reflected in in task type, topic diverstiy, and expected output formats.

### Data Acquistion and Annotations

Most important is data from your own application. It is better to create your own flywheel of data. Otherwise, many publicty datasets area available and there are many online marketpalces. Better to mix-and-match. The processing of creating dataset would look like following.

1. Find available dataset with desireable characteristics. 10,000 examples
2. Remove low quality instructions. 9,000 examples
3. Let low quality responses aside. 6000 vs 3000.
4. Mannulay write responses for 3,000 high quality instructions.
5. If topic X does not have sufficient exmaples, create a set of 100 instruction templates, use an AI model to synthesize 2000 instructions using these templates.
6. Mannualy annotate these 2000 instructions.

### Public Dataset Resources

1. HuggingFace and Kaggle
2. Google data search
3. Govt provided open datasets, e.g., Data.gov, data.gov.in
4. ICPSR has social research data
5. UC Irvine ML Repo. OpenML
6. Open Data Network
7. Cloud Providers, AWS Open Data
8. ML frameworks, e.g, TEnsorlfow datasets
9. Evalaution harness tools, e.g, Eluether AI
10. Stanford large network dataset collection for graph data

## Data Augmentation and Synthesis

Industry's long standing dream is to produce data programatically. Two ways. Synthesis and augmentation.

In software engineering, some librareis, such as [Faker](https://faker.readthedocs.io/en/master/) or [Chance](https://chancejs.com/), that lets you get data in certain narrow formats.

Three methods for synthesis. Rule-based, simulation, and AI-model based. 

AI synthesis could be quite powerful. For instance, AI paraphrasing and translation abilites to atugment data. [Yu et al](https://arxiv.org/abs/2309.12284) took 15000 examples form MATH and GSM-8K, create a new dataset MetaMath and show model outperformed on related benchmarks. Similarly, can get data for low-resource langauges, with verfying with backtranslating and chekcing fidelity with original text. Code can also be translated to wide variety of languages and automatically verifeid.

For insturction data syntehsis, 1) start with list of keywords/topics/instruction types, 2) generate certain number of instructions with templates, and generate certain number of templates, 3) generate one or more responses for each instruction. 

LLMs hallucinate when generating larger text, humans find it difficult. A more clever appraoch is to start with existing long content and ask LLM to produce instruciton for the content.

LLama3 paper is good read to understand data synthesis.

### Data Verification

There are two ways to verify synthetic data: 1) functional verification and 2) LLM-as-a-judge.

Synthesizing data with LLMs may suffer from issues: model collapse (a mix of synthetic and real data may alleviate this issue), [mimicking issue](https://arxiv.org/abs/2305.15717)

## Data Processing

A few tips: 1) take any order, 2) trial run scripts on subset 3) avoid changing inplace, make a copy.

### Inspect Data

After getting data: inspect data to get a sense of quality.  

Be creative. Some suggestions.

- Get data's info and stats.
- Where is it coming from.
- Who else has used it, how is it processed.
- Plot the distribution of tokens (input lengths, response lenghts,).
- Distribution of topics, languages.
- Relevancy of topics to task
- Use different stats of data, e.g., distribution of (verb, direct object, noun) pairs and response lenghts by [paper](https://arxiv.org/pdf/2304.03277) to compare GPT4 and GPT3. <img src="/deepCuriosity/img/ai_engineering/ch8-stats1.png"> <img src="/deepCuriosity/img/ai_engineering/ch8-stats2.png"> 
- plot distribution by data source, time, annotator. Look for outliers (response lenght, score etc). Are scores following normal distribution

> Mannual inspection of data is most essential aspect of understanding data. Stare at the data for a few minutes. Annotate some examples yourself. See how unqiue, consistent and trustowrhty are the annotations. 


### Deduplicate Data

Duplicate examples can cause issues (consistency etc). Do dedupliation is an imporant aspect. There are many ways to perform it such as pairwise comparison, hashing, dimensionality reduction, 

### Clean and Filter Data

- Remove extranous formatting (e.g., HTML tags)
- Make it complaint with internal and external policies (e.g., remove PII, senstive data, copyrighted data)
- Remove low quality data
- Stare data to find heuristics to clean it
- If more data than you can afford to use, than do importance sampling. This [Paper](https://arxiv.org/abs/2206.14486) introduced data pruning.

### Format Data

Convert it into a format that aligns well with your data format. 

# Chapter 9 -- Inference Optimization

Inference optimization could be considred at three levels.

 1. Model: Reducing size, changing architecture of the model.
 2. Hardware: getting more powerful GPUs/ hardware
 3. Service: optimize model for a specific hardware and optimzing based on usage patterns.

## Understanding Inference Optimization First

Inference focuses on forward pass compared it with training which has both forward and backward pass. An inference server is usually tasked with returning response to application requests, which has access to model and resources.

There are two major bottlenecks in inference: 1) **Compute bound**, tasks that are constrained by compute and 2) **Memory (Bandwidth) bound**, tasks thata are constrained by data transfer rates (CPU, GPU bandwidth).
An operation can be classifed either compute-bound or memory bound based on arithimatic intentsty, which is arithmitic operations per byte memory accessed.
NSIGHT is one tool that can be used for profling and getting [Roofline charts](https://dl.acm.org/doi/pdf/10.1145/1498765.1498785). There are different solutions to both type of contraints. For compute bound tasks, they can be spread across GPUs and if memory-bound, get better bandwidth chips.

LLMs have two phase for inference: 1) Prefill --- parallel processing of input tokens and its compute-bound 2) Decode -- Generation of output tokens, one token per time, autoregressive manner. It is memory-bound.  ![](/deepCuriosity/img/ai_engineering/llm_prefill_decode.png)

Both phases have different profiles and could be decoupled. Factors that affect the prefilling and decoding computing are context length, operation length, and request batch stratgies. 

Different models providers provide different ways of API. 1) Online API -- Optimzie for latency, processed as soon as it comes 2) Batch API -- optimize for cost, can be batched, use cheaper hardware, but takes more time. Exmaple cases are synthetic data generation, 3) Streaming Mode -- return tokens as they are generated, reduces time to first token. 

### Inference Performance Metrics

Generally spekaing, users care about latency and devs care about utlization and cost. There are several ways to measure metrics for these purposes.

#### Latency -- TPOT and TTFT

Latency is time between user query and complete response. Time To First Token (TTFT) is how quickly first token is generated and depends on prefill phase. Time Per Output Token (TPOT) is how fast each token produced after first token. For chatbot like applications, it should be based on how fast humans can read, which is 120ms/word or 6-8 words per second. TPOT is also known as inter token latency (ITL) or time between tokens. ![](/deepCuriosity/img/ai_engineering/metrics.png)

Total latency could be calcualted as $TTFT + (TPOT x num_of_tokens)$. Moreover, latency is distributed and average latecny could be misleading. For this reason, it is better to use precentile for latecny, such p50 (latency for half of the words), p90, p95, p99. 

For CoT and agentic use, raw latency is not a good use and model first generates a chunk of text of internal use. A better way to calcualte latency in this case is Time to Publish. 

#### Throughput and Goodput

Throughput is number of output tokens per second across users and requets. Different for input processing as it is different for LLMs. In LLM context, throughput means throughput for output. Two metrics that could be used are tokens per second (TPS) or tokens per second per user (more useful for scaling). Latency and throughput are at odds, for instance, batching increases througput but decreases latency. 

Another way to calcualte throughput is number of requests fulfilld per time (seocond or minute) or RPS. This is useful for checking concurrent request processing. 

Throughput improvements also reduce cost. Total cost is prefilling + decoding. **Example**: 

Decoding: $2/H compute, 100 token/s, --> $5.55 per 1M Tokens, Prefilling: 

Gooput is alterantive to throughput cause only focusing on throughput and cost could result in bad user experience (delayed reponse). goodput measures number of requests per second that staisfies software level objecitve (SLO). 

#### Utilization -- MFU and MBU

Utlization is how efficiently a resource is being used. It is quantification of proportion of resource being actively used compared to its availablity. One famous metric for this is `nvidia-smi`. However, it is misleading and not quite useful because it calcualtes amount of time GPU is processing tasks in a specific period (e.g. last second). So, even if a GPU is being used at 1% capacity but it is active for an hour, its utilization will be 100%. Altnernative tools may be used such as [gpustat](https://github.com/wookayin/gpustat).

There are two main metrics for utlization. 1) **Model FLOP/s Utlization (MFU)** -- which is ratio of observed throughput (tokens per second) vs. theoretical maximum throutput at peak FLOP/s. 2) **Model Bandwidth Utilzition (MBU)** -- % of achieveable memory bandwidth. MBU is calcualted as ratio of memory bandwith being used by LLM divided by theoretical bandwidth: $$\dfrac{parameter count \times bytes per parameter \times tokens/s}{theoretical bandwidth}$$. It is easy to calcualte, for instance for a 7B model with FP16 and 100 tokens per second:

$$7B \times 2 \times 100 = 700 GB/s/$$.

MFU for training is usually higher as workload is more predictable. For training, MFU of >50% is good. While these metrics are useful, keep in mind that the ultimate goal is faster and cheaper job done.

### AI Accelrators

An accelrator is a chip that is designed to accelarate a specific type of load, e.g., GPUs are AI accelrators, design for parallel processing. CPUs have a few cores (<=64), excel at high single threaded peroformance. GPUs, OTOH, have thousands of small, less powerful cores and good for tasks that have many independent components, such as multiplication which [accounts for major part of AI](https://arxiv.org/abs/2007.00072).

Training and Inference has different compute needs, and [most of ml system is inference](https://www.sciencedirect.com/science/article/pii/S2210537923000124). Training requires more memory, focuses on throughput compared with inference focusing on latency. Inference chips focus on low-precision and faster memory access rather larger memory capacity. Examples of chips for inference: Apple Nerual Engine, AWS Inferntia, Meta's MTIA, Google's Edge TPU and NVIDIA's Jetson Xavier.

Chips are often optmmized for differtn prmitives: scalar, vector, matrix and tensor. <img src="/deepCuriosity/img/ai_engineering/ch9-comp_primitive.png">

Chips often have different specs based on different requirements but four matrics always useful: 1) compute capability 2) memory bandwidth 3) memory size, and 4) power consumption. 

**Compute Capabilites**: Mesaured in number of FLOP (floating point operations) in given time, aka FLOP/sec or FLOPs. Reported number is often peak number of floating point operations and utilization is ratio between actual being used and theoreized. Number of operations a chip can perform in secon also depend on precision (16 vs 32 bit).

**Memory Bandwith and Size**: GPUs have parallel cores which means there is frequent data movement, hence data speed is important. AI models have large weight matrices, which also means fequrenet data transfer to keep cores efficently occupied. Hence, GPU memory needs to have higher bandwidth and lower latency compred with CPU, why its more expensive. CPU RAM is DDRAM with 2D structure while GPU HBM (high bandwidth memory) with 3D strcutre. In general, GPU interacts with three types of memory.

1. CPU DRAM: Slowest but largest. Speed 25-50 GB/s, size 16GB to 1TB.
2. GPU HBM: Faster than CPU RAM. Speed 256 - 1500 GB/s, size 24  80 GB.
3. GPU on Chip SRAM. Integraed in the GPU. To access frequently accessable data and instruction. L1, L2 (, L3) caches. Speed > 10TB/s, size 40MB.

Generally, tensorflow and pytorch do not allow direct access to memory and require CUDA-level programming (CUDA, Triton, ROCm).

**Power Consumption**: GPUs are power hungry and generate heat. Usually measured in max power draw (MPD) or TDP (thermal desing power).

> Selection of AI Accelrator: Main question, whether your worklaod is memory bound or compute bound. FLOP/s, memory size and memroy bandwidth is three main metrics.

## Inference Optimization

Infernece optmization can be performed at three levels: model, hardware, service. 

### Model Optimization

Three aspects of foundational models make them expensive: 1) model size 2) auto-regressive (sequentail) decoding 3) attention mechanism.

#### Model Compression

Pruning is one option. It is finding a subenet within origianl model that captures most of the model's behaviour. There are encourging results but it is less used in practice. **Weight-only Quantization** is most useful as it works out-of-the-box and works extremely well. For instance, going from 32 to 16 reduces model's foot print to half. Distillation is also useful.

#### Autoregressive Bottleneck

Models usually operate at 1 token per second, for each step, entire model's parameters shift from GPU's memory to comptue units. It takes more time (100ms per token means 100 tokens 10s) and expensive (sometimes 100 input token = 1 output token). Hence, small improvement here can higher impact on user experence and latency. 

**Speculative Decoding**. A smaller model produces draft that is verified by larger model. Here is the process. 

1. Smaller model produces $k$ draft tokens: $$x_{t+1}, x_{t+2}, ..., x{t+k}$$
2. Target (Big) model verifes $k$ tokens. Efficient to verify.
3. Target model accepts largest subsquence it verfies, $j$ tokens: $x_{t+1}, ..., x{t+j}$.
4. Target model generates one extra token $t+j+1$.
5. Process goes back to step 1, with smaller model genrating $k$ tokens.
   
<img src="/deepCuriosity/img/ai_engineering/ch9-speculative_decoding.png">

If all draft is rejected, target model will produce entire sequence, which may lead to higher latency.

**Inference with Reference**. Sometimes, it is useful to just copy an entire chunk from the input. For example, if a model need to cite a certain quote. The main challenge is to design an algorithm for efficient referencing.

**Parallel Deocding**. Main Idea is to break the sequential dependency and produce multiple future tokens. These tokens can be produced by same decoder ([paper](https://arxiv.org/abs/2402.02057)) or by adding multiple heads that can prdict multiple tokens at specific positions ([Medusa](https://arxiv.org/abs/2401.10774)). It starts by generating $$k$$ future tokens and then verifying it, and if verification fails, regenerating. However, it is more challening to implement. 

#### Attention Mechanism Optimization

During inference, generating next token requires all prvious token keys and values. In order to avoid repeatative computation, KV cache stores these values (not required during training as all future tokens are known in advance). The KV cache is useful as recomputation grows qudratically while KV cache grows linearly. 

A challenge is size of KV cache as context etc increases, which restricts application based on hardware. The KV cache size can be calculated with following equation. 

$$ KV Cache Size = 2 \times B \times S \times L \times H \times M$$, 

where B is Batch Size, S is sequence length, L is number of transformer layers, H is model dimension, M is memory needed for cachel's numerical representation (e.g., FP16 vs FP32). 

**Example of Cache Size**. LLaMA2 13B, 40 Layers, 5120 model dimension, BS=32, Sequence Length =2040, 2 Bytes per value means it requires KV cache size of 54GB without optmization. 

There are three major methods to make it efficient: Redesign attention mechanism, Optmize KV cache, Writing kernel for attention computation.

#### Redesign Attention

Redesing can only be applied during training or fine-tuning. One option is local windowed attention which only attends to fixed size windowed tokens instead of all tokens. [Cross-layer attenion](https://arxiv.org/abs/2405.12981) and [multi query attention](https://arxiv.org/abs/1911.0215) share KV across layers. Grouped-query attention groups certain attention blocks and share KV values. Character.AI used these three methods (multi-query, interleaving local attention and global attenion) helped reduce KV cache by 20x.

#### Optmize KV Cache

Several methods that utilze different optimization methods to reduce size of cache. For isntance, vLLM's paged attention, KV cache quantization, , adaptive cache compression and selective KV cache. 

#### Writing Kernel for Attention Computation 

Write new kernel code (lower GPU-level code) to compute attention calcuations more efficiently. It requires deep understanding of underlying hardware, specific to single (or family) of hardware and usually kept as buisness secret. [FlashAttenion](https://github.com/Dao-AILab/flash-attention) is a famous example. These codes are frist converted into langauge compatiable with the ahrdware. 

### Inference Service Optimization

Its about resource mangement given dynamic workload (inference requests from different users with diff models.) and fixed amount of resources (memory and compute). No model modifications.

#### Batching

Inference from multiple users batched together. Three ways: static, dynamic and continous batch. 

**Static Batching**. Wait til bath is full
**Dynamic Batching**. Wait till a specific time and go without whatever you have. 
**Continous Batching**. Return response when any input of the batch is completed and fill it with new input. [Paper](https://www.usenix.org/conference/osdi22/presentation/yu).

#### Decopuling Prefilling and Decoding

Both phases of LLM have different profiles (e.g., compute bound vs memory bound), hence better to decouple them, even different machines.

#### Prompt Caching

Cache sysytem prompt or any part of prompt that is overlapping or repeatative. It requires significant engineering effort to implement. Avaiable in many model APIs. 

#### Parallelism

1. Replicate Parallelims. Models replicated across machines.
2. Model Parallelism. Divide models and put them in diff machines
3. Intra-operator parallelism. Divide operation acorss machiens. Communcation overhead could be an issue.
4. Pipeline Parallism. Divide model into multiple stages and scatter them across machines.
