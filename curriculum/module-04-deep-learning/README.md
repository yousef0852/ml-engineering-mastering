# Module 04 — Deep Learning (Weeks 7–8)

> **What this module owns:** PyTorch fluency at engineering depth. Training mechanics. CNN, RNN, Transformer fundamentals. Enough to build, debug, and defend any modern neural network.

---

## Why PyTorch (Not TensorFlow)

PyTorch dominates research (~85% of papers) and is the de facto industry standard outside Google. Hugging Face is built on PyTorch. ONNX export from PyTorch is mature.

Pick PyTorch. Learn TensorFlow only if a specific job demands it.

---

## Concepts (in learning order)

### 1. Tensors and autograd
- `torch.tensor` — like NumPy but on GPU and with gradients
- `requires_grad`, `.backward()`, `.grad`
- `torch.no_grad()` — when and why
- Computational graph — built dynamically every forward pass
- **Depth target:** explain WHY PyTorch's dynamic graph differs from TensorFlow 1.x's static graph

### 2. `nn.Module` — the building block
- Subclassing `nn.Module`
- `__init__` for layers, `forward` for the computation
- Parameters vs buffers
- `.eval()` vs `.train()` mode (and what changes — dropout, batchnorm)
- **Depth target:** build a 3-layer MLP from scratch, no pre-built layers, only `nn.Parameter`

### 3. The training loop (manual, no Trainer)
- Forward pass, loss computation, `.backward()`, optimizer step
- Why `optimizer.zero_grad()` matters
- Gradient accumulation for large batches
- Mixed precision training (`torch.cuda.amp`)
- **Depth target:** write a training loop from memory, hit ≥ 95% on MNIST

### 4. Optimizers and learning rate schedules
- SGD, momentum, RMSProp, Adam, AdamW
- Why AdamW for transformer fine-tuning (decoupled weight decay)
- LR warmup + cosine decay — the modern default
- Gradient clipping — when, why, what value
- **Depth target:** implement Adam from scratch, train MNIST, compare loss curves to PyTorch's Adam

### 5. Activation, loss, normalization
- Activations: ReLU, GELU, Swish — when each fits
- Losses: cross-entropy (already from Module 02), MSE, focal loss, contrastive
- Batch norm vs Layer norm vs Group norm — when each fits
- **Depth target:** explain why Transformers use Layer norm, not Batch norm

### 6. CNN fundamentals
- Convolutions, kernels, stride, padding
- Receptive field — why deeper networks see more context
- Pooling (max, avg, global)
- Modern CNNs: ResNet (skip connections), EfficientNet
- Transfer learning — freeze + fine-tune workflow
- **Depth target:** fine-tune a ResNet-18 on CIFAR-100 to ≥ 80% accuracy

### 7. RNN, LSTM, GRU (briefly)
- The vanishing gradient problem in plain RNN
- LSTM gates: input, forget, output, cell
- GRU as the simpler LSTM
- Why these are mostly historical now (replaced by Transformers)
- **Depth target:** implement an LSTM cell from scratch — explain each gate

### 8. The Transformer
- Self-attention: Q, K, V, scaled dot-product
- Why the √d scaling exists (variance argument)
- Multi-head attention as parallel projections
- Positional encoding (sinusoidal vs learned vs RoPE)
- Encoder-decoder, encoder-only (BERT), decoder-only (GPT)
- **Depth target:** implement single-head attention in 50 lines, no library

### 9. Pre-training and fine-tuning paradigm
- Why we pre-train: transfer of representations
- BERT MLM vs autoregressive LM
- Fine-tuning strategies: full vs LoRA vs adapter
- Catastrophic forgetting and mitigation
- **Depth target:** fine-tune `distilbert-base-uncased` on a binary text classification task, document the loss curve

### 10. Practical training survival
- Reproducibility (`torch.manual_seed`, deterministic algorithms)
- Memory profiling (GPU memory, where it goes)
- Common training failures (loss NaN, loss explodes, loss plateaus)
- TensorBoard / Weights & Biases for tracking
- **Depth target:** debug a deliberately broken training run (write the broken version yourself first)

---

## Curated Resources

