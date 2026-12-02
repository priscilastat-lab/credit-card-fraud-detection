# 💳 Credit Card Fraud Detection

## 📌 Sobre o projeto

Este projeto utiliza técnicas de Machine Learning para identificar possíveis fraudes em transações com cartões de crédito.

O objetivo é comparar diferentes algoritmos de classificação e avaliar seu desempenho em um conjunto de dados altamente desbalanceado.

## 🎯 Objetivos

- Explorar e preparar os dados.
- Analisar o desbalanceamento entre transações normais e fraudulentas.
- Treinar modelos de Machine Learning.
- Comparar os resultados utilizando métricas de classificação.
- Investigar a importância das variáveis com técnicas de interpretabilidade.

## 📊 Dataset

Foi utilizado o conjunto de dados **Credit Card Fraud Detection**, disponibilizado pela plataforma Kaggle e hospedado pelo TensorFlow.

- 284.807 transações.
- 492 transações fraudulentas.
- 30 variáveis utilizadas na modelagem.
- Classe 0: transação normal.
- Classe 1: transação fraudulenta.

[Download / acesso ao dataset](https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv)

## 🛠️ Tecnologias utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- XGBoost
- SHAP
- Google Colab

## 🤖 Modelos desenvolvidos

Foram treinados e comparados três algoritmos:

- Regressão Logística
- Random Forest
- XGBoost

## 📈 Resultados

Resultados utilizando o threshold padrão de 0,5:

| Modelo | Precision | Recall | F1-score |
|---|---:|---:|---:|
| Logistic Regression | 0.8312 | 0.6531 | 0.7314 |
| Random Forest | 0.9610 | 0.7551 | 0.8457 |
| XGBoost | 0.5548 | 0.8776 | 0.6798 |

O Random Forest apresentou o melhor F1-score e a maior precisão. O XGBoost apresentou o maior recall.

## 🔎 Interpretabilidade

Foram utilizadas duas técnicas:

- Feature Importance
- SHAP (SHapley Additive exPlanations)

Essas técnicas ajudaram a investigar quais variáveis tiveram maior influência nas previsões.

## 📁 Arquivo principal

- `credit-card-fraud-detection.ipynb`: notebook com análise exploratória, preparação dos dados, treinamento, avaliação e interpretação dos modelos.

## ⚠️ Limitações

Este projeto possui finalidade educacional. Os resultados obtidos não garantem o mesmo desempenho em aplicações reais.

## 👩‍💻 Autoria

Projeto desenvolvido como parte dos meus estudos em Machine Learning e Ciência de Dados.
