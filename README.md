# Natural Language Processing

Lab work for the Natural Language Processing course in the BS Artificial Intelligence programme at COMSATS University Islamabad. The labs build up a classic NLP toolkit step by step: collecting and cleaning text, tokenisation, n-gram language models, text classification and word embeddings.

Every notebook is saved with its outputs, so results and plots are visible on GitHub without running anything.

## Results at a glance

**Lab 05: n-gram language models (bigram perplexity on a held-out test sentence, lower is better)**

| Method | Perplexity |
|---|---|
| Unsmoothed maximum likelihood | infinite (an unseen bigram gets probability 0) |
| Laplace (add-1) | 39.81 |
| Add-k (k = 0.5) | 29.53 |
| Kneser-Ney (interpolated) | 12.69 |
| Witten-Bell (interpolated) | **10.76** |

On a second held-out sentence in a different style (a product review, with movie reviews standing in as training text), Laplace gave 100.72 while NLTK's Kneser-Ney returned infinity, so the ranking of smoothing methods depends on the test text.

**Lab 06: SMS spam detection** ([SMS Spam Collection](https://www.kaggle.com/datasets/uciml/sms-spam-collection-dataset), 1,034 test messages after de-duplication and a stratified 80/20 split)

| Model | Features | Test accuracy |
|---|---|---|
| Multinomial Naive Bayes | Bag of words | **98.65%** |
| Logistic Regression | Bag of words | 98.07% |
| Logistic Regression | TF-IDF | 96.23% |
| Multinomial Naive Bayes | TF-IDF | 95.65% |
| TF-IDF + Logistic Regression pipeline, tuned with `GridSearchCV` | raw text | 97.97% (spam F1 0.9183, cross-validated F1 0.9355) |

**Lab 09: word embeddings**

| Experiment | Result |
|---|---|
| Pretrained Google News Word2Vec on the Google analogy test set | **74.01%** (14,307 of 19,330 questions) |
| Own Word2Vec on the Brown corpus (980,770 tokens, 100 dimensions): CBOW vs skip-gram, Spearman correlation with human WordSim-353 ratings | CBOW 0.26, **skip-gram 0.45** |
| Own skip-gram model vs pretrained model, agreement with human ratings on the same 273 word pairs | 0.44 vs **0.69** |

## Labs

| Lab | Topic | What is in it |
|---|---|---|
| [01](Lab01_Python_Essentials/) | Python for NLP | String normalisation, comprehensions, `Counter`, JSON, UTF-8 handling and encoding errors |
| [02](Lab02_Data_Acquisition/) | Data acquisition | Text from PDF and DOCX files, a public JSON API, HTML parsing and scraping with BeautifulSoup |
| [03](Lab03_Regex_Tokenization/) | Regex and tokenisation | Extracting order numbers, emails and phone numbers; NLTK vs spaCy tokenisation and sentence segmentation |
| [04](Lab04_Text_Normalization/) | Cleaning and edit distance | Normalisation, stop words in NLTK and spaCy, stemming vs lemmatisation, and Levenshtein distance written as a **dynamic-programming table from scratch**, used for spelling suggestions |
| [05](Lab05_Ngram_Models/) | N-gram language models | Maximum-likelihood bigram and trigram models, Laplace and add-k smoothing, Kneser-Ney and Witten-Bell (with NLTK's `nltk.lm`), perplexity comparison |
| [06](Lab06_Text_Classification/Lab06_Text_Classification.ipynb) | Text classification | Bag of words vs TF-IDF, vectoriser parameters, Naive Bayes vs Logistic Regression, a data-leakage demonstration, confusion matrices, class imbalance, a tuned and saved scikit-learn pipeline |
| [09](Lab09_Vector_Semantics/Lab09_Vector_Semantics.ipynb) | Vector semantics | Cosine similarity **from scratch** (checked against scikit-learn), word-word co-occurrence and PPMI matrices, pretrained Word2Vec, analogies and their failures, spaCy similarity, training and comparing my own Word2Vec models |

The Lab 06 folder also contains an earlier introductory notebook, [Lab06_Naive_Bayes_Logistic_Regression.ipynb](Lab06_Text_Classification/Lab06_Naive_Bayes_Logistic_Regression.ipynb). It demonstrates the API on a handful of movie reviews, so its accuracy numbers (on 4 to 9 test sentences) are not meaningful as results.

## What I took away

- **Smoothing changes everything for n-grams.** Without it a single unseen bigram makes a sentence impossible; Witten-Bell and Kneser-Ney beat simple add-k by a wide margin on held-out text.
- **Simple models are strong baselines.** On SMS spam, Naive Bayes on plain word counts beat every TF-IDF variant before tuning.
- **Leakage is subtle.** Fitting the vectoriser on test data changes the vocabulary and idf weights, so the honest pipeline fits on training data only.
- **Corpus size dominates embeddings.** A Word2Vec model trained in under a minute on one million words captures real structure, but a model trained on about 100 billion words agrees with human similarity judgements far better.
- **Embeddings inherit their data.** Analogy arithmetic recovers grammatical patterns well, but also exposes gender stereotypes learned from news text.

## Running the notebooks

```bash
git clone https://github.com/abdullahghaffar9/Natural-Language-Processing.git
cd Natural-Language-Processing
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install jupyter numpy pandas nltk spacy scikit-learn scipy joblib matplotlib seaborn gensim requests beautifulsoup4 PyPDF2 python-docx
python -m spacy download en_core_web_sm
python -m spacy download en_core_web_md
python -m nltk.downloader punkt punkt_tab stopwords brown
jupyter notebook
```

Lab 09 downloads the pretrained `word2vec-google-news-300` vectors (about 1.7 GB) on its first run and needs several gigabytes of memory. Lab 02 calls public websites and APIs, which can change over time.

## Repository structure

```text
Lab01_Python_Essentials/
Lab02_Data_Acquisition/
Lab03_Regex_Tokenization/
Lab04_Text_Normalization/
Lab05_Ngram_Models/
Lab06_Text_Classification/
Lab09_Vector_Semantics/
datasets/          text, CSV and JSON files used by the labs, including spam.csv for Lab 06
```
