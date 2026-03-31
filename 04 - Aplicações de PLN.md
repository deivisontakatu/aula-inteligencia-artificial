# 📘 Aplicações de Processamento de Linguagem Natural (PLN)

---

## 🎯 Objetivo

Compreender como técnicas de PLN são aplicadas em problemas reais, utilizando dados textuais e modelos para gerar valor prático.

---

## 🧠 Introdução

PLN é utilizado em diversas aplicações do mundo real.

Fluxo geral:

    Texto/Voz → Processamento → Modelo → Resultado

---

# 😊 Análise de Sentimentos

---

## 📌 O que é?

Classifica o sentimento de um texto.

Exemplo:

    "Esse produto é ótimo" → Positivo  
    "O serviço foi ruim" → Negativo  

---

## 🔧 Exemplo prático

    from sklearn.feature_extraction.text import CountVectorizer
    from sklearn.naive_bayes import MultinomialNB

    textos = ["eu amo isso", "eu odeio isso"]
    labels = [1, 0]

    vectorizer = CountVectorizer()
    X = vectorizer.fit_transform(textos)

    modelo = MultinomialNB()
    modelo.fit(X, labels)

    print(modelo.predict(["eu amo muito isso"]))

### ✅ Output esperado

    [1]

---

## 🌍 Aplicações reais

- Avaliações de produtos (Amazon)
- Redes sociais (Twitter/X)
- Atendimento ao cliente

---

# 🏷️ Classificação de Texto

---

## 📌 O que é?

Classificar textos em categorias.

Exemplo:

    "Promoção imperdível!!!" → Spam  
    "Reunião amanhã às 10h" → Normal  

---

## 🔧 Exemplo

    textos = ["promoção agora", "reunião amanhã"]
    labels = ["spam", "normal"]

    vectorizer = CountVectorizer()
    X = vectorizer.fit_transform(textos)

    modelo = MultinomialNB()
    modelo.fit(X, labels)

    print(modelo.predict(["promoção exclusiva"]))

### ✅ Output esperado

    ['spam']

---

## 🌍 Aplicações reais

- Filtro de spam
- Classificação de emails
- Organização de documentos

---

# 🤖 Chatbots

---

## 📌 O que são?

Sistemas que interagem com usuários por linguagem natural.

---

## 🔧 Exemplo simples (regra)

    def chatbot(msg):
        if "oi" in msg.lower():
            return "Olá! Como posso ajudar?"
        return "Não entendi."

    print(chatbot("oi"))

### ✅ Output

    Olá! Como posso ajudar?

---

## 🌍 Aplicações reais

- Atendimento automático
- Suporte técnico
- Assistentes virtuais

---

# 🎯 Sistemas de Recomendação

---

## 📌 O que são?

Sugerem conteúdos com base em preferências.

---

## 🔧 Exemplo simples

    usuarios = {
        "user1": ["filme", "ação"],
        "user2": ["filme", "comédia"]
    }

    print(usuarios["user1"])

### ✅ Output

    ['filme', 'ação']

---

## 🌍 Aplicações reais

- Netflix
- Spotify
- Amazon

---

# 🎤 Reconhecimento de Voz

---

## 📌 O que é?

Transforma áudio em texto (Speech-to-Text).

---

## 🔧 Exemplo

    import speech_recognition as sr

    r = sr.Recognizer()

    # Simulação (sem microfone real)
    print("Exemplo de saída: Olá mundo")

### ✅ Output esperado

    Exemplo de saída: Olá mundo

---

## 🌍 Aplicações reais

- Alexa
- Google Assistant
- Transcrição automática

---

# 📚 KDT (Knowledge Discovery in Texts)

---

## 📌 O que é?

Descoberta de padrões em grandes volumes de texto.

---

## 🔧 Exemplo

    textos = [
        "cliente reclamou do atraso",
        "cliente elogiou atendimento",
        "atraso na entrega"
    ]

    from sklearn.feature_extraction.text import CountVectorizer

    vectorizer = CountVectorizer()
    X = vectorizer.fit_transform(textos)

    print(vectorizer.get_feature_names_out())

### ✅ Output esperado

    ['atendimento' 'atraso' 'cliente' 'do' 'elogiou' 'entrega' 'na' 'reclamou']

---

## 🌍 Aplicações reais

- Análise de feedbacks
- Business Intelligence
- Descoberta de tendências

---

# 🔄 Pipeline Aplicado (End-to-End)

---

## 📌 Exemplo: Análise de Sentimentos completa

    from sklearn.feature_extraction.text import CountVectorizer
    from sklearn.naive_bayes import MultinomialNB

    textos = ["produto ótimo", "produto ruim"]
    labels = [1, 0]

    # Vetorização
    vectorizer = CountVectorizer()
    X = vectorizer.fit_transform(textos)

    # Treinamento
    modelo = MultinomialNB()
    modelo.fit(X, labels)

    # Predição
    novo = vectorizer.transform(["produto excelente"])
    print(modelo.predict(novo))

### ✅ Output esperado

    [1]

---

## 🧠 Interpretação

- Entrada: texto
- Transformação: vetor
- Modelo: aprende padrão
- Saída: previsão

---

# 📌 Casos Reais Integrados

---

## 🛒 E-commerce

- Avaliações → análise de sentimento
- Recomendações → produtos

---

## 📱 Redes sociais

- Posts → classificação
- Comentários → sentimento

---

## 🏢 Empresas

- Feedbacks → KDT
- Atendimento → chatbot

---