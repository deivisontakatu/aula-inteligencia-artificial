# 📘 Modelagem, Algoritmos e Avaliação em Machine Learning

---

## 🎯 Objetivo

Compreender os principais algoritmos de aprendizagem de máquina, as linguagens utilizadas no desenvolvimento de modelos e como avaliar corretamente os resultados obtidos.

---

## 📚 Conceitos-chave

* Algoritmos de Machine Learning
* Linguagens de programação para ML
* Treinamento de modelos
* Teste e validação
* Métricas de avaliação
* Overfitting e Underfitting
* Generalização

---

## 🧠 Introdução

Após preparar os dados, o próximo passo é aplicar algoritmos para aprender padrões e gerar previsões.

```text id="pipe1"
Dados → Algoritmo → Modelo → Avaliação → Resultado
```

---

# 🤖 Algoritmos de Aprendizagem de Máquina

---

## 📌 O que são?

Algoritmos são métodos que permitem ao computador aprender padrões a partir dos dados.

---

## 📊 Principais tipos de algoritmos

### 🔹 Regressão

* Prever valores numéricos

```python id="alg1"
from sklearn.linear_model import LinearRegression

X = [[1], [2], [3]]
y = [2, 4, 6]

modelo = LinearRegression()
modelo.fit(X, y)

print(modelo.predict([[5]]))
```

---

### 🔹 Classificação

* Prever categorias

```python id="alg2"
from sklearn.tree import DecisionTreeClassifier

X = [[0,0],[1,1]]
y = [0,1]

modelo = DecisionTreeClassifier()
modelo.fit(X,y)

print(modelo.predict([[1,1]]))
```

---

### 🔹 Clustering

* Agrupar dados

```python id="alg3"
from sklearn.cluster import KMeans

X = [[1,2],[1,4],[10,2],[10,4]]

modelo = KMeans(n_clusters=2)
modelo.fit(X)

print(modelo.labels_)
```

---

### 🔹 Redes Neurais

* Modelos mais complexos

```python id="alg4"
from sklearn.neural_network import MLPClassifier

X = [[0,0],[1,1]]
y = [0,1]

modelo = MLPClassifier()
modelo.fit(X,y)

print(modelo.predict([[1,1]]))
```

---

## 🧠 Comparação

| Algoritmo      | Tipo          | Uso principal       |
| -------------- | ------------- | ------------------- |
| Regressão      | Preditivo     | Valores numéricos   |
| Árvore decisão | Classificação | Decisões simples    |
| K-Means        | Descritivo    | Agrupamento         |
| Redes neurais  | Avançado      | Problemas complexos |

---

# 💻 Linguagens de Programação para ML

---

## 📌 Principais linguagens

### 🔹 Python (mais usada)

* Simples
* Grande quantidade de bibliotecas

---

### 🔹 R

* Estatística
* Análise de dados

---

### 🔹 Java

* Sistemas corporativos

---

## 🔧 Principais bibliotecas Python

* Scikit-learn
* TensorFlow
* PyTorch
* Keras
* Pandas
* NumPy

---

## 🔧 Exemplo completo em Python

```python id="lang1"
import pandas as pd
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LogisticRegression

# Dados simples
dados = pd.DataFrame({
    "idade": [20, 25, 30, 35],
    "compra": [0, 0, 1, 1]
})

X = dados[["idade"]]
y = dados["compra"]

X_train, X_test, y_train, y_test = train_test_split(X, y)

modelo = LogisticRegression()
modelo.fit(X_train, y_train)

print(modelo.predict(X_test))
```

---

# 📈 Medidas de Avaliação

---

## 📌 Por que avaliar?

Para verificar se o modelo está funcionando corretamente.

---

## 📊 Principais métricas

### 🔹 Acurácia

Proporção de acertos

```python id="met1"
from sklearn.metrics import accuracy_score

y_true = [1,0,1]
y_pred = [1,0,0]

print(accuracy_score(y_true, y_pred))
```

---

### 🔹 Precisão

```python id="met2"
from sklearn.metrics import precision_score

print(precision_score(y_true, y_pred))
```

---

### 🔹 Recall

```python id="met3"
from sklearn.metrics import recall_score

print(recall_score(y_true, y_pred))
```

---

### 🔹 F1-score

```python id="met4"
from sklearn.metrics import f1_score

print(f1_score(y_true, y_pred))
```

---

## 📊 Matriz de confusão

```python id="met5"
from sklearn.metrics import confusion_matrix

print(confusion_matrix(y_true, y_pred))
```

---

## 🧠 Interpretação

* Acurácia alta → modelo acerta muito
* Precisão alta → poucos falsos positivos
* Recall alto → poucos falsos negativos

---

# ⚠️ Overfitting vs Underfitting

---

## 📌 Overfitting

Modelo aprende demais os dados de treino

## 📌 Underfitting

Modelo não aprende o suficiente

---

## 🔍 Representação

```text id="fit1"
Underfitting → Ideal → Overfitting
```

---

# 🔗 Pipeline completo

---

```text id="pipe2"
Dados → Algoritmo → Treino → Teste → Avaliação → Deploy
```

---

# 🔧 Exemplo completo

```python id="full2"
from sklearn.model_selection import train_test_split
from sklearn.tree import DecisionTreeClassifier
from sklearn.metrics import accuracy_score

X = [[1],[2],[3],[4]]
y = [0,0,1,1]

X_train, X_test, y_train, y_test = train_test_split(X,y)

modelo = DecisionTreeClassifier()
modelo.fit(X_train, y_train)

pred = modelo.predict(X_test)

print("Acurácia:", accuracy_score(y_test, pred))
```

---

# 📌 Aplicação prática (analogia SCADA)

Assim como em sistemas industriais:

* Sensores → dados
* SCADA → processamento
* ML → análise inteligente

```text id="scada1"
Dados industriais → ML → Previsão → Decisão
```

---

# 🔧 Ferramentas relacionadas

* Jupyter Notebook
* Google Colab
* VS Code
* Anaconda

---

# 📌 Resumo

* Algoritmos aprendem padrões
* Python é a principal linguagem
* Avaliação é essencial
* Modelos precisam generalizar

---

# 🚀 Próximos passos

* Ajuste de hiperparâmetros
* Validação cruzada
* Deploy de modelos

---

# 📎 Observações

* Bons dados são essenciais
* Métrica correta depende do problema
* Testes devem ser confiáveis

---
