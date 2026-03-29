# 📘 Aplicações de PLN: Análise de Sentimentos, Reconhecimento de Voz e KDT

---

## 🎯 Objetivo

Compreender como técnicas de Processamento de Linguagem Natural são aplicadas em problemas reais, como análise de sentimentos, reconhecimento de voz e descoberta de conhecimento em textos (KDT).

---

## 📚 Conceitos-chave

* Análise de sentimentos
* Reconhecimento de voz
* Knowledge Discovery in Texts (KDT)
* Classificação de texto
* Speech-to-text
* Extração de informação
* Mineração de texto
* Machine Learning aplicado

---

## 🧠 Introdução

O PLN não é apenas teoria — ele é amplamente aplicado em sistemas reais.

Principais áreas práticas:

```text id="app1"
Texto → Processamento → Informação útil → Decisão
```

---

# 😊 Análise de Sentimentos

---

## 📌 O que é?

A análise de sentimentos identifica a **opinião ou emoção** em um texto.

Exemplo:

```text id="sent1"
"Esse produto é ótimo!" → Positivo  
"Não gostei do atendimento" → Negativo  
```

---

## 🧠 Como funciona?

1. Pré-processamento do texto
2. Extração de features
3. Classificação (modelo ML)

---

## 🔧 Exemplo prático

```python id="sent2"
from sklearn.feature_extraction.text import CountVectorizer
from sklearn.naive_bayes import MultinomialNB

textos = ["eu amo isso", "eu odeio isso"]
labels = [1, 0]

vectorizer = CountVectorizer()
X = vectorizer.fit_transform(textos)

modelo = MultinomialNB()
modelo.fit(X, labels)

print(modelo.predict(["eu amo muito isso"]))
```

---

## 📊 Aplicações reais

* Redes sociais
* Avaliações de produtos
* Monitoramento de marca
* Atendimento ao cliente

---

## ⚠️ Desafios

* Ironia
* Ambiguidade
* Contexto

---

# 🎤 Reconhecimento de Voz

---

## 📌 O que é?

Transforma fala em texto (**Speech-to-Text**).

---

## 🔄 Processo

```text id="voz1"
Áudio → Processamento de sinal → Extração de features → Modelo → Texto
```

---

## 🧠 Etapas principais

1. Captura de áudio
2. Conversão para espectrograma
3. Extração de características (MFCC)
4. Modelo de ML
5. Geração de texto

---

## 🔧 Exemplo com SpeechRecognition

```python id="voz2"
import speech_recognition as sr

r = sr.Recognizer()

with sr.Microphone() as source:
    print("Fale algo:")
    audio = r.listen(source)

try:
    texto = r.recognize_google(audio, language="pt-BR")
    print("Você disse:", texto)
except:
    print("Erro no reconhecimento")
```

---

## 📊 Aplicações

* Assistentes virtuais (Alexa, Google Assistant)
* Transcrição automática
* Comandos por voz
* Acessibilidade

---

## ⚠️ Desafios

* Ruído
* Diferentes sotaques
* Qualidade do áudio

---

# 📚 Knowledge Discovery in Texts (KDT)

---

## 📌 O que é?

Descoberta de conhecimento em grandes volumes de texto.

---

## 🔄 Processo KDT

```text id="kdt1"
Dados → Limpeza → Extração → Padrões → Conhecimento
```

---

## 🧠 Etapas

1. Coleta de dados
2. Pré-processamento
3. Extração de informação
4. Mineração de padrões
5. Interpretação

---

## 🔧 Exemplo simples

```python id="kdt2"
textos = [
    "cliente reclamou do atraso",
    "cliente elogiou o atendimento",
    "atraso na entrega"
]

from sklearn.feature_extraction.text import CountVectorizer

vectorizer = CountVectorizer()
X = vectorizer.fit_transform(textos)

print(vectorizer.get_feature_names_out())
print(X.toarray())
```

---

## 📊 Técnicas usadas

* Clustering
* Classificação
* Topic Modeling
* Regras de associação

---

## 📌 Aplicações

* Análise de feedbacks
* Descoberta de tendências
* Business Intelligence
* Análise de documentos

---

## 🧠 Exemplo real

Empresa analisa milhares de comentários e identifica:

* Problema recorrente: atraso
* Ponto forte: atendimento

---

# 🔗 Integração das aplicações

---

## 🧠 Como tudo se conecta

```text id="flow1"
Texto/Voz → PLN → Features → Modelo → Insight
```

---

## 📌 Exemplo integrado

* Voz → texto (Reconhecimento de voz)
* Texto → sentimento (Análise de sentimentos)
* Vários textos → padrões (KDT)

---

# 🔧 Ferramentas relacionadas

* NLTK
* spaCy
* Scikit-learn
* SpeechRecognition
* Transformers (HuggingFace)

---

# 🧪 Exemplo completo integrado

```python id="full1"
textos = ["eu amo o produto", "produto ruim"]

vectorizer = CountVectorizer()
X = vectorizer.fit_transform(textos)

modelo = MultinomialNB()
modelo.fit(X, [1, 0])

novo = vectorizer.transform(["produto excelente"])
print(modelo.predict(novo))
```

---

# 📈 Métricas

* Acurácia
* Precisão
* Recall
* F1-score

---

# 📌 Resumo

* Análise de sentimentos → opinião
* Reconhecimento de voz → fala para texto
* KDT → descoberta de padrões

---

# 🚀 Próximos passos

* Usar modelos pré-treinados
* Trabalhar com dados reais
* Criar aplicações completas

---

# 📎 Observações

* Dados são fundamentais
* Contexto é essencial
* Modelos melhoram com treino

---
