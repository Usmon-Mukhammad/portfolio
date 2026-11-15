---
title: How LLMs Actually Generate Text — and Why They Hallucinate
description: From token prediction and Transformer architecture to the fundamental reasons why artificial intelligence can produce convincing but incorrect information.
date: 2026-11-15
series: ai
draft: true
---

## **Introduction: The Illusion of Understanding**

Imagine asking a Large Language Model (LLM) to explain a scientific concept, identify a research paper, or provide a specific API method. Within seconds, it produces a structured, grammatically correct, and seemingly authoritative answer. It might even include references, technical terminology, and detailed explanations.

But there is a problem: some of that information might be completely fabricated.

The research paper might not exist. The API method might be incorrect. The explanation might contain a fundamental factual error. Yet the response can appear just as convincing as a correct one.

This phenomenon is commonly known as **AI hallucination**.

To understand why it happens, we first need to reconsider how Large Language Models work. Despite their ability to communicate, explain complex subjects, and solve certain problems, LLMs do not generate responses in the same way humans retrieve information from memory or consult a verified database.

At their core, autoregressive language models learn statistical patterns in sequences of tokens and generate text by predicting what token is likely to come next, given the preceding context.

This seemingly simple mechanism, combined with billions of learned parameters and the Transformer architecture, produces remarkably sophisticated language capabilities. However, it also introduces fundamental limitations.

In this article, we will examine the process from the ground up: how text is converted into numerical representations, how Transformers process contextual information, how probability distributions determine the next token, and why these mechanisms can produce convincing but factually incorrect statements.

## How LLMs Actually Generate Text

Before understanding how an LLM generates a response, we need to understand how it represents and processes language internally.

A computer does not process a sentence in the same way a human reads it. Neural networks operate on numerical data, so natural language must first be transformed into a numerical representation.

This process involves several interconnected stages, beginning with tokenization and ending with the selection of the next token.

### Tokenization: Converting Text into Numerical IDs

The first step in processing text is **tokenization**.

Tokenization is the process of breaking a text sequence into smaller units called *tokens*. These tokens are then mapped to numerical identifiers that the model can process.

An important distinction is that tokens are not necessarily complete words. Depending on the tokenizer, a token might represent:

* A complete word.
* A subword fragment.
* A punctuation mark.
* A whitespace-containing text segment.
* Individual bytes or characters in certain tokenization schemes.

For example, consider the following sentence:

```
Large language models are powerful.
```

A tokenizer might divide it into:

```
["Large", " language", " models", " are", " powerful", "."]
```

Each token is then mapped to an integer using a predefined vocabulary:

```
[4532, 1821, 4210, 527, 8921, 13]
```

These numerical IDs are illustrative. Actual token IDs depend on the tokenizer and its vocabulary.

**But why not simply assign one token to every word?**

Because natural language contains an enormous number of possible words, variations, technical terms, names, and combinations of characters. A word-level vocabulary would be inefficient and would struggle with unfamiliar words.

Modern LLMs therefore commonly use subword tokenization algorithms.

One widely known approach is **Byte Pair Encoding (BPE)**.

BPE starts with smaller units and iteratively combines frequently occurring adjacent units into larger units. Over time, common words and word fragments become individual tokens, while less common words can still be represented through combinations of smaller tokens.

For example, a hypothetical tokenizer might represent:

```
"unbelievable"
```

as:

```
["un", "believ", "able"]
```

Another tokenizer might represent the same word differently.

This approach provides a balance between vocabulary size and the ability to represent previously unseen words.

#### Why Tokenization Matters

Tokenization affects more than just how text is divided.

It influences:

* **Context length:** Language models generally process a limited number of tokens, not a fixed number of words.
* **Computational cost:** The number of tokens affects processing requirements.
* **Language efficiency:** Different languages and writing systems can require different numbers of tokens to represent similar amounts of information.
* **Model behavior:** Unusual words, names, numbers and character sequences can be represented in unexpected ways.

For example, the English word "strawberry" might be divided into multiple tokens. This is one reason why some LLMs historically struggle with questions about counting individual letters: their internal representation is not necessarily aligned with the character structure that the question requires.

It is important to understand that tokenization itself does not give a model an understanding of language. It simply converts text into units that can be processed numerically.

### Embeddings: Turning Tokens into Vectors

After tokenization, the model has a sequence of numerical token IDs. However, these IDs are simply identifiers. They do not contain meaningful numerical relationships that a neural network can directly use to understand linguistic patterns.

For example, consider two token IDs:

```
"cat" → 4821
"dog" → 7392
```

The fact that 4821 is numerically closer to another ID than 7392 does not mean that the corresponding words are semantically closer. Token IDs are arbitrary indices in a vocabulary.

This is where **embeddings** come into play.

An embedding is a learned numerical representation of a token, typically expressed as a high-dimensional vector. Instead of working directly with arbitrary integer identifiers, the model maps each token ID to a vector containing floating-point values.

Conceptually, this mapping is performed using an embedding matrix.

Suppose a model has a vocabulary containing 50,000 tokens and an embedding dimension of 768. Its embedding matrix would have the following shape:

$$
E \in \mathbb{R}^{50000 \times 768}
$$

Each row corresponds to a token in the vocabulary, and each column represents one dimension of its learned embedding.

When the model receives a token ID, it retrieves the corresponding row from this matrix.

For example:

```
token_id = 4821

embedding = embedding_matrix[token_id]

# Illustrative output
[
    0.12,
    -0.45,
    0.81,
    0.23,
    -0.17,
    ...
]
```

The resulting vector is what gets passed into the neural network.

#### How Do Embeddings Capture Meaning?

