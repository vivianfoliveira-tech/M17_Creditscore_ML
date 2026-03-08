# 📊 Análise de Credit Score com Python

Este projeto apresenta um processo completo de análise de dados aplicado a uma base de **credit score de clientes**, utilizando ferramentas e técnicas comuns no fluxo de trabalho de um **Cientista de Dados**. O objetivo principal foi explorar o comportamento dos dados, identificar padrões e preparar o dataset para futuras etapas de modelagem preditiva.

## 🔎 Análise Exploratória de Dados

Inicialmente foi realizada uma etapa de exploração e compreensão da base de dados. Nesta fase foram analisadas as variáveis numéricas e categóricas, investigando sua distribuição, possíveis inconsistências e valores ausentes. Também foram gerados gráficos para visualizar padrões importantes como idade dos clientes, renda, escolaridade, estado civil e tipo de moradia.

Essa etapa permitiu compreender melhor o perfil dos clientes presentes no dataset e levantar hipóteses sobre fatores que podem influenciar o score de crédito.

## 🧹 Pré-processamento e Tratamento dos Dados

Após a análise inicial, foram aplicadas técnicas de pré-processamento para preparar os dados para análise e modelagem. Foram tratados valores faltantes, corrigidas inconsistências em variáveis categóricas e identificados possíveis outliers nas variáveis numéricas.

Também foi realizada a transformação de atributos categóricos utilizando técnicas de **encoding**, convertendo categorias em variáveis numéricas para permitir o uso em algoritmos de machine learning.

## 📈 Análises Estatísticas e Correlação

Foram realizadas análises univariadas e bivariadas para compreender relações entre variáveis do dataset. Gráficos e matrizes de correlação foram utilizados para identificar possíveis relações entre idade, renda, escolaridade, tipo de moradia e score de crédito.

Essas análises ajudaram a levantar insights sobre o comportamento financeiro dos clientes e possíveis fatores associados ao risco de crédito.

## ⚖️ Balanceamento dos Dados

Antes da etapa de modelagem foi analisado o balanceamento da variável alvo, que representa o score de crédito dos clientes. Como foi identificado desbalanceamento entre as classes, aplicou-se a técnica **SMOTE (Synthetic Minority Oversampling Technique)** para equilibrar a distribuição das categorias.

O balanceamento foi realizado apenas no conjunto de treino, garantindo que o processo de avaliação do modelo permaneça confiável.

## 🤖 Preparação para Machine Learning

A base de dados foi dividida em conjuntos de **treino e teste**, garantindo que futuros modelos possam ser avaliados corretamente em dados não utilizados durante o treinamento.

Após todas as etapas de limpeza, transformação e balanceamento, o dataset encontra-se preparado para aplicação de algoritmos de classificação voltados à previsão de **credit score**.

## 🛠️ Tecnologias Utilizadas

O projeto foi desenvolvido utilizando **Python** e bibliotecas amplamente utilizadas em projetos de ciência de dados, incluindo **Pandas, Seaborn, Matplotlib, Plotly e Scikit-learn**. Essas ferramentas foram utilizadas para manipulação de dados, visualização estatística e preparação do dataset para modelagem.

## 🚀 Conclusão

Este projeto demonstra um fluxo completo de preparação de dados para análise e machine learning aplicado ao contexto de avaliação de crédito. A exploração detalhada da base permitiu identificar padrões relevantes no comportamento dos clientes e preparar o dataset para futuras etapas de modelagem preditiva.

O trabalho reforça a importância das etapas de **análise exploratória, tratamento de dados e engenharia de atributos** no desenvolvimento de soluções baseadas em dados.
