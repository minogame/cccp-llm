# Large Lanaguage Models with CCCP Era Techniques

This document organizes key research literatures on Large Language Models (LLMs) based on classical mathematical and engineering theories developed in the mid-20th century. These theories provide powerful analytical frameworks for understanding the internal mechanisms, interpretability, robustness, and controllability of LLMs.

## Stochastic Processes & Statistical Physics

Research in this section views the LLM as a high-dimensional dynamical system, using Markov chains, SDEs, and Random Matrix Theory to analyze its dynamics and parameter structure.

**Large Language Models as Markov Chains**
[https://arxiv.org/pdf/2410.02724v2](https://arxiv.org/pdf/2410.02724v2)

This paper proposes an innovative analytical perspective, abstracting the inference mechanism of Large Language Models (rather than the language itself) as a Markov chain on the vocabulary space. By constructing this model, researchers can apply Markov chain theory to analyze the system's stationary distribution, thereby understanding the long-term generation behavior of LLMs at a theoretical level.

**A Stochastic Dynamical Theory of LLM Self-Adversariality: Modeling Severity Drift as a Critical Process**
[https://arxiv.org/pdf/2501.16783](https://arxiv.org/pdf/2501.16783)

This paper focuses on LLM safety issues, specifically the self-amplification of potential biases in "Chain-of-Thought" (CoT). Its core contribution is modeling this dynamic process as a continuous-time Stochastic Differential Equation (SDE). Based on this model, the study employs the Fokker-Planck method to analyze the system's phase transition characteristics . This analytical perspective provides a new diagnostic criterion for LLM safety: ensuring the system remains in the "Subcritical" region to prevent the uncontrolled amplification of bias.

**Small Singular Values Matter: A Random Matrix Analysis of Transformer Models**
[https://arxiv.org/pdf/2410.17770](https://arxiv.org/pdf/2410.17770)

This paper uses Random Matrix Theory (RMT) to analyze the structure of high-dimensional LLM weight matrices. Its core methodology uses RMT (specifically the Marchenko-Pastur Law) as a "null hypothesis" for information. By observing the degree to which the singular value distribution of the model's actual weight matrices deviates from RMT predictions, the study identifies where information is stored. A key finding is that "small singular values matter": information is stored not only in the largest singular values but also in the smallest ones that deviate from RMT predictions, which has significant implications for model pruning and understanding.

**Black-box Detection of LLM-generated Text Using Generalized Jensen-Shannon Divergence**
[https://arxiv.org/abs/2510.07500v1](https://arxiv.org/abs/2510.07500v1)

This paper proposes an AI-generated text detection method called SurpMark. Its core idea is to model the dynamic changes in token "surprisals" during the generation process as a Markov chain and to achieve efficient detection by calculating the GJS score between this chain and a human writing reference chain.

## Quantitative Representation & Information Theory

Research in this section uses two paradigms of Information Theory (Kolmogorov's algorithmic perspective and Shannon's probabilistic perspective) as "probes" to measure and attribute information flow within LLMs.

**Position: Understanding LLMs Requires More Than Statistical Generalization**
[https://arxiv.org/abs/2405.01964](https://arxiv.org/abs/2405.01964)
This paper uses Kolmogorov Complexity (KC) as a profound theoretical analysis tool. Its core contribution is arguing that one of the fundamental reasons deep learning models (including LLMs) can generalize is their inherent "Simplicity Bias", meaning the model tends to learn simpler functions (lower KC) during training.

**The KoLMogorov Test: Compression by Code Generation**
[https://arxiv.org/abs/2503.13992v1](https://arxiv.org/abs/2503.13992v1)

This paper demonstrates a clever "meta-analysis" method. It reverses the analytical relationship, using Code-Generating LLMs (CodeLMs) as a tool to estimate the upper bound of the Kolmogorov Complexity (KC) for any given sequence $X$. This is achieved by prompting the LLM to generate the shortest program $P$ that outputs $X$, where the length of $P$ serves as an estimate of KC.

**Entropy-Lens: The Information Signature of Transformer Computations**
[https://arxiv.org/abs/2502.16570v1](https://arxiv.org/abs/2502.16570v1)

Article Summary: This paper proposes an analytical technique called "Entropy Flow." Its core contribution is visualizing and quantifying where information is "processed," "compressed," or "combined" by tracking the evolution of the Shannon Entropy of token representations within the Transformer (layer-by-layer), thereby opening the "black box" of internal model information processing.

## Cybernetics & Optimal Control

Research in this section views the LLM as a system to be "steered," applying the conceptual framework of Cybernetics (Wiener) and the mathematical tools of Optimal Control (Pontryagin) to achieve "Alignment" and "Controllability."

**Test-Time Alignment of LLMs via Sampling-Based Optimal Control in pre-logit space**
[https://arxiv.org/abs/2510.26219v1](https://arxiv.org/abs/2510.26219v1)

This paper proposes a training-free alignment method called AISP. Its core idea is to apply a perturbation $u$ as a "control input" in the LLM's pre-logits space and use optimal control techniques to real-time steer the LLM to generate high-reward outputs, thereby achieving controllability during inference.

**Data Selection via Optimal Control for Language Models**
[https://arxiv.org/abs/2410.07064](https://arxiv.org/abs/2410.07064)

This paper extends the application of optimal control theory from "test-time" to "training-time." Its core contribution is strictly formalizing the process of pre-training data selection as an optimal control problem, with the goal of computing an optimal data selection strategy that maximizes the model's final performance.

**Prompt Engineering Through the Lens of Optimal Control**
[https://arxiv.org/abs/2310.14201](https://arxiv.org/abs/2310.14201)

This paper applies the optimal control framework. Its core contribution is formalizing Prompt Optimization (the process of finding the best prompt) as an optimal control problem, seeking the optimal "control input" (i.e., the prompt) to guide the model to a desired output state.

**What's the Magic Word? A Control Theory of LLM Prompting**
[https://arxiv.org/abs/2310.04444v4](https://arxiv.org/abs/2310.04444v4)

This paper critically analyzes the limitations of directly applying Classical Control Theory (CCT) to LLMs. Its core contribution points out the fundamental "impedance mismatch" between the two. The analytical perspective notes that LLM dynamics are discrete, high-dimensional, and possess a "Shift-and-Grow" characteristic (the dynamic growth of the KV cache) that CCT cannot handle.

**Unveiling LLM Mechanisms Through Neural ODEs and Control Theory**
[https://arxiv.org/abs/2406.16985v1](https://arxiv.org/abs/2406.16985v1)

This paper's core contribution is remodeling the discrete dynamic process of Transformers as continuous-time Neural Ordinary Differential Equations (Neural ODEs), thereby building a bridge for applying continuous-domain control theory to analyze and ensure the stability and reliability of LLM training dynamics.

## Signal Processing & Frequency Domain Analysis

Research in this section views language and Transformer components (such as positional encoding) as "Signals," using tools like Fourier analysis and Wavelet transforms to deconstruct them and guide architectural improvements.

**Fourier Position Embedding: Enhancing Attention's Periodic Extension for Length Generalization**
[https://arxiv.org/abs/2412.17739v1](https://arxiv.org/abs/2412.17739v1)

This paper treats Transformer positional encoding as a signal processing problem. Its core contribution applies discrete signal processing theory to deeply analyze the internal working mechanism of RoPE (Rotary Position Embedding) from the frequency domain, mathematically linking it to the Non-Uniform Discrete Fourier Transform (NU-DFT).

**Wavelet-based Positional Representation for Long Context**
[https://arxiv.org/abs/2502.02004](https://arxiv.org/abs/2502.02004)

This paper provides a complete loop from theoretical analysis to architectural improvement. The analytical perspective points out that while RoPE is similar to a wavelet transform, its key flaw (poor extrapolation performance) lies in its use of only a fixed scale parameter. Based on this profound diagnosis, the improvement perspective proposes a new positional encoding method utilizing a full wavelet transform (capable of capturing multi-scale information), empirically demonstrating that this new method significantly improves the model's extrapolation capabilities on long sequences.
