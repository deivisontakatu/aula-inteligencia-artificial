# 📘 Fundamentos de Aprendizagem de Máquina (Machine Learning)

---

## 🎯 Objetivo

Compreender os conceitos fundamentais de Aprendizagem de Máquina, incluindo tipos de tarefas, aplicações, viés indutivo, modelos probabilísticos e redes neurais.

---

## 📚 Conceitos-chave

* Aprendizagem de máquina (Machine Learning)
* Tarefas de aprendizagem
* Aplicações de ML
* Viés indutivo
* Aprendizagem descritiva
* Aprendizagem preditiva
* Redes neurais
* Métodos probabilísticos
* Modelo
* Treinamento
* Generalização

---

## 🧠 O que é Aprendizagem de Máquina?

Aprendizagem de Máquina é uma área da Inteligência Artificial que permite que sistemas aprendam padrões a partir de dados.

```text id="ml1"
Dados → Modelo → Aprendizado → Previsão
```

---

## 📌 Definição formal

Um sistema aprende se melhora seu desempenho em uma tarefa com a experiência.

---

## 🔍 Exemplo simples

```python id="ml2"
from sklearn.linear_model import LinearRegression

X = [[1], [2], [3]]
y = [2, 4, 6]

modelo = LinearRegression()
modelo.fit(X, y)

print(modelo.predict([[4]]))
```

---

# 📊 Tarefas de Aprendizagem

---

## 📌 Principais tipos

### 1. Aprendizagem Supervisionada

* Dados com rótulos
* Ex: classificação, regressão

### 2. Aprendizagem Não Supervisionada

* Sem rótulos
* Ex: clustering

### 3. Aprendizagem por Reforço

* Baseada em recompensa

---

## 🔧 Exemplo: Classificação

```python id="ml3"
from sklearn.naive_bayes import MultinomialNB

X = [[1,0],[0,1]]
y = [0,1]

modelo = MultinomialNB()
modelo.fit(X,y)

print(modelo.predict([[1,0]]))
```

---

## 🔧 Exemplo: Clustering

```python id="ml4"
from sklearn.cluster import KMeans

X = [[1,2],[1,4],[10,2],[10,4]]

kmeans = KMeans(n_clusters=2)
kmeans.fit(X)

print(kmeans.labels_)
```

---

# 🌍 Aplicações de Machine Learning

---

## 📌 Exemplos

* Sistemas de recomendação (Netflix, Spotify)
* Detecção de fraude
* Reconhecimento de imagem
* Análise de sentimentos
* Previsão de vendas
* Diagnóstico médico

---

## 🧠 Exemplo prático

```python id="ml5"
from sklearn.tree import DecisionTreeClassifier

X = [[0,0],[1,1]]
y = [0,1]

modelo = DecisionTreeClassifier()
modelo.fit(X,y)

print(modelo.predict([[1,1]]))
```

---

# 🧠 Viés Indutivo

---

## 📌 O que é?

É o conjunto de suposições que o modelo faz para aprender.

---

## 🔍 Exemplo

Um modelo linear assume que:

```text id="ml6"
Os dados seguem uma relação linear
```

---

## ⚠️ Importância

* Define como o modelo generaliza
* Pode causar erro se estiver incorreto

---

# 📊 Aprendizagem Descritiva vs Preditiva

---

## 📌 Aprendizagem Descritiva

* Identifica padrões
* Ex: clustering

---

## 📌 Aprendizagem Preditiva

* Faz previsões
* Ex: classificação, regressão

---

## 🔄 Comparação

| Tipo       | Objetivo          | Exemplo   |
| ---------- | ----------------- | --------- |
| Descritiva | Entender dados    | K-Means   |
| Preditiva  | Prever resultados | Regressão |

---

# 🧠 Redes Neurais

---

## 📌 O que são?

Modelos inspirados no cérebro humano.

---

## 🔄 Estrutura

```text id="ml7"
Entrada → Camadas ocultas → Saída
```

---

## 🔧 Exemplo simples

```python id="ml8"
from sklearn.neural_network import MLPClassifier

X = [[0,0],[1,1]]
y = [0,1]

modelo = MLPClassifier()
modelo.fit(X,y)

print(modelo.predict([[1,1]]))
```

---

## 🧠 Conceitos importantes

* Neurônios
* Pesos
* Função de ativação
* Backpropagation

---

# 📊 Métodos Probabilísticos

---

## 📌 O que são?

Modelos baseados em probabilidade.

---

## 🔍 Exemplo: Naive Bayes

```text id="ml9"
P(classe | dados)
```

---

## 🔧 Exemplo prático

```python id="ml10"
from sklearn.naive_bayes import GaussianNB

X = [[1,2],[2,3],[3,4]]
y = [0,1,1]

modelo = GaussianNB()
modelo.fit(X,y)

print(modelo.predict([[2,2]]))
```

---

## 📌 Vantagens

* Simples
* Rápido
* Funciona bem com texto

---

## ⚠️ Limitações

* Assume independência entre variáveis

---

# 🔗 Pipeline de Machine Learning

---

```text id="ml11"
Dados → Preparação → Modelo → Treinamento → Avaliação → Previsão
```

---

# 🔧 Ferramentas relacionadas

* Scikit-learn
* TensorFlow
* PyTorch
* Keras

---

# 🧪 Exemplo completo

```python id="ml12"
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LogisticRegression

X = [[1],[2],[3],[4]]
y = [0,0,1,1]

X_train, X_test, y_train, y_test = train_test_split(X,y)

modelo = LogisticRegression()
modelo.fit(X_train,y_train)

print(modelo.score(X_test,y_test))
```

---

# 📈 Métricas

* Acurácia
* Precisão
* Recall
* F1-score

---

# 📌 Resumo

* ML aprende a partir de dados
* Existem diferentes tipos de tarefas
* Redes neurais são modelos avançados
* Métodos probabilísticos são base importante

---

# 🚀 Próximos passos

* Estudar algoritmos específicos
* Trabalhar com datasets reais
* Criar modelos mais complexos

---

# 📎 Observações

* Dados são fundamentais
* Modelo depende do problema
* Overfitting deve ser evitado

---
