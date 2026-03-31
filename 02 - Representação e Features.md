# 📘 Representação de Texto e Extração de Características (Features)

---

## 🎯 Objetivo

Compreender como textos são transformados em representações numéricas que podem ser utilizadas por algoritmos computacionais.

---

## 🧠 Introdução

Computadores não entendem texto diretamente — eles trabalham com números.

Por isso, é necessário transformar:

    Texto → Vetores Numéricos (Features)

---

## 🔍 O que são Features?

Features são características extraídas do texto que representam informações relevantes.

Exemplo:

    "Eu gosto de estudar IA"

Possíveis features:

- Frequência de palavras
- Presença de termos
- N-grams
- Representações semânticas

---

## 📊 Tipos de Features

- Frequência (quantas vezes aparece)
- Binário (aparece ou não)
- N-grams (sequência de palavras)
- Embeddings (representação semântica)

---

## 🔧 Exemplo: extração simples de features

    texto = "eu gosto de machine learning"

    palavras = texto.split()
    features = {}

    for palavra in palavras:
        features[palavra] = palavras.count(palavra)

    print(features)

### ✅ Output esperado

    {'eu': 1, 'gosto': 1, 'de': 1, 'machine': 1, 'learning': 1}

---

## 📦 Bag of Words (BoW)

Representa o texto pela contagem de palavras, ignorando ordem e contexto.

    from sklearn.feature_extraction.text import CountVectorizer

    corpus = [
        "eu gosto de pln",
        "pln é muito interessante"
    ]

    vectorizer = CountVectorizer()
    X = vectorizer.fit_transform(corpus)

    print(vectorizer.get_feature_names_out())
    print(X.toarray())

### ✅ Output esperado

    ['de' 'eu' 'gosto' 'interessante' 'muito' 'pln']
    [[1 1 1 0 0 1]
     [0 0 0 1 1 1]]

---

## 📈 TF-IDF

Ajusta a importância das palavras com base na frequência nos documentos.

    from sklearn.feature_extraction.text import TfidfVectorizer

    corpus = [
        "eu gosto de pln",
        "pln é muito interessante"
    ]

    vectorizer = TfidfVectorizer()
    X = vectorizer.fit_transform(corpus)

    print(X.toarray())

### ✅ Output esperado (valores aproximados)

    [[0.57 0.57 0.57 0.   0.   0.38]
     [0.   0.   0.   0.57 0.57 0.38]]

---

## 🔠 N-grams

Capturam sequências de palavras.

Exemplo:

- unigram: "machine"
- bigram: "machine learning"

    from sklearn.feature_extraction.text import CountVectorizer

    corpus = ["machine learning é poderoso"]

    vectorizer = CountVectorizer(ngram_range=(1,2))
    X = vectorizer.fit_transform(corpus)

    print(vectorizer.get_feature_names_out())

### ✅ Output esperado

    ['learning' 'machine' 'machine learning' 'é' 'é poderoso']

---

## 🧠 Word Embeddings

Representam palavras como vetores densos que capturam significado.

---

### 🔹 Word2Vec

    from gensim.models import Word2Vec

    sentences = [["eu", "gosto", "de", "pln"]]

    model = Word2Vec(sentences, vector_size=10, min_count=1)

    print(model.wv["pln"])

### ✅ Output esperado (exemplo)

    [ 0.012  -0.034  0.056  ... ]

👉 Vetor numérico que representa a palavra

---

### 🔹 BERT (introdução)

BERT considera o **contexto da palavra na frase**.

Exemplo:

    "banco" em frases diferentes terá vetores diferentes

👉 Diferente do Word2Vec, que gera um vetor fixo por palavra

---

## 🧠 Conceitos Importantes

---

### ⚠️ Sparsity (esparsidade)

- Matrizes com muitos zeros
- Muito comum em BoW e TF-IDF

Exemplo:

    [0, 0, 1, 0, 0, 0, 1]

---

### ⚠️ Alta dimensionalidade

- Muitas palavras → muitas colunas
- Pode dificultar aprendizado

---

### ⚠️ Perda de contexto

- BoW ignora ordem das palavras

Exemplo:

    "cachorro morde homem"
    "homem morde cachorro"

👉 Mesmo vetor em BoW → significados diferentes

---

## 📌 Comparação das técnicas

| Técnica    | Tipo        | Vantagem            | Desvantagem          |
|------------|------------|---------------------|----------------------|
| BoW        | Simples     | Fácil implementação | Perde contexto       |
| TF-IDF     | Estatístico | Melhor relevância   | Ainda ignora contexto|
| Embeddings | Semântico   | Captura significado | Mais complexo        |
