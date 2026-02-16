# Lab 2: FFNN, RNN and GNN for Malware Detection (API Call Sequences)

This repository contains the development of a laboratory project for **malware detection** using
progressively more complex models. It starts from a simple **frequency-based baseline** and then moves to
deep learning architectures (**FFNN**, **RNN**, and **GNN**) on an API-call-sequence dataset
(**Goodware vs Malware**).

## Repository Contents
* **Lab Report (PDF)**: A concise report describing the approach, preprocessing choices, hyperparameter tuning, and final performance across all tasks.

* **Jupyter Notebook (ipynb + html)**: Full, executable pipeline (data loading, vocabulary creation, frequency features, padding/truncation, encodings, training/validation/testing, plots, and classification reports).

* **Assignment (PDF)**: The official lab, describing objectives, tasks (baseline → FFNN → RNN → GNN) and evaluation requirements.

* **Dataset (ZIP)**: Zip containing the provided train/test API-call-sequence data.

## Project Objectives
* Build a **Bag-of-Words frequency baseline** and train a **Random Forest**, tuned for **macro F1** to handle class imbalance.
* Analyze key dataset aspects (vocabulary coverage, sparsity, and imbalance) to guide modeling choices.
* Develop **FFNN** models with fixed-size inputs (padding/truncation), comparing **ID encoding** vs **embeddings**, and applying basic regularization (e.g., BatchNorm / pooling).
* Train **sequence models** (**RNN**, **BiRNN**, **BiLSTM**) and compare accuracy–complexity tradeoffs against FFNN.
* Represent sequences as graphs and evaluate **GNNs** (**GCN**, **GraphSAGE**, **GAT**), with tuning and imbalance-aware training.
* Compare all approaches and identify the best model based on **macro F1** and minority-class performance.