The interesting part is that embeddings are not manually designed to represent meanings.

They are learned during model training.

During training, the model repeatedly processes token sequences and adjusts its parameters to improve its predictions. As a result, embedding vectors and subsequent internal representations become useful for capturing statistical and linguistic relationships.

For example, words that appear in similar contexts can develop related representations.

Consider these sentences:

```
The cat is sleeping on the sofa.
The dog is sleeping on the sofa.
```

The words "cat" and "dog" appear in similar linguistic contexts. During training, the model can learn representations that reflect this relationship.

However, we should distinguish between two concepts:

* **Token embeddings:** The initial learned vectors associated with token IDs.
* **Contextual representations:** The representations produced after tokens pass through Transformer layers and interact with surrounding context.

This distinction is important because the initial embedding of a token is generally the same regardless of where it appears, while its contextual representation can change significantly depending on the sentence.

For example:

```
I deposited money in the bank.

I sat on the river bank.
```

The token representing "bank" starts with the same embedding in both sentences. However, after processing the surrounding context through Transformer layers, its resulting representation can encode different contextual information.

This ability to incorporate context is one of the fundamental characteristics of modern Transformer-based language models.

#### Positional Information: Why Word Order Matters

There is another problem we need to solve.

If a model receives token embeddings without any information about their positions, it does not inherently know the order in which those tokens appeared.

Consider:

```
The dog chased the cat.
The cat chased the dog.
```

Both sentences contain exactly the same words, but their meanings are different because the word order changes.

Transformers therefore incorporate positional information into token representations.

Depending on the architecture, this can be achieved through learned positional embeddings, sinusoidal positional encodings, or other positional mechanisms such as Rotary Position Embeddings (RoPE).

Conceptually, the model combines token information with positional information:

$$
h_i = e_i + p_i
$$

Where:

* $h_i$ represents the initial input representation.
* $e_i$ is the token embedding.
* $p_i$ is the positional representation.

This equation illustrates additive positional embeddings; not every modern architecture uses this exact implementation.

The resulting representations contain information about both the token and its position in the sequence.

At this point, our text has gone through an important transformation:

```
Human-readable text
        ↓
Tokenization
        ↓
Token IDs
        ↓
Embedding lookup
        ↓
Numerical vector representations
        ↓
Transformer processing
```

The model now has numerical representations that can be processed by its neural network.

But how does it actually use these representations to understand relationships between different tokens?

That is the responsibility of the **Transformer architecture**, particularly its self-attention mechanism.

### Transformer Architecture: The Engine Behind LLMs

The Transformer architecture is the foundation of most modern large language models. Introduced in the 2017 research paper *Attention Is All You Need*, it replaced the recurrent processing used by many earlier sequence models with an architecture built around attention mechanisms.

To understand how GPT-style models generate text, we need to look at a specific type of Transformer: the **decoder-only Transformer**.

Not every Transformer has the same structure. Common variations include:

* **Encoder-only models:** such as BERT, designed to build contextual representations of input text.
* **Encoder-decoder models:** such as T5, designed to transform an input sequence into an output sequence.
* **Decoder-only models:** such as GPT, designed to generate sequences autoregressively.

GPT-style LLMs primarily use the decoder-only architecture.

**Inside a Decoder-Only Transformer**

After tokenization and embedding, the model has a sequence of numerical vectors. These vectors are passed through a stack of Transformer blocks.

Each block contains two major computational components:

* **Self-attention:** allows each token representation to incorporate information from relevant preceding tokens.
* **Feed-forward network (MLP):** applies additional learned transformations to each token representation.

These components are supported by residual connections and normalization layers, which help information flow through the network and make deep models easier to train.

A simplified representation looks like this:

![1.00](/blog/media/2026/11/h5d9-image.png)

The actual architecture may differ in details such as normalization placement, positional mechanisms, attention implementation, and the number of layers. This diagram represents the general structure rather than a universal implementation.

**Causal Self-Attention: Preventing Access to Future Tokens**

One important property of decoder-only language models is causal attention.

When generating a sequence, the model must not use information from tokens that have not yet been generated. Otherwise, it could access future parts of the sequence while predicting the next token.

A causal attention mask prevents this.

For example, when processing the sequence:

```
The model generates useful answers
```

The token `The` can only attend to itself. The token `model` can attend to `The` and `model`. The token `generates` can attend to the preceding tokens and itself.

The model cannot use `answers` when computing the representation used to predict that token.

This restriction ensures that the architecture follows the autoregressive generation process.

We will examine how this mechanism works internally, including queries, keys, values, and attention scores, in the next section.

**The Feed-Forward Network and Residual Connections**

Self-attention allows information to move between token positions. The feed-forward network performs additional transformations on the resulting representations.

A typical feed-forward network consists of learned linear transformations and a nonlinear activation function. It is applied independently to each token position, using shared parameters across positions.

Residual connections provide another important part of the architecture.

Instead of replacing a token's representation entirely after each operation, the network adds the transformed result to the original input representation. This helps preserve information and supports gradient flow during training.

Normalization layers help stabilize the distribution of activations throughout the network. Modern architectures commonly use variants of Layer Normalization or RMSNorm.

Together, these components allow the model to build increasingly sophisticated contextual representations across many layers.

**From Transformer Blocks to the Output**

After passing through the Transformer blocks, the model has a final representation for each token position.

For next-token generation, the representation at the final position is transformed by an output projection into a vector whose size corresponds to the model's vocabulary.

These output values are called **logits**.

They are not probabilities yet. They are numerical scores that will later be converted into a probability distribution over possible next tokens.

That conversion is the next important part of the generation process.
