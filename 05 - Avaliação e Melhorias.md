# 📘 Avaliação e Melhoria de Modelos

---

## 🎯 Objetivo

Compreender como avaliar corretamente modelos de Machine Learning e melhorar seu desempenho.

---

## 🧠 Por que avaliar um modelo?

Um modelo pode parecer bom, mas falhar com dados novos.

Objetivo:

    Treinar bem → Generalizar melhor → Evitar erros

---

# 📊 Divisão de Dados

---

## 📌 Tipos de dados

- Treino → aprende
- Teste → avalia
- Validação → ajusta modelo

---

## 🔧 Exemplo

    from sklearn.model_selection import train_test_split

    X = [[1],[2],[3],[4]]
    y = [0,0,1,1]

    X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.5)

    print("Treino:", X_train)
    print("Teste:", X_test)

### ✅ Output possível

    Treino: [[1], [3]]
    Teste: [[2], [4]]

---

# 📈 Métricas de Avaliação

---

## 🔹 Acurácia

Proporção de acertos.

    from sklearn.metrics import accuracy_score

    y_true = [1,0,1,1]
    y_pred = [1,0,0,1]

    print(accuracy_score(y_true, y_pred))

### ✅ Output

    0.75

---

## 🔹 Precisão

Dos positivos previstos, quantos estão corretos.

    from sklearn.metrics import precision_score

    print(precision_score(y_true, y_pred))

### ✅ Output

    1.0

---

## 🔹 Recall

Dos positivos reais, quantos foram encontrados.

    from sklearn.metrics import recall_score

    print(recall_score(y_true, y_pred))

### ✅ Output

    0.66

---

## 🔹 F1-score

Equilíbrio entre precisão e recall.

    from sklearn.metrics import f1_score

    print(f1_score(y_true, y_pred))

### ✅ Output

    0.8

---

# 📊 Matriz de Confusão

---

## 📌 O que é?

Mostra acertos e erros do modelo.

    from sklearn.metrics import confusion_matrix

    print(confusion_matrix(y_true, y_pred))

### ✅ Output

    [[1 0]
     [1 2]]

---

## 🧠 Interpretação

- Verdadeiro positivo (TP)
- Verdadeiro negativo (TN)
- Falso positivo (FP)
- Falso negativo (FN)

---

# 🔁 Validação Cruzada

---

## 📌 O que é?

Divide os dados várias vezes para avaliar melhor o modelo.

    from sklearn.model_selection import cross_val_score
    from sklearn.tree import DecisionTreeClassifier

    X = [[1],[2],[3],[4]]
    y = [0,0,1,1]

    modelo = DecisionTreeClassifier()

    scores = cross_val_score(modelo, X, y, cv=2)

    print(scores)

### ✅ Output possível

    [1.0 0.5]

---

## 🧠 Vantagem

- Avaliação mais confiável
- Reduz dependência de uma única divisão

---

# ⚙️ Ajuste de Hiperparâmetros

---

## 📌 O que são?

Parâmetros definidos antes do treino.

Exemplo:

- profundidade da árvore
- número de clusters

---

## 🔧 Exemplo

    from sklearn.model_selection import GridSearchCV
    from sklearn.tree import DecisionTreeClassifier

    modelo = DecisionTreeClassifier()

    parametros = {"max_depth": [1,2,3]}

    grid = GridSearchCV(modelo, parametros)
    grid.fit(X, y)

    print(grid.best_params_)

### ✅ Output possível

    {'max_depth': 2}

---

# ⚠️ Quando usar cada métrica

---

## 📌 Acurácia

- Dados balanceados
- Ex: classificação simples

---

## 📌 Precisão

- Quando falso positivo é crítico

Exemplo:

- Detecção de spam

---

## 📌 Recall

- Quando falso negativo é crítico

Exemplo:

- Diagnóstico médico

---

## 📌 F1-score

- Quando precisa equilibrar precisão e recall

---

# 🚨 Problema de Classes Desbalanceadas

---

## 📌 O que é?

Quando uma classe aparece muito mais que outra.

Exemplo:

    95% negativo
    5% positivo

---

## ⚠️ Problema

Modelo pode ter alta acurácia, mas ser inútil.

Exemplo:

    sempre prever "negativo"

---

## 🔧 Exemplo

    y_true = [0,0,0,0,1]
    y_pred = [0,0,0,0,0]

    print(accuracy_score(y_true, y_pred))

### ✅ Output

    0.8

👉 Parece bom, mas o modelo erra o caso importante

---

## 🧠 Soluções

- Usar F1-score
- Balanceamento de dados
- Ajuste de pesos

---
