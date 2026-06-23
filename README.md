# European-Climate-Narratives-in-Parliamentary-Corpora
Multilingual topic modelling and semantic analysis of European parliamentary climate debates (1990–2025)
eu-climate-parliament-narratives/
│
├── data/
├── notebooks/
├── scripts/
├── outputs/
├── figures/
├── requirements.txt
├── README.md
└── LICENSE
pandas
numpy
gensim
spacy
pyLDAvis
matplotlib
seaborn
networkx
sentence-transformers
scikit-learn
from gensim import corpora, models

dictionary = corpora.Dictionary(texts)

corpus = [dictionary.doc2bow(text)
          for text in texts]

lda = models.LdaModel(
    corpus=corpus,
    id2word=dictionary,
    num_topics=20,
    passes=20
)



