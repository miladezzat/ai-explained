---
title: Embedding inversion attacks: turning vectors back into text
slug: embedding-inversion
description: How Vec2Text recovers 92% of short texts exactly from their embeddings, what that means for vector databases, and how to protect embeddings like the text they came from.
date: 2026-12-06
series: ai-explained
youtube: vZ3OlbUUdGU
facebook: https://facebook.com/reel/1210092751707719
instagram: https://www.instagram.com/p/Dgm1-y-jbEe/
tags: llm, security, embeddings, privacy, rag
---
Is an embedding safe to share? **Embedding inversion turns the vector back into text.** Many apps store text embeddings in a vector database and treat that list of numbers as anonymous, as if the meaning were kept but the words were gone. Research from 2023 shows that assumption does not hold.

## Vec2Text

In *Text Embeddings Reveal (Almost) As Much As Text* (Morris, Kuleshov, Shmatikov and Rush, EMNLP 2023), the authors ask whether you can get the original text back from its embedding alone. They "frame the problem as controlled generation: generating text that, when reembedded, is close to a fixed point in latent space."

Their method, Vec2Text, works in a loop:

1. A model makes an initial guess at the text from the target embedding.
2. That guess is embedded again with the same embedding model.
3. The method compares the two embeddings and corrects the text to close the gap.

In the paper's words, it "guesses an initial hypothesis and iteratively refines this hypothesis by re-embedding and correcting the hypothesis." In one example from the paper, the text is recovered perfectly "after 4 rounds of correction." The best results run many correction steps and add a beam search over whole sentences.

## How well it works

The headline number: "a multi-step method that iteratively corrects and re-embeds text is able to recover 92% of 32-token text inputs exactly," with "a near-perfect BLEU score of 97.3." Those results were against GTR-base, a popular open embedding model, and the open-source [vec2text project](https://github.com/jxmorris12/vec2text) also ships a corrector for OpenAI's text-embedding-ada-002 embeddings.

The privacy test is the sobering part. On embedded clinical notes, the authors "are able to recover 89% of full names from embedded notes."

This is a big step up. Earlier work, as the Vec2Text paper describes it, had "only been able to recover an approximate bag of words given embeddings from shallow networks." Vec2Text is not alone either: GEIA, a generative embedding inversion attack from the same year, also aims "to reconstruct input sequences based only on their sentence embeddings."

## Defenses

The Vec2Text paper also tests adding small random (Gaussian) noise to embeddings, which can hurt inversion while search keeps mostly working. It is a trade-off you have to tune, not a free fix.

The practical lesson (general practice, not from the papers): treat embeddings like the text itself. Put the same access control and encryption on your vector store that you put on the source documents, keep embeddings out of logs and analytics, and if you share a vector store with a partner or vendor, assume you shared the documents.

Embeddings are not anonymous. Protect them like text.

## Sources

- Morris, Kuleshov, Shmatikov and Rush, [Text Embeddings Reveal (Almost) As Much As Text](https://arxiv.org/abs/2310.06816), EMNLP 2023 ([ACL Anthology](https://aclanthology.org/2023.emnlp-main.765))
- [vec2text on GitHub](https://github.com/jxmorris12/vec2text)
- Li, Xu and Song, [Sentence Embedding Leaks More Information than You Expect: Generative Embedding Inversion Attack to Recover the Whole Sentence](https://arxiv.org/abs/2305.03010)
