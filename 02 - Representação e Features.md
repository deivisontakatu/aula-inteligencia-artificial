# 📘 Representação de Texto e Extração de Características (Features)

---

## 🎯 Objetivo

Entender como dados textuais são transformados em estruturas numéricas que podem ser utilizadas por algoritmos de Machine Learning, incluindo técnicas de preparação de dados, extração de características e métodos probabilísticos aplicados ao PLN.

---

## 📚 Conceitos-chave

* Extração de características (features)
* Representação de texto
* Vetorização
* Bag of Words
* TF-IDF
* Word Embeddings
* Métodos probabilísticos
* Preparação de dados
* Normalização
* Tokenização
* Frequência de termos

---

## 🧠 Introdução

Computadores não entendem texto diretamente — eles trabalham com números.

Portanto, uma das etapas mais importantes do PLN é:

```text
Texto → Representação Numérica (Features)
```

---

## 🔍 Extração de Características (Features)

Features são atributos extraídos dos dados que representam informações relevantes.

Exemplo:

Texto:

```text
"Eu gosto de estudar IA"
```

Possíveis features:

* Frequência de palavras
* Presença de termos específicos
* Tamanho da frase
* Polaridade (sentimento)

---

## 📊 Tipos de Features

* Frequência de termos
* Frequência relativa
* Presença/ausência (binário)
* N-grams (sequências de palavras)
* Embeddings

---

## 🔧 Exemplo: extração simples

```python id="f1"
texto = "eu gosto de machine learning"

palavras = texto.split()
features = {}

for palavra in palavras:
    features[palavra] = palavras.count(palavra)

print(features)
```

---

## 🧾 Representação de Texto

Transformar texto em números é chamado de **vetorização**.

Principais técnicas:

* Bag of Words
* TF-IDF
* Word Embeddings

---

## 📦 Bag of Words (BoW)

Representa o texto pela contagem de palavras.

```python id="f2"
from sklearn.feature_extraction.text import CountVectorizer

corpus = [
    "eu gosto de PLN",
    "PLN é muito interessante"
]

vectorizer = CountVectorizer()
X = vectorizer.fit_transform(corpus)

print(vectorizer.get_feature_names_out())
print(X.toarray())
```

---

## 📈 TF-IDF (Term Frequency - Inverse Document Frequency)

Dá mais peso para palavras importantes.

```python id="f3"
from sklearn.feature_extraction.text import TfidfVectorizer

vectorizer = TfidfVectorizer()
X = vectorizer.fit_transform(corpus)

print(X.toarray())
```

---

## 🔠 N-grams

Capturam sequências de palavras.

Exemplo:

* "machine learning"
* "deep learning"

```python id="f4"
vectorizer = CountVectorizer(ngram_range=(1,2))
X = vectorizer.fit_transform(corpus)

print(vectorizer.get_feature_names_out())
```

---

## 🧠 Word Embeddings

Representam palavras como vetores densos.

Exemplos:

* Word2Vec
* GloVe
* BERT

```python id="f5"
from gensim.models import Word2Vec

sentences = [["eu", "gosto", "de", "pln"]]

model = Word2Vec(sentences, vector_size=50, min_count=1)

print(model.wv["pln"])
```

---

## ⚙️ Preparação de Dados

Antes da modelagem, é necessário preparar os dados.

Etapas:

1. Limpeza
2. Tokenização
3. Remoção de stopwords
4. Normalização
5. Vetorização

---

## 🔧 Exemplo completo de preparação

```python id="f6"
import re
from nltk.tokenize import word_tokenize

texto = "PLN é incrível!!! 2024"

texto = texto.lower()
texto = re.sub(r'[^a-zA-Z\s]', '', texto)

tokens = word_tokenize(texto)

print(tokens)
```

---

## 📊 Métodos Probabilísticos

Baseados em probabilidade para modelar linguagem.

Exemplo clássico:

* Naive Bayes

---

## 🧪 Probabilidade em NLP

Probabilidade de uma palavra aparecer:

```text
P(palavra | contexto)
```

---

## 🔧 Exemplo: Naive Bayes

```python id="f7"
from sklearn.naive_bayes import MultinomialNB
from sklearn.feature_extraction.text import CountVectorizer

textos = ["eu amo isso", "eu odeio isso"]
labels = [1, 0]

vectorizer = CountVectorizer()
X = vectorizer.fit_transform(textos)

modelo = MultinomialNB()
modelo.fit(X, labels)

print(modelo.predict(X))
```

---

## 🔗 Pipeline completo

```text
Texto → Limpeza → Tokens → Features → Modelo
```

---

## 🧠 Comparação das técnicas

| Técnica    | Tipo        | Vantagem            | Desvantagem    |
| ---------- | ----------- | ------------------- | -------------- |
| BoW        | Simples     | Fácil implementação | Perde contexto |
| TF-IDF     | Estatístico | Melhor relevância   | Ainda simples  |
| Embeddings | Semântico   | Captura significado | Mais complexo  |

---

## 🔧 Ferramentas relacionadas

* NLTK
* spaCy
* Scikit-learn
* Gensim
* HuggingFace

---

## 🧪 Exemplo prático completo

### Problema:

Classificar textos

```python id="f8"
from sklearn.model_selection import train_test_split

textos = ["eu amo IA", "eu odeio bugs"]
labels = [1, 0]

vectorizer = CountVectorizer()
X = vectorizer.fit_transform(textos)

X_train, X_test, y_train, y_test = train_test_split(X, labels)

modelo = MultinomialNB()
modelo.fit(X_train, y_train)

print(modelo.score(X_test, y_test))
```

---

## 📈 Métricas

* Acurácia
* Precisão
* Recall
* F1-score

---

## 📌 Resumo

* Texto precisa virar número
* Features representam informação
* Preparação de dados é essencial
* Métodos probabilísticos ajudam na previsão

---

## 🚀 Próximos passos

* Estudar embeddings avançados
* Trabalhar com datasets reais
* Usar modelos pré-treinados (BERT)

---

## 📎 Observações

* Dados ruins = modelo ruim
* Features bem feitas = melhor desempenho

---