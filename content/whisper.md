---
title: "Whisper: how OpenAI's open speech recognition model works"
slug: whisper
description: How OpenAI's Whisper turns speech into text with one transformer, what 680,000 hours of web audio bought, the model sizes, and where it still fails.
date: 2026-12-13
series: ai-explained
youtube: fF13g_-giwM
facebook: https://facebook.com/reel/1776192730114638
instagram: https://www.instagram.com/p/Dg43Ejyocdw/
tags: speech recognition, whisper, openai, transformers, audio
---
One open model can transcribe, translate and identify spoken languages. **That is Whisper.**

## What it is

[Whisper](https://github.com/openai/whisper) is "a general-purpose speech recognition model" from OpenAI, described in the 2022 paper [Robust Speech Recognition via Large-Scale Weak Supervision](https://arxiv.org/abs/2212.04356). It is "a multitasking model that can perform multilingual speech recognition, speech translation, and language identification." Its "code and model weights are released under the MIT License."

## The data

According to the [model card](https://github.com/openai/whisper/blob/main/model-card.md), the models "are trained on 680,000 hours of audio and the corresponding transcripts collected from the internet." About 65% (438,000 hours) is English audio with English transcripts. The rest is non-English audio, with English or same-language transcripts, covering "98 different languages."

Those web transcripts are noisy, so OpenAI describes the training as "weakly supervised." The bet was scale over perfectly labelled data.

## How it works

- **Audio in.** The code resamples audio to 16 kHz and processes it in 30-second chunks; `transcribe()` uses "a sliding 30-second window" for longer files.
- **Spectrogram.** Each chunk becomes a log-Mel spectrogram, a picture of sound frequencies over time (80 mel bands by default in the code).
- **Encoder and decoder.** "A Transformer sequence-to-sequence model" encodes the spectrogram, and the decoder writes text tokens one at a time.
- **Task tokens.** All tasks are "jointly represented as a sequence of tokens to be predicted by the decoder," using "special tokens that serve as task specifiers," such as `<|transcribe|>` and `<|translate|>`.

That design allows "a single model to replace many stages of a traditional speech-processing pipeline."

## Sizes

There are six sizes: tiny (39M parameters), base (74M), small (244M), medium (769M), large (1,550M) and turbo (809M). "The `turbo` model is an optimized version of `large-v3` that offers faster transcription speed with a minimal degradation in accuracy," about 8× faster than large in OpenAI's A100 test. The English-only `.en` models "tend to perform better, especially for the `tiny.en` and `base.en` models."

## Strengths and limits

OpenAI reports "improved robustness to accents, background noise, and technical language" compared with many existing systems. But:

- "Whisper's performance varies widely depending on the language," and accuracy is "directly correlated with the amount of training data" for that language.
- Because of the noisy training data, "the predictions may include texts that are not actually spoken in the audio input (i.e. hallucination)."
- The architecture "makes it prone to generating repetitive texts."

## Tip

General practice: for transcripts that matter (medical, legal, meeting minutes), have a person review the output, and look closely at silent or noisy stretches, where made-up text is easiest to miss. If you only need English, try the `.en` models first.

## Takeaway

> Speech in, text out, in many languages.

## Sources

- [openai/whisper](https://github.com/openai/whisper) (README and code)
- [Whisper model card](https://github.com/openai/whisper/blob/main/model-card.md)
- OpenAI, [Robust Speech Recognition via Large-Scale Weak Supervision](https://arxiv.org/abs/2212.04356) (arXiv 2212.04356)
