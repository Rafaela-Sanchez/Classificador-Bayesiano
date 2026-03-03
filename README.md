# 🎵 Classificador Bayesiano de Gênero Musical por Letras

Projeto acadêmico de **Inteligência Artificial** com foco em **Processamento de Linguagem Natural (PLN)**, desenvolvido para classificação automática de gênero musical a partir do conteúdo textual de letras de músicas.

---

## 🎯 Objetivo

Explorar a aplicação do algoritmo **Naive Bayes Multinomial** como classificador de texto, utilizando letras de músicas como corpus e gênero musical como rótulo de classe. O modelo treinado é exportado como um **componente de IA reutilizável**, demonstrando o conceito de empacotamento de pipelines de machine learning.

---

## 🧠 Abordagem Técnica

O pipeline de classificação é composto por três etapas encadeadas:

**1. Pré-processamento textual**
Remoção de pontuação, normalização para minúsculas e filtragem de stopwords em português via `nltk`, reduzindo o ruído léxico do corpus.

**2. Extração de features — Bag of Words**
Aplicação do `CountVectorizer` com `ngram_range=(1,2)`, que transforma cada letra em um vetor de frequências de palavras e bigramas, capturando tanto vocabulário isolado quanto pequenos contextos.

**3. Classificação — Naive Bayes Multinomial**
O `MultinomialNB` modela a probabilidade de cada gênero dado o vetor de ocorrências, aplicando o Teorema de Bayes com suavização de Laplace (`alpha=0.1`) para lidar com palavras ausentes no treino.

```
Letra bruta → Pré-processamento → Bag of Words → MultinomialNB → Gênero + Probabilidades
```

---

## 📊 Avaliação

O modelo é avaliado com a estratégia **Hold-Out** (80% treino / 20% teste), gerando relatório completo de métricas por classe:

- **Precision** — qual fração das predições de um gênero estava correta
- **Recall** — qual fração das músicas de um gênero foi corretamente identificada
- **F1-Score** — média harmônica entre precision e recall
- **Accuracy** — acurácia global do modelo

---

## 🛠️ Tecnologias

| Biblioteca | Papel no projeto |
|---|---|
| `scikit-learn` | Pipeline, CountVectorizer, MultinomialNB, métricas |
| `nltk` | Stopwords em português |
| `pandas` | Manipulação do dataset |
| `numpy` | Operações numéricas |
| `joblib` | Exportação do modelo como componente |

---

## 📌 Conceitos Trabalhados

- Teorema de Bayes e classificação probabilística
- Representação vetorial de texto (Bag of Words)
- N-grams e captura de contexto lexical
- Pré-processamento de linguagem natural
- Avaliação de modelos de classificação
- Empacotamento de pipelines de ML como componentes reutilizáveis

---

## 📄 Licença

Este projeto está sob a licença MIT.
