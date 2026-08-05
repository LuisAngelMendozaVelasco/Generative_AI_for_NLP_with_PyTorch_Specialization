# Advanced Concepts of Transformer Architecture

In this module, you will learn how decoder-based models like GPT are trained using causal language modeling and implemented in PyTorch for both training and inference. You will explore encoder-based models, such as Bidirectional Encoder Representations from Transformers (BERT), and understand their pretraining strategies using masked language modeling (MLM) and next sentence prediction (NSP), along with data preparation techniques in PyTorch. You will also examine how transformer architectures are applied to machine translation, including their implementation using PyTorch. Through hands-on labs, you will gain practical experience with decoder models, encoder models, and translation tasks. The module concludes with a cheat sheet, glossary, and summary to help consolidate your understanding of key concepts.

- Explain how decoder-based transformer models like GPT use causal self-attention for language modeling
- Describe the key training components for decoder models, including causal masking and loss computation
- Implement a causal language modeling decoder using PyTorch and Hugging Face Transformers
- Apply decoder models in PyTorch for both training and inference modes using Hugging Face’s trainer and pipeline
- Execute a hands-on implementation of a GPT-like decoder model for text generation using Hugging Face and PyTorch [Lab]
- Explain how BERT uses masked language modeling (MLM) for encoder pretraining
- Summarize the role of next sentence prediction (NSP) in BERT’s bidirectional understanding of text
- Demonstrate how to prepare input data (tokenization, segment IDs, masks) for BERT model training in PyTorch
- Implement BERT pretraining using Hugging Face Transformers and the Trainer API in PyTorch
- Apply data preparation steps, including token masking and sequence pairing, for BERT training using Hugging Face
- Describe how transformer architecture supports sequence-to-sequence tasks such as language translation
- Implement a transformer model for machine translation in PyTorch using encoder-decoder architecture
- Perform pretraining of a BERT model using masked and next sentence prediction techniques in a lab environment
- Build a machine translation pipeline using PyTorch and Hugging Face's transformer-based translation models

## Decoder Models

- [Reading - Reading: Getting Started with Advanced Concepts of Transformer Models](./Readings/Reading1.md)

- [Video - Language Modeling with the Decoders and GPT-like Models](https://www.coursera.org/learn/generative-ai-language-modeling-with-transformers/lecture/DzlxH/language-modeling-with-the-decoders-and-gpt-like-models)

- [Video - Training Decoder Models](https://www.coursera.org/learn/generative-ai-language-modeling-with-transformers/lecture/CY3ny/training-decoder-models)

- [Video - Decoder Models- PyTorch Implementation-Causal LM](https://www.coursera.org/learn/generative-ai-language-modeling-with-transformers/lecture/o5cJQ/decoder-models-pytorch-implementation-causal-lm)

- [Video - Decoder Models: PyTorch Implementation Using Training and Inference](https://www.coursera.org/learn/generative-ai-language-modeling-with-transformers/lecture/DgV8I/decoder-models-pytorch-implementation-using-training-and-inference)

- [Lab - Hands-on Lab: Decoder GPT-like Models](./Labs/Decoder%20Causal%20LM%20GPT-like%20Models.ipynb)

- [Reading - Summary and Highlights](./Readings/Reading2.md)

## Encoder Models

- [Video - Encoder Models with BERT: Pretraining Using MLM](https://www.coursera.org/learn/generative-ai-language-modeling-with-transformers/lecture/cGqjP/encoder-models-with-bert-pretraining-using-mlm)

- [Video - Encoder Models with BERT: Pretraining Using NSP](https://www.coursera.org/learn/generative-ai-language-modeling-with-transformers/lecture/7qUrm/encoder-models-with-bert-pretraining-using-nsp)

- [Video - Data Preparation for BERT with PyTorch](https://www.coursera.org/learn/generative-ai-language-modeling-with-transformers/lecture/hqhhG/data-preparation-for-bert-with-pytorch)

- [Video - Pretraining BERT Models with PyTorch](https://www.coursera.org/learn/generative-ai-language-modeling-with-transformers/lecture/XEh5y/pretraining-bert-models-with-pytorch)

- [Lab - Hands-on Lab: Pretraining BERT Models](./Labs/Encoder%20Models%20with%20Baby%20BERT.ipynb)

- [Lab - Hands-on Lab: Data Preparation for BERT](./Labs/Data%20Preparations%20for%20BERT.ipynb)

- [Reading - Summary and Highlights](./Readings/Reading3.md)

## Application of Transformers for Translation

- [Video - Transformer Architecture for Language Translation](https://www.coursera.org/learn/generative-ai-language-modeling-with-transformers/lecture/oKEsi/transformer-architecture-for-language-translation)

- [Video - Transformer Architecture for Translation: PyTorch Implementation](https://www.coursera.org/learn/generative-ai-language-modeling-with-transformers/lecture/QDlUq/transformer-architecture-for-translation-pytorch-implementation)

- [Lab - Lab: Transformers for Translation](./Labs/M3-L3-Transformers%20for%20Translation.ipynb)

- [Reading - Summary and Highlights](./Readings/Reading4.md)

## Course Cheat Sheet and Glossary

- [Reading - Cheat Sheet: Language Modeling with Transformers](./Readings/GEN_AL_LLM_CHEATSHEET.pdf)

- [Reading - Course Glossary: Language Modeling with Transformers](./Readings/Reading5.md)

## Course Wrap-Up

- [Reading - Course Conclusion](./Readings/Reading6.md)

- [Video - ]()

- [Video - ]()

- [Video - ]()