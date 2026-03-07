# SMS Spam/Ham: NLP Preprocessing & EDA

This repository contains a comprehensive Natural Language Processing (NLP) notebook focused on cleaning, processing, and analyzing an SMS Spam/Ham dataset. It demonstrates a foundational text-mining workflow, taking raw text data, running it through a deterministic pipeline, and extracting statistical features.

## Project Highlights

* **Modular Pre-processing Pipeline:** Built a customizable text-processing pipeline using NLTK (tokenization, lowercasing, punctuation/digit removal, lemmatization, stemming, and stopword removal).
* **Exploratory Data Analysis (EDA):** Analyzed the dataset to calculate Document Frequency (DF) and Relative Document Frequency (RDF) across different classes (Spam vs. Ham).
* **Domain-Specific Feature Engineering:** Implemented logic to mathematically identify and remove domain-specific stopwords to reduce noise in the dataset.
* **Vocabulary Tracking:** Logged and visualized the impact of each preprocessing step on the overall vocabulary size reduction.

## Tech Stack
* **Language:** Python
* **NLP & Data Handling:** NLTK, HuggingFace `datasets`
* **Visualization:** Matplotlib

## Repository Structure

* **`pre_processing_spam_ham_detection.ipynb`**: The main Jupyter Notebook containing all the pipeline logic, EDA, and feature extraction.
* **`sherlock_holmes.txt`**: A sample input text file used to deterministically test the NLTK pipeline.
* **`sherlock_preprocessed.txt`**: The output result of running the NLTK pipeline on the Sherlock Holmes sample.
* **`vocabulary_sizes.txt`**: Output log tracking the reduction of unique tokens at each step of the pipeline.
* **`domain_stopwords.txt`**: Output file listing the top domain-specific stopwords identified using RDF scoring.
* **`only_spam.txt`**: Output file containing the top 10 frequent tokens unique to SPAM messages.
* **`only_ham.txt`**: Output file containing the top 10 frequent tokens unique to HAM messages.
* **`spam_ham.txt`**: Output file containing the top 10 frequent tokens shared across both classes.