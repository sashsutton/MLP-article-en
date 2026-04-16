# Academic Paper — Multilayer Neural Networks

**Author:** Sasha Sutton
**Institution:** Aix-Marseille Université
**Date:** April 2026

---

## Description

Academic paper written in LaTeX as part of a course unit. It presents the mathematical foundations of artificial neural networks, from the simple neuron model to modern training methods.

**Title:** *From Forward Propagation to Backpropagation: an Analysis of Learning Mechanisms in Multilayer Neural Networks*

---

## Contents

1. **Introduction** — context, motivation, outline
2. **The perceptron** — formal neuron, activation functions, XOR limit
3. **Multilayer networks and forward propagation** — MLP architecture, matrix notation, universal approximation theorem
4. **Backpropagation and gradient descent** — cost function, chain rule, weight update, SGD/Adam variants
5. **Practical problems** — overfitting, L2 regularisation, Dropout, weight initialisation, Batch Normalisation
6. **Conclusion and perspectives** — limitations of MLPs, outlook towards CNNs, RNNs, Transformers

---

## Files

| File | Description |
|------|-------------|
| `article.tex` | LaTeX source of the paper |
| `mlp-article-en.bib` | BibTeX bibliography |
| `style-LaTeX.cls` | Style sheet provided by the course unit |
| `cc-by.pdf` | Creative Commons CC-BY licence logo |

---

## Compilation

```bash
pdflatex article
bibtex article
pdflatex article
pdflatex article
```

---

## Main reference

*Deepmath: Mathematics for Deep Learning*, Bodin and Recher, Exo7 (2021).
