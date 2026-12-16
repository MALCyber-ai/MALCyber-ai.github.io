---
layout: post
title: The Building Blocks of AI
date: 2026-12-12
author: Marcos A. Lupio Cado
topic: AI Security
description: Machine Learning (ML) is a subfield of AI that refers to a computer's ability to learn from data without explicitly given instructions.
excerpt: Machine Learning (ML) is a subfield of AI that refers to a computer's ability to learn from data without explicitly given instructions.
---

## Machine Learning

Machine Learning (ML) is a subfield of AI that refers to a computer's ability to learn from data without explicitly given instructions.

## Machine Learning Lifecycle

### Figure 1

<figure>
  <img src="{{ '/images/building-blocks-of-ai/figure-1-ml-lifecycle.png' | relative_url }}" alt="Circular diagram of the machine learning lifecycle: Define Problem, Data Collection, Algorithm Selection + Model, Data Cleaning, Feature Engineering, Model Evaluation + Training, Model Deployment, and Model Monitoring.">
  <figcaption>ML Lifecycle Visualization</figcaption>
</figure>

<aside class="callout">
  <p>Note: Overfitting is when a model becomes so familiar with its training data that it fails to generalize to new, unseen data. Rather than learning the underlying pattern, it essentially memorizes the examples it was trained on.</p>
</aside>

## Machine Learning Algorithms

ML algorithms are mathematical methods to learn patterns of data. Every algorithm follows the same structure: a decision process that makes predictions based on input data, an error function that evaluates how far those predictions were, and a model optimization process that adjusts the algorithm to do better next time.

### Figure 2

<figure>
  <img src="{{ '/images/building-blocks-of-ai/figure-2-ml-algorithm-structure.png' | relative_url }}" alt="Diagram of an ML algorithm with three parts: a decision process, an error function, and a model optimization process.">
  <figcaption>ML algorithm's structure</figcaption>
</figure>

## ML Algorithm Categories

### Supervised Learning

The model learns on labeled data. Every example comes with the correct answer attached. The model learns to match inputs and outputs based on the labelled data. For example, recognizing a phishing email.

### Unsupervised Learning

The model works with unlabeled data and must find its own structure. The algorithm finds the patterns, clusters, and relationships on its own. For example, detecting an anomaly in network traffic.

### Semi-Supervised Learning

The model uses a small portion of labeled data to guide the learning process across a much larger pool of unlabeled data. It is practical in situations where labelling data is expensive or time consuming.

### Reinforcement Learning

An agent learns by taking action in an environment and receiving rewards or penalties based on the outcomes. Over time, the agent refines its behavior to maximize reward. For example, an autonomous pen-testing agent receives a score after taking an action.

## Neural Networks and Deep Learning

### Simulating Intelligence

A neural network is made up of layers of nodes. Each node represents a neuron and each connection acts as a synapse. A neural network is made up of input, hidden, and output layers as shown in figure 3. The input layer receives raw data. The number of nodes depends on the data type. The hidden layer refines the input, extracting increasingly complex features as the signal moves deeper. Each connection carries a weight that determines how much influence it has on the next layer. The output layer produces the final prediction.

### Figure 3

<figure>
  <img src="{{ '/images/building-blocks-of-ai/figure-3-neural-network-layers.png' | relative_url }}" alt="Diagram of an artificial neural network with an input layer, a hidden layer, and an output layer.">
  <figcaption>Neural Network Layers</figcaption>
</figure>

## Large Language Models (LLMs)

LLMs are deep learning models that process and generate text by predicting the next word in the sequence. LLMs are trained in the pre-training phase, where they process vast amounts of text. In contrast to supervised learning, LLMs operate via billions of parameters, numerical values that function like puzzle pieces. During pre-training, an LLM is fed a piece of text with the last word removed. The model first guesses the answer, and it gets compared to the correct answer via an algorithm called backpropagation to make the answer accurate in the next attempt. The process is repeated trillions of times. The key innovation of LLMs is attention, the ability to assign scores to different words depending on context.

After pre-training, humans are involved in a process called Reinforcement Learning from Human Feedback (RLHF). Reviewers evaluate parameters, flag anything unhelpful or problematic, and adjust parameters accordingly.

## Conclusion

Artificial intelligence is the overarching field. Machine Learning is a subfield of AI that enables learning from data. Deep Learning is the subfield of ML that use neural networks to process data at scale without human intervention. Large Language Models are advanced DL models built on transformer neural networks, designed to understand and generate human text.
