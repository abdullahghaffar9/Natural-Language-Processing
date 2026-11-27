# Natural Language Processing

A practical collection of Jupyter Notebook labs covering core natural-language processing concepts, from Python and data acquisition fundamentals to language models and text classification.

The notebooks demonstrate each topic through explanatory exercises, runnable code, and small datasets. This repository documents the completed NLP practical work in a step-by-step progression.

## What Has Been Completed

| Lab | Topic | Key Work |
|---|---|---|
| [Lab 01](Lab01_Python_Essentials/) | Python essentials for NLP | String normalization, comprehensions, lambda expressions, sorting, `Counter`, JSON, UTF-8, and file handling |
| [Lab 02](Lab02_Data_Acquisition/) | Data acquisition | PDF and DOCX extraction, public JSON APIs, BeautifulSoup HTML parsing, and structured web scraping |
| [Lab 03](Lab03_Regex_Tokenization/) | Regex and tokenization | Pattern extraction, NLTK and spaCy tokenization, sentence segmentation, and trained versus blank pipelines |
| [Lab 04](Lab04_Text_Normalization/) | Text cleaning and edit distance | Case and punctuation normalization, stop words, stemming, lemmatization, and dynamic-programming Levenshtein distance |
| [Lab 05](Lab05_Ngram_Models/) | N-gram language models | MLE bigram and trigram models, Laplace and Lidstone smoothing, Kneser-Ney, and Witten-Bell smoothing |
| [Lab 06](Lab06_Text_Classification/) | Text classification | Bag-of-words and TF-IDF features, Naive Bayes, Logistic Regression, evaluation metrics, and scikit-learn pipelines |

## Technologies and Libraries

- Python 3
- Jupyter Notebook
- Pandas and NumPy
- NLTK
- spaCy
- scikit-learn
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
datasets/
```

The `datasets/` directory contains supporting text, CSV, and JSON files used across the labs.

## Getting Started

Clone the repository and create a virtual environment:

```bash
git clone https://github.com/abdullahghaffar9/Natural-Language-Processing.git
cd Natural-Language-Processing

python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install jupyter numpy pandas nltk spacy scikit-learn requests beautifulsoup4 PyPDF2 python-docx
```

On Windows, activate the environment with:

```bash
.venv\Scripts\activate
```

Download the spaCy English model and any required NLTK resources as indicated by the notebooks:

```bash
python -m spacy download en_core_web_sm
python -m nltk.downloader punkt stopwords punkt_tab
```

Start Jupyter and open a lab notebook:

```bash
jupyter notebook
```

Some acquisition exercises use external websites or public API responses. Network access may be required, and those external sources can change over time.

## Learning Outcomes

- Prepare and manipulate text data in Python
- Extract text and structured content from PDFs, DOCX files, APIs, and web pages
- Use regular expressions, tokenization, and sentence segmentation
- Clean and normalize text with stemming and lemmatization
- Calculate edit distance and compare n-gram smoothing techniques
- Convert text into numerical features and train text classifiers