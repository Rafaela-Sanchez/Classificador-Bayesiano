# 🎵 Classificador Bayesiano de Gênero Musical por Letras

> Componente de IA baseado em Naive Bayes para classificação automática de gênero musical a partir de letras de músicas.

---

## 📋 Sobre o Projeto

Este projeto implementa um **classificador de texto probabilístico** utilizando o algoritmo **Naive Bayes Multinomial**, treinado para identificar o gênero musical de uma música com base no conteúdo de sua letra.

O modelo é exportado como um componente reutilizável (`.manga`), permitindo sua integração em outros sistemas e aplicações.

---

## 🧠 Como Funciona

O pipeline de classificação segue as etapas abaixo:

```
Letra bruta → Pré-processamento → Extração de Features → Classificação → Gênero Previsto
```

1. **Pré-processamento**: remoção de pontuação, normalização para minúsculas e eliminação de stopwords em português
2. **Extração de Features**: `CountVectorizer` com `n-grams (1,2)` — transforma o texto em uma matriz de ocorrências de palavras (Bag of Words)
3. **Classificação**: `MultinomialNB` — calcula a probabilidade de cada gênero dado o vocabulário da letra
4. **Exportação**: o pipeline completo é salvo com `joblib` como um componente de IA reutilizável

---

## 🗂️ Estrutura do Projeto

```
├── Classificador_Bayesiano_Lyrics.ipynb   # Notebook principal (Google Colab)
├── dataset_genero_musical.xlsx            # Dataset com letras e rótulos de gênero
├── LyricsClassifier.manga                 # Componente exportado (modelo treinado)
└── README.md
```

---

## 🚀 Como Usar

### 1. Clone o repositório

```bash
git clone https://github.com/seu-usuario/seu-repositorio.git
cd seu-repositorio
```

### 2. Instale as dependências

```bash
pip install pandas numpy scikit-learn nltk joblib openpyxl
```

```python
import nltk
nltk.download('stopwords')
```

### 3. Execute o Notebook

Abra o notebook no [Google Colab](https://colab.research.google.com/) ou Jupyter e execute célula por célula.

### 4. Usando o componente exportado

```python
import joblib

# Carregar o componente treinado
component_ai = joblib.load('LyricsClassifier.manga')

letra = '''
Olha que coisa mais linda, mais cheia de graça
É ela, menina, que vem e que passa
Num doce balanço a caminho do mar
'''

# Predição
genero = component_ai.predict([letra])
print(genero)  # Ex: ['bossa nova']

# Probabilidades por classe
probas = component_ai.predict_proba([letra])
print(component_ai.classes_)
print(probas)
```

---

## 🛠️ Tecnologias Utilizadas

| Biblioteca | Finalidade |
|---|---|
| `pandas` | Manipulação do dataset |
| `numpy` | Operações numéricas |
| `scikit-learn` | Pipeline, Naive Bayes, métricas |
| `nltk` | Stopwords em português |
| `joblib` | Exportação do modelo como componente |
| `openpyxl` | Leitura do dataset `.xlsx` |

---

## 📊 Avaliação do Modelo

O modelo é avaliado com **hold-out** (80% treino / 20% teste) e as métricas geradas incluem:

- **Accuracy**
- **Precision**
- **Recall**
- **F1-Score**

```python
from sklearn import metrics
preds = classify.predict(X_test)
print(metrics.classification_report(y_test, preds))
```

> 📖 Referência sobre métricas: [Machine Learning — Métricas de Avaliação](https://medium.com/@mateuspdua/machine-learning-m%C3%A9tricas-de-avalia%C3%A7%C3%A3o-acur%C3%A1cia-precis%C3%A3o-e-recall-d44c72307959)

---

## ⚙️ Parâmetros do Pipeline

```python
Pipeline([
    ('vect', CountVectorizer(
        stop_words=list_stops_words,  # Stopwords em português
        ngram_range=(1, 2)            # Unigramas e bigramas
    )),
    ('clf', MultinomialNB(alpha=0.1)) # Suavização de Laplace
])
```

---

## 📌 Conceitos Aplicados

- **Naive Bayes**: classificador probabilístico baseado no Teorema de Bayes com hipótese de independência entre features
- **Bag of Words**: representação vetorial do texto por frequência de palavras
- **N-grams**: captura de contexto por sequências de palavras (unigramas + bigramas)
- **Stopwords**: remoção de palavras sem valor semântico relevante para a classificação
- **Pipeline**: encadeamento de etapas de pré-processamento e modelagem para facilitar exportação e reuso

---

## 📄 Licença

Este projeto está sob a licença MIT. Consulte o arquivo `LICENSE` para mais detalhes.
