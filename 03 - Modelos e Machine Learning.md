# 📘 Modelos e Machine Learning

---

## 🎯 Objetivo

Compreender como algoritmos aprendem padrões a partir de dados e como são utilizados para realizar previsões.

---

## 🧠 O que é Machine Learning?

Machine Learning (ML) é uma área da Inteligência Artificial que permite que sistemas aprendam a partir de dados.

    Dados → Modelo → Aprendizado → Previsão

👉 O modelo aprende padrões e usa esses padrões para tomar decisões.

---

## 📊 Tarefas de Aprendizagem

---

### 🔹 Classificação

- Saída: categoria
- Exemplo: positivo ou negativo

    from sklearn.naive_bayes import MultinomialNB

    X = [[1,0],[0,1]]
    y = [0,1]

    modelo = MultinomialNB()
    modelo.fit(X,y)

    print(modelo.predict([[1,0]]))

### ✅ Output esperado

    [0]

---

### 🔹 Regressão

- Saída: valor numérico

    from sklearn.linear_model import LinearRegression

    X = [[1], [2], [3]]
    y = [2, 4, 6]

    modelo = LinearRegression()
    modelo.fit(X, y)

    print(modelo.predict([[4]]))

### ✅ Output esperado

    [8.]

---

### 🔹 Clustering

- Agrupa dados sem rótulo

    from sklearn.cluster import KMeans

    X = [[1,2],[1,4],[10,2],[10,4]]

    modelo = KMeans(n_clusters=2)
    modelo.fit(X)

    print(modelo.labels_)

### ✅ Output esperado (aproximado)

    [0 0 1 1]

---

## 🤖 Modelos de Machine Learning

---

### 🔹 Naive Bayes

Modelo probabilístico baseado em probabilidade condicional.

    from sklearn.naive_bayes import MultinomialNB

    X = [[2,1],[1,2]]
    y = [0,1]

    modelo = MultinomialNB()
    modelo.fit(X,y)

    print(modelo.predict([[2,1]]))

### ✅ Output esperado

    [0]

---

### 🔹 Regressão Logística

Usada para classificação.

    from sklearn.linear_model import LogisticRegression

    X = [[1],[2],[3],[4]]
    y = [0,0,1,1]

    modelo = LogisticRegression()
    modelo.fit(X,y)

    print(modelo.predict([[2]]))

### ✅ Output esperado

    [0]

---

### 🔹 Árvore de Decisão

Modelo baseado em regras.

    from sklearn.tree import DecisionTreeClassifier

    X = [[0,0],[1,1]]
    y = [0,1]

    modelo = DecisionTreeClassifier()
    modelo.fit(X,y)

    print(modelo.predict([[1,1]]))

### ✅ Output esperado

    [1]

---

### 🔹 K-Means

Algoritmo de agrupamento.

    from sklearn.cluster import KMeans

    X = [[1,2],[1,4],[10,2],[10,4]]

    modelo = KMeans(n_clusters=2)
    modelo.fit(X)

    print(modelo.cluster_centers_)

### ✅ Output esperado (aproximado)

    [[1. 3.]
     [10. 3.]]

---

### 🔹 Redes Neurais (introdução)

Inspiradas no cérebro humano.

    from sklearn.neural_network import MLPClassifier

    X = [[0,0],[1,1]]
    y = [0,1]

    modelo = MLPClassifier(max_iter=1000)
    modelo.fit(X,y)

    print(modelo.predict([[1,1]]))

### ✅ Output esperado

    [1]

---

## 🧠 Conceitos Essenciais

---

### ⚠️ Viés Indutivo

São as suposições que o modelo faz para aprender.

Exemplo:

    Modelo linear assume relação linear

---

### ⚠️ Bias vs Variance

- Bias (viés): erro por simplificação
- Variance: erro por excesso de complexidade

---

### ⚠️ Overfitting

Modelo aprende demais os dados de treino.

    Treino: 100% acerto  
    Teste: baixo desempenho  

---

### ⚠️ Underfitting

Modelo não aprende o suficiente.

    Treino: baixo desempenho  
    Teste: baixo desempenho  

---

### ⚠️ Generalização

Capacidade do modelo funcionar bem com dados novos.

---