# ATIS Slot Filling & Intent Detection 

This repository contains my implementation of an **RNN/LSTM-based Sequence Labeling** model for joint Slot Filling and Intent Detection, developed for the Deep Learning course at the University of Tehran (Fall 2025).

The project uses the classic **ATIS (Airline Travel Information System)** dataset to extract flight-related entities and identify user intents.

## Highlights
* **Architecture:** Custom PyTorch implementation using Recurrent Neural Networks (LSTMs) and word embeddings.
* **Task:** Natural Language Processing (NLP) - Sequence Labeling and Classification.
* **Dataset:** ATIS (Airline Travel Information System) text corpus. ([download](https://www.kaggle.com/datasets/siddhadev/atis-dataset-clean))
* **Pipeline:** End-to-end data preprocessing, tokenization, training, and evaluation with specific slot tracking.



## Results
*Check the notebook to see how the model perfectly predicts complex flight queries, classifying stops, origins, and destinations!*



## References 

This implementation is based on the architecture and methodology proposed in the following paper:
[Attention-Based Recurrent Neural Network Models for Joint Intent Detection and Slot Filling](https://arxiv.org/abs/1609.01454) by  Bing Liu, Ian Lane (2016).

---

*Authors: Fatemee Ghalami* 
