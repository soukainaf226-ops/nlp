# NLP Tutorials – Extraction, Preprocessing \& Features (data.gov.ma)

Projet pédagogique original en 3 notebooks Jupyter.

**Source de données obligatoire :** [Portail Open Data du Maroc – data.gov.ma](https://data.gov.ma)

Jeu principal utilisé :

* Liste des établissements scolaires publics (noms, adresses, villes, régions…)

## Structure

1. ```
nlp-data-gov-ma/

nlp-data-gov-ma/

nlp-data-gov-ma/
├── README.md
├── requirements.txt
├── data/                  # données téléchargées automatiquement
└── notebooks/
    ├── Tuto\_01\_data\_extraction.ipynb
    ├── Tuto\_02\_text\_preprocessing\_eda.ipynb
    └── Tuto\_03\_text\_to\_features.ipynb

```

## Installation

```bash
pip install -r requirements.txt
python -m nltk.downloader punkt stopwords wordnet averaged\\\\\\\_perceptron\\\\\\\_tagger
```

## Lancement

```bash
jupyter notebook notebooks/
```

## Contenu

1. **Tuto\_01\_data\_extraction** – Chargement depuis data.gov.ma, PDF, Word, JSON, HTML, regex, scraping
2. **Tuto\_02\_text\_preprocessing\_eda** – Nettoyage, tokenisation, stemming, lemmatisation, EDA
3. **Tuto\_03\_text\_to\_features** – One-hot, CountVectorizer, N-grams, TF-IDF, Hashing, Word2Vec

Code 100 % original. Aucun extrait du livre *Natural Language Processing Recipes* n’a été copié.

