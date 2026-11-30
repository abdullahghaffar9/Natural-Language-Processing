# Natural Language Processing

A practical collection of Jupyter Notebook labs covering core natural-language processing concepts, from Python and data acquisition fundamentals to language models, text classification, and word embeddings.

The notebooks demonstrate each topic through explanatory exercises, runnable code, and small datasets. This repository documents the completed NLP practical work in a step-by-step progression.

## What Has Been Completed

| Lab | Topic | Key Work |
|---|---|---|
| [Lab 01](Lab01_Python_Essentials/) | Python essentials for NLP | String normalization, comprehensions, lambda expressions, sorting, `Counter`, JSON, UTF-8, and file handling |
| [Lab 02](Lab02_Data_Acquisition/) | Data acquisition | PDF and DOCX extraction, public JSON APIs, BeautifulSoup HTML parsing, and structured web scraping |
| [Lab 03](Lab03_Regex_Tokenization/) | Regex and tokenization | Pattern extraction, NLTK and spaCy tokenization, sentence segmentation, and trained versus blank pipelines |
| [Lab 04](Lab04_Text_Normalization/) | Text cleaning and edit distance | Case and punctuation normalization, stop words, stemming, lemmatization, and dynamic-programming Levenshtein distance |
| [Lab 05](Lab05_Ngram_Models/) | N-gram language models | MLE bigram and trigram models, Laplace and Lidstone smoothing, Kneser-Ney, and Witten-Bell smoothing |
| [Lab 06](Lab06_Text_Classification/FA23-BAI-059_Lab06.ipynb) | Text classification | SMS spam detection with text cleaning, bag-of-words and TF-IDF, Naive Bayes, Logistic Regression, evaluation metrics, class imbalance, and scikit-learn pipelines |
| [Lab 09](Lab09_Vector_Semantics/FA23-BAI-059_Lab09.ipynb) | Vector semantics and word embeddings | Cosine similarity, co-occurrence and PPMI vectors, pretrained Word2Vec, word analogies, spaCy similarity, and training a custom Word2Vec model |

The Lab 06 folder also keeps an earlier introductory notebook, [Lab06_Naive_Bayes_Logistic_Regression.ipynb](Lab06_Text_Classification/Lab06_Naive_Bayes_Logistic_Regression.ipynb), based on a small movie review dataset.

## Technologies and Libraries

- Python 3
- Jupyter Notebook
- Pandas and NumPy
- NLTK
- spaCy
- scikit-learn
- gensim
- Matplotlib and Seaborn
- SciPy and joblib
- Requests
- BeautifulSoup
- PyPDF2
- python-docx

## Repository Structure

```text
Lab01_Python_Essentials/
Lab02_Data_Acquisition/
Lab03_Regex_Tokenization/
Lab04_Text_Normalization/
Lab05_Ngram_Models/
Lab06_Text_Classification/
Lab09_Vector_Semantics/
datasets/
```

The `datasets/` directory contains supporting text, CSV, and JSON files used across the labs. `datasets/spam.csv` is the [SMS Spam Collection Dataset](https://www.kaggle.com/datasets/uciml/sms-spam-collection-dataset) used in Lab 06.

## Getting Started

Clone the repository and create a virtual environment:

```bash
git clone https://github.com/abdullahghaffar9/Natural-Language-Processing.git
cd Natural-Language-Processing

python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install jupyter numpy pandas nltk spacy scikit-learn scipy joblib matplotlib seaborn gensim requests beautifulsoup4 PyPDF2 python-docx
```

On Windows, activate the environment with:

```bash
.venv\Scripts\activate
```

Download the spaCy English models and any required NLTK resources as indicated by the notebooks:

```bash
python -m spacy download en_core_web_sm
python -m spacy download en_core_web_md
python -m nltk.downloader punkt stopwords punkt_tab brown
```

Start Jupyter and open a lab notebook:

```bash
jupyter notebook
```

Lab 09 downloads the pretrained `word2vec-google-news-300` vectors (about 1.6 GB) through `gensim.downloader` on its first run and needs several gigabytes of free memory.

Some acquisition exercises use external websites or public API responses. Network access may be required, and those external sources can change over time.

## Learning Outcomes

- Prepare and manipulate text data in Python
- Extract text and structured content from PDFs, DOCX files, APIs, and web pages
- Use regular expressions, tokenization, and sentence segmentation
- Clean and normalize text with stemming and lemmatization
- Calculate edit distance and compare n-gram smoothing techniques
- Convert text into numerical features and train text classifiers
- Measure semantic similarity with count-based and neural word embeddings