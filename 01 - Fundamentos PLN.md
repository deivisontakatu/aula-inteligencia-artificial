# 📘 Fundamentos de Processamento de Linguagem Natural (PLN)

---

## 🎯 Objetivo

Entender como textos e linguagem humana são representados, processados e interpretados por sistemas computacionais, desde a estrutura básica até a análise semântica.

---

## 📚 Conceitos-chave

* Processamento de Linguagem Natural (PLN)
* Aplicações de PLN
* Processamento de texto
* Gramáticas
* Análise sintática
* Interpretação semântica
* Tokens
* Corpus
* Stopwords
* Lematização
* Stemização

---

## 🧠 Introdução ao PLN

O **Processamento de Linguagem Natural (PLN)** é uma área da Inteligência Artificial que permite que computadores compreendam, interpretem e manipulem linguagem humana.

Ele combina conceitos de:

* Linguística
* Ciência da Computação
* Estatística
* Machine Learning

---

## 📌 Aplicações de PLN

Algumas aplicações comuns incluem:

* Chatbots (ex: atendimento automático)
* Tradutores automáticos
* Corretores ortográficos
* Assistentes virtuais
* Análise de sentimentos
* Sistemas de recomendação
* Busca inteligente (Google)

---

## 🧾 Processamento de Texto

Antes de qualquer análise, o texto precisa ser preparado.

### Etapas principais:

1. Limpeza
2. Tokenização
3. Remoção de stopwords
4. Normalização
5. Vetorização

---

## 🔧 Exemplo prático: limpeza de texto

```python
import re

texto = "Olá!!! Isso é um exemplo, com números 123 e símbolos #@$."

texto_limpo = re.sub(r'[^a-zA-Z\s]', '', texto)
print(texto_limpo)
```

---

## 🔹 Tokenização

Divide o texto em unidades menores chamadas **tokens**.

```python
from nltk.tokenize import word_tokenize

texto = "Eu gosto de aprender PLN"
tokens = word_tokenize(texto)

print(tokens)
```

---

## 🔹 Stopwords

Palavras comuns que não agregam muito significado.

Exemplos:

* de
* a
* o
* e

```python
from nltk.corpus import stopwords

stop_words = set(stopwords.words('portuguese'))

tokens_filtrados = [w for w in tokens if w not in stop_words]
print(tokens_filtrados)
```

---

## 🔹 Lematização vs Stemização

### Stemização

Remove sufixos:

* correndo → corr

### Lematização

Transforma na forma base:

* correndo → correr

```python
from nltk.stem import RSLPStemmer

stemmer = RSLPStemmer()
print(stemmer.stem("correndo"))
```

---

## 📐 Gramáticas

Gramáticas definem como palavras podem ser organizadas.

Tipos:

* Gramática formal
* Gramática livre de contexto

Exemplo:

```
S → NP VP  
NP → Det N  
VP → V NP  
```

---

## 🔍 Análise Sintática

Determina a estrutura da frase.

Exemplo:

```
"O gato comeu o peixe"
```

Estrutura:

* Sujeito: O gato
* Verbo: comeu
* Objeto: o peixe

---

## 🔧 Exemplo com spaCy

```python
import spacy

nlp = spacy.load("pt_core_news_sm")
doc = nlp("O gato comeu o peixe")

for token in doc:
    print(token.text, token.dep_)
```

---

## 🧠 Interpretação Semântica

Relaciona o significado das palavras.

Exemplo:

* "banco" pode ser:

  * instituição financeira
  * assento

O contexto define o significado.

---

## 📊 Representação de Texto

Transformar texto em números:

* Bag of Words
* TF-IDF
* Word Embeddings

---

## 🔧 Exemplo: Bag of Words

```python
from sklearn.feature_extraction.text import CountVectorizer

corpus = [
    "eu gosto de PLN",
    "PLN é interessante"
]

vectorizer = CountVectorizer()
X = vectorizer.fit_transform(corpus)

print(vectorizer.get_feature_names_out())
print(X.toarray())
```

---

## 🔧 Exemplo: TF-IDF

```python
from sklearn.feature_extraction.text import TfidfVectorizer

vectorizer = TfidfVectorizer()
X = vectorizer.fit_transform(corpus)

print(X.toarray())
```

---

## 📌 Pipeline completo de PLN

1. Coleta de dados
2. Limpeza
3. Tokenização
4. Remoção de stopwords
5. Vetorização
6. Modelagem

---

## 💻 Exemplo completo

```python
import nltk
from sklearn.feature_extraction.text import TfidfVectorizer

texto = ["Eu amo machine learning", "PLN é incrível"]

tokens = [nltk.word_tokenize(t) for t in texto]

vectorizer = TfidfVectorizer()
X = vectorizer.fit_transform(texto)

print(X.toarray())
```

---

## 🔧 Ferramentas relacionadas

* NLTK
* spaCy
* Scikit-learn
* Transformers (HuggingFace)

---

## 🧪 Exemplo prático completo

### Problema:

Classificar sentimentos de frases

```python
from sklearn.model_selection import train_test_split
from sklearn.naive_bayes import MultinomialNB
from sklearn.feature_extraction.text import CountVectorizer

textos = ["eu amo isso", "eu odeio isso"]
labels = [1, 0]

vectorizer = CountVectorizer()
X = vectorizer.fit_transform(textos)

X_train, X_test, y_train, y_test = train_test_split(X, labels)

modelo = MultinomialNB()
modelo.fit(X_train, y_train)

print(modelo.predict(X_test))
```

---

## 📈 Métricas de avaliação

* Acurácia
* Precisão
* Recall
* F1-score

---

## 📌 Resumo

O PLN permite:

* Transformar linguagem em dados
* Analisar estrutura e significado
* Criar sistemas inteligentes

---

## 🚀 Próximos passos

* Aprender embeddings (Word2Vec, BERT)
* Trabalhar com datasets reais
* Criar chatbots
* Implementar APIs de NLP

---

## 📎 Observações finais

* PLN depende muito de contexto
* Dados de qualidade são essenciais
* Pré-processamento é crítico

---