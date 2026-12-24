# Lesson 1 — Introduction to NLP

## 1. Concept
**Natural Language Processing (NLP)** is a field of Artificial Intelligence concerned with enabling computers to process, analyze, interpret, and generate human language.

Examples include machine translation, sentiment analysis, spam detection, information extraction, summarization, and conversational assistants.

## 2. Why NLP is challenging
Human language is ambiguous and context-dependent. The same words can express different meanings depending on word order and context.

- “The doctor treated the patient.”
- “The patient treated the doctor.”

The same words appear in both sentences, but the roles and meanings differ. A computer does not automatically acquire human understanding merely by receiving text.

## 3. From text to model input
Conventional machine-learning models operate on numerical inputs. A common NLP pipeline transforms text into numerical representations.

```text
Raw text -> preprocessing (when appropriate) -> tokenization
         -> numerical representation -> model -> output
```

Important distinctions:
- **Tokenization** divides text into units called tokens.
- **Numerical representation** maps tokens or text into numbers, such as token IDs, count vectors, or embeddings.
- Token IDs are identifiers; by themselves, they do not encode semantic meaning.
- A model learns useful patterns and representations through training.

## 4. Broad evolution of NLP
These categories are a simplified historical overview; they overlap rather than strictly replacing one another.

### Rule-based approaches
Use manually written rules, dictionaries, patterns, and linguistic knowledge. Regular expressions for extracting dates are a simple example.

### Statistical approaches
Use counts, probabilities, and engineered numerical features. Examples include Bag of Words, TF-IDF, and N-gram language models.

### Neural approaches
Use neural networks to learn representations and patterns from data. Examples include Word2Vec, recurrent neural networks (RNNs), and long short-term memory networks (LSTMs).

### Transformer-based approaches
Use attention mechanisms to model relationships between tokens. Transformer architectures underpin many modern language models, including encoder-based and decoder-based models.

## 5. First practical example: whitespace splitting

```python
sentence = "The patient has diabetes"
tokens = sentence.split()
print(tokens)
# ['The', 'patient', 'has', 'diabetes']
```

This is a simple whitespace-based split, not a complete modern tokenizer. It does not handle punctuation, contractions, subwords, or all language-specific challenges.

## 6. Key definitions
- **NLP:** AI field focused on computational processing and generation of human language.
- **Corpus:** Collection of text used for analysis or model development.
- **Token:** A unit produced by a tokenizer.
- **Tokenization:** Process of dividing text into tokens.
- **Numerical representation:** Encoding text or tokens as numbers so algorithms can operate on them.
- **Language model:** A model that learns patterns in language sequences and estimates probabilities of possible continuations.

See the repository-level [glossary](../../glossary.md).

## 7. Industry applications
- Healthcare: extracting clinical entities and concepts from notes.
- Customer support: intent classification, routing, and summarization.
- Search: representing queries and documents for retrieval.
- Finance: processing reports, filings, and customer communications.
- Assistants: understanding instructions and generating responses.

## 8. Knowledge check
1. Why can't a conventional machine-learning model directly operate on raw human-readable text without a representation step?
2. What is the difference between tokenization and numerical representation?
3. Why can a frequency-based representation such as Bag of Words miss meaning or word order?

## 9. Mini assignment
Run the whitespace-splitting example. Then try:
- `"Hello, world!"`
- `"patient's report"`
- `"New York is busy."`

Explain at least two limitations you observe.

## 10. Revision pointers
- Text must be represented numerically for conventional ML computations.
- Tokenization and numerical encoding are different operations.
- Token IDs are vocabulary identifiers, not semantic embeddings.
- Language is context-dependent; word order can change meaning.
- NLP methods range from hand-written rules and statistical features to neural and Transformer-based models.
