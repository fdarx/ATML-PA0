# ATML PA0 — Assignment 0

**EE-5102 / CS-6304 — Advanced Topics in Machine Learning**
Fahad Rasool Dar · Individual submission

---

## About

Assignment 0 builds the foundation for the course: revisiting deep-learning
fundamentals, setting up a reproducible workflow, and documenting the findings in a
report. Each task takes a pretrained model and probes how it represents, transfers,
or generates visual information.

**Task 1 — Convolutional Neural Networks.** Inner workings of ResNet-152. Transfer
learning onto CIFAR-10 with a frozen backbone, what breaks when residual connections
are removed, how class separability evolves across network depth, and which
fine-tuning strategy trades compute against accuracy best on a non-ImageNet dataset.

**Task 2 — Vision Transformers.** Self-attention applied to image patches:
classification with a pretrained ViT, visualising the `[CLS]` token's attention over
patches, robustness to patch masking, and `[CLS]` versus mean-pooled representations.

**Task 3 — Contrastive Learning and CLIP.** Zero-shot classification on STL-10 under
different prompting strategies, the image–text modality gap in CLIP's embedding
space, and bridging it with an orthogonal Procrustes transform.

**Task 4 — Variational Autoencoders.** Building a VAE for MNIST, analysing its latent
space, reconstructions and samples, and comparing the implementation against
Doersch's reference tutorial.

---

## Layout

```
notebooks/   executed notebooks, figures inline
figures/     figures as PNG
results/     the numbers behind the figures, CSV/JSON
```

Large intermediate tensors are not committed — they are regenerable by re-running the
notebooks.

---

## Running

Kaggle notebook, **GPU T4 x2** accelerator, **Internet enabled** (datasets and
pretrained weights download at runtime). Run each notebook top to bottom.

Task 1 takes roughly 1 h 45 m end to end. Tasks 3 and 4 are much shorter, at roughly
8 minutes and 5 minutes respectively.

---

## Status

| Task | Notebook | Report |
|---|---|---|
| 1 — CNNs | ✅ | ✅ |
| 2 — ViT | ✅ | ✅ |
| 3 — CLIP | ✅ | ✅ |
| 4 — VAE | ✅ | ✅ |