### Primary
**[Hands-On Machine Learning, 3rd ed — Ch 10–17 (DL chapters)](https://www.oreilly.com/library/view/hands-on-machine-learning/9781098125967/)** — same book as Module 03, different half.

### Karpathy (mandatory)
**[Andrej Karpathy — Neural Networks: Zero to Hero](https://www.youtube.com/playlist?list=PLAqhIrjkxbuWI23v9cThsA9GvCAUhRvKZ)** — watch all 8 videos. Take notes. The single best free DL resource on the internet.

### Transformer deep-dive
**[Annotated Transformer (Harvard NLP)](http://nlp.seas.harvard.edu/2018/04/03/attention.html)** — line-by-line implementation of "Attention Is All You Need."

### Goodfellow Deep Learning Book — selected chapters
**[Ch 6 (Feedforward Networks), Ch 7 (Regularization), Ch 8 (Optimization), Ch 9 (CNNs), Ch 10 (RNNs)](https://www.deeplearningbook.org/)** — free online, dense.

### Skip
- 3-hour "build GPT from scratch" tutorials (do Karpathy's instead, it's better)
- TensorFlow tutorials (wrong stack)
- "Deep Learning Crash Course" YouTube content (under-depth)

---

## Real Challenges

### Challenge 1 — Backprop you can defend
- **Task:** in pure NumPy, train a 3-layer MLP on MNIST to ≥ 97% test accuracy. Write a markdown derivation alongside.
- **Constraints:** no autograd, no PyTorch. Manual gradients only.
- **Deliverable:** code + derivation document + write-up of bugs you found

### Challenge 2 — Adam from scratch
- **Task:** implement Adam optimizer in NumPy or pure PyTorch (no `torch.optim`). Train a small CNN on CIFAR-10. Compare loss curves to `torch.optim.Adam`.
- **Constraints:** include bias correction. Match PyTorch's loss curve within reasonable tolerance.
- **Deliverable:** code + plot + 1-page write-up

### Challenge 3 — Single-head attention
- **Task:** implement scaled dot-product self-attention. Wrap it in a one-layer encoder. Train it on a tiny synthetic task (sequence reversal or sorting).
- **Constraints:** no `nn.MultiheadAttention`. Show that it actually learns the task.
- **Deliverable:** notebook + visualization of attention weights

### Challenge 4 — Fine-tune a pre-trained model
- **Task:** fine-tune `distilbert-base-uncased` (or your language equivalent) on a binary text classification problem of your choice.
- **Constraints:** use Hugging Face Trainer API. Track with W&B or TensorBoard. Include calibration analysis from Module 03.
- **Deliverable:** notebook + model card + 1-page write-up

### Challenge 5 — Transfer learning on images
- **Task:** fine-tune ResNet-18 on a small image classification dataset (≥ 5 classes, ≥ 1000 images). Beat the baseline (training from scratch).
- **Constraints:** use proper data augmentation. Document the freeze-then-unfreeze schedule.
- **Deliverable:** notebook + write-up of the augmentation choices

---

## Microsoft Cert Mapping

This module aligns with **Course 4: Deep Learning and Generative AI** in the Microsoft cert. That course is lighter on PyTorch and heavier on conceptual coverage — run them in parallel.

---

## Definition of Done

- [ ] All 10 concepts understood (defendable)
- [ ] At least 2 Real Challenges completed and pushed
- [ ] One blog post: "I implemented backprop from scratch and here's what surprised me"
- [ ] Microsoft Course 4 completed
- [ ] Module 04 row checked off in `progress.md`

---

## Anti-Patterns

- Treating PyTorch as a black box (`.fit`-style) — always write the manual training loop at least once
- Skipping the Karpathy series because "I already know NNs" — you don't until you've done micrograd
- Using the Trainer API before you've written a manual loop
- Skipping mixed precision because "it's a config thing" — it isn't, it's a numerical-stability concept
- Skipping the LSTM section because "Transformers won" — gates and gradient flow are the unifying concepts

---

## What This Module Replaces

- The "I follow tutorials but couldn't write the loss function from scratch" gap
- The senior interview question on attention math you currently freeze on
- The dependency on someone else's training script
