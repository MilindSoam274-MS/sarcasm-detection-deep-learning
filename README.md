# Sarcasm Detection with Deep Learning

## Project Overview

Detecting sarcasm is a challenging task in Natural Language Processing (NLP) because it often relies on subtle cues, context, and tone that are not always apparent in text. This project is a comprehensive exploration of various deep learning models to classify text (such as news headlines or reviews) as either sarcastic or not. It includes a wide range of experiments, from traditional LSTMs to state-of-the-art Transformers, and also covers model deployment.

---

## Dataset & Word Embeddings

* **Dataset:** The models were trained on a standard sarcasm detection dataset, likely the "News Headlines Dataset for Sarcasm Detection" from Kaggle.
* **Word Embeddings:** The project explores several powerful pre-trained word embedding techniques to represent the text data numerically:
    * **GloVe (Global Vectors for Word Representation)**
    * **Word2Vec**
    * **FastText (crawl-300d-2M)**

---

## Models & Techniques Explored

This repository is a collection of experiments that build, train, and compare the performance of various models:

* **Recurrent Neural Networks (RNNs):**
    * **LSTM (Long Short-Term Memory)**
    * **BiLSTM (Bidirectional LSTM)**
* **Convolutional Neural Networks (CNNs)**
* **Transformers**
* **Traditional ML:** Using **Logistic Regression** as a baseline.

---

## Results & Final Testing

After extensive experimentation with different architectures, the final performance evaluation was conducted on the test dataset. The key results and testing pipelines can be found in the following notebooks:

* **`Testing_crawl_Bilstm_sarcastic_reviews.ipynb`**: Evaluates the best-performing **BiLSTM** model, which utilizes FastText (crawl) embeddings.
* **`testing_transformer_crawl_bilstm.ipynb`**: Evaluates the performance of the **Transformer-based** architecture.

---

## Notebooks Overview

This repository includes several Jupyter Notebooks, each representing a different experiment in this comparative study. Key notebooks include:
* `are_u_being_sarcastic_LSTM.ipynb`
* `Glove_LSTM_512.ipynb`
* `Improved_SarcasmGlove(BiLSTM).ipynb`
* `saracsm_eda_bidirectional_cnn_logistic_deployment.ipynb`
* `sarcasm_detection_with_glove_word2vec_83_accuracy.ipynb`
* ...and several others exploring different model combinations.

## Tools and Libraries

* **Python**
* **TensorFlow / Keras**
* **Hugging Face Transformers**
* **NLTK & Scikit-learn**
* **Pandas & NumPy**
* **Jupyter Notebook**