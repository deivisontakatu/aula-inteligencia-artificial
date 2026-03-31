# 📘 Fundamentos de Processamento de Linguagem Natural (PLN)

---

## 🎯 Objetivo

Compreender como a linguagem humana é estruturada e processada por computadores, desde o tratamento básico do texto até a interpretação de significado.

---

## 🧠 O que é PLN?

O **Processamento de Linguagem Natural (PLN)** é uma área da Inteligência Artificial que permite que computadores compreendam, interpretem e manipulem linguagem humana.

Ele combina:

- Linguística
- Ciência da Computação
- Estatística

---

## 🧾 Processamento de Texto

Antes de analisar qualquer texto, é necessário prepará-lo.

### 📌 Etapas principais

1. Limpeza
2. Tokenização
3. Remoção de stopwords
4. Normalização

---

## 🔧 Exemplo: limpeza de texto

    import re

    texto = "Olá!!! Isso é um exemplo, com números 123 e símbolos #@$."

    texto_limpo = re.sub(r'[^a-zA-Z\s]', '', texto)
    print(texto_limpo)

### ✅ Output esperado

    Ol Isso  um exemplo com nmeros  e smbolos 

---

## 🔹 Tokenização

A **tokenização** divide o texto em pequenas unidades chamadas **tokens**.

    from nltk.tokenize import word_tokenize

    texto = "Eu gosto de aprender PLN"
    tokens = word_tokenize(texto)

    print(tokens)

### ✅ Output esperado

    ['Eu', 'gosto', 'de', 'aprender', 'PLN']

---

## 🔹 Stopwords

São palavras muito comuns que não agregam significado relevante.

Exemplos:

- de
- a
- o
- e

    from nltk.corpus import stopwords

    stop_words = set(stopwords.words('portuguese'))

    tokens = ["eu", "gosto", "de", "pln"]
    tokens_filtrados = [w for w in tokens if w not in stop_words]

    print(tokens_filtrados)

### ✅ Output esperado

    ['gosto', 'pln']

---

## 🔹 Lematização vs Stemização

### 📌 Stemização
Remove partes da palavra:

- correndo → corr

### 📌 Lematização
Transforma na forma base correta:

- correndo → correr

    from nltk.stem import RSLPStemmer

    stemmer = RSLPStemmer()
    print(stemmer.stem("correndo"))

### ✅ Output esperado

    corr

⚠️ **Cai em prova:**  
Lematização mantém significado → Stemização pode distorcer

---

## 📐 Gramáticas

Gramáticas definem regras de formação de frases.

### 🔹 Gramática Livre de Contexto

    S → NP VP  
    NP → Det N  
    VP → V NP  

---

## ⚠️ Ambiguidade Sintática

Uma frase pode ter mais de uma interpretação estrutural.

    "Eu vi o homem com o telescópio"

👉 Não sabemos quem está com o telescópio

---

## 🔍 Análise Sintática

Determina a estrutura da frase.

    "O gato comeu o peixe"

- Sujeito: O gato  
- Verbo: comeu  
- Objeto: o peixe  

---

## 🔧 Exemplo com spaCy

    import spacy

    nlp = spacy.load("pt_core_news_sm")
    doc = nlp("O gato comeu o peixe")

    for token in doc:
        print(token.text, token.dep_)

### ✅ Output esperado (aproximado)

    O det
    gato nsubj
    comeu ROOT
    o det
    peixe obj

---

## 🧠 Interpretação Semântica

Relaciona palavras ao seu significado.

---

### ⚠️ Ambiguidade de palavras

    "banco"

Pode significar:

- instituição financeira
- assento

---

### 📌 Importância do contexto

    frases = [
        "Vou ao banco sacar dinheiro",
        "Sentei no banco da praça"
    ]

    for f in frases:
        print(f)

### ✅ Output

    Vou ao banco sacar dinheiro
    Sentei no banco da praça

👉 O significado depende do contexto

---