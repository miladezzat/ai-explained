---
title: "Variational autoencoders: how a VAE learns to generate new data"
slug: vae
description: How a variational autoencoder works, from the probabilistic encoder and two-part loss to the reparameterization trick and sampling new data, based on Kingma and Welling's paper.
date: 2026-12-26
series: ai-explained
youtube: Unyt20nE9z4
facebook: https://facebook.com/reel/2253558185372088
instagram: https://www.instagram.com/p/Dha_Rv9DiPv/
tags: vae, variational autoencoder, generative models, reparameterization trick, deep learning, ai explained
---
A plain autoencoder compresses data, but cannot make new samples. **A variational autoencoder can.**

## The gap in a plain autoencoder

An autoencoder squeezes an input into a small code, then rebuilds the input from that code. It is great for compression, but its codes are scattered points (general intuition): pick a random code and the decoder often produces garbage, because nothing taught it what lives between those points.

## Kingma and Welling's question

[Auto-Encoding Variational Bayes](https://arxiv.org/abs/1312.6114) (Diederik Kingma and Max Welling, submitted December 2013) opens with: "How can we perform efficient inference and learning in directed probabilistic models in the presence of continuous latent variables with intractable posterior distributions, and large datasets?" Their answer, with a neural network as the encoder, is what they call "the variational auto-encoder."

## Encode a distribution

The paper calls the two halves a "probabilistic encoder" and a "probabilistic decoder."

- The **encoder** outputs a mean and a variance for every latent dimension: a cloud, not a point.
- The **decoder** takes a sample `z` from that cloud and tries to rebuild the input.

## The two-part loss

The objective (the variational lower bound, often called the ELBO) has two terms. One is a reconstruction term. The other is a KL divergence between the encoder's distribution and the prior, which "acts as a regularizer." The prior is a standard Gaussian, `N(0, I)`, so the KL term pulls every code distribution toward the same simple shape, and for Gaussians it has a closed form:

```python
kl = -0.5 * torch.sum(1 + log_var - mu**2 - log_var.exp())
```

## The reparameterization trick

You can't backpropagate through a random sample. The fix is to move the randomness outside the network:

```python
eps = torch.randn_like(sigma)
z = mu + sigma * eps
```

Now `z` is a plain function of `mu`, `sigma` and some noise, and the paper's estimator "can be straightforwardly optimized using standard stochastic gradient methods." It also notes that one sample per data point is enough "as long as the minibatch size M was large enough, e.g. M = 100."

## Generating new data

To generate, skip the encoder: sample `z` from the prior and run the decoder. Because the KL term kept codes close to that prior, random samples land somewhere the decoder understands. The paper tested the model on MNIST and Frey Face.

## Tip

General practice: VAE samples are often blurry compared with GANs or diffusion models, but VAEs remain useful as compressors. [Latent diffusion models](https://ai.miladezzat.com/diffusion-models/) run their diffusion in a VAE's latent space. For a different use of autoencoders, see [sparse autoencoders for interpretability](https://ai.miladezzat.com/sparse-autoencoders/).

> Encode a cloud, not a point.

## Sources

- [Kingma & Welling: Auto-Encoding Variational Bayes (arXiv 1312.6114)](https://arxiv.org/abs/1312.6114)
