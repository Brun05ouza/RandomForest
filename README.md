# RandomForest
Aplicação de Random Forest para classificação (mushrooms.csv) e regressão (house-prices.csv). O projeto realiza pré-processamento dos dados, treina modelos de aprendizado de máquina, avalia o desempenho com métricas como Acurácia e R², e gera visualizações como Matriz de Confusão e Importância das Features.


Este repositório contém a implementação de um projeto de Data Science, onde aplicamos o modelo Random Forest para resolver problemas de classificação e regressão utilizando dois datasets distintos:

mushrooms.csv: Um dataset de classificação para identificar tipos de cogumelos como edíveis ou venenosos.

house-prices.csv: Um dataset de regressão utilizado para prever o preço de venda de imóveis com base em características como o tamanho da casa, o número de quartos, entre outros.

Objetivos do Projeto:

Classificação (Random Forest Classifier): Identificar se um cogumelo é comestível ou venenoso com base em suas características, usando o dataset de cogumelos.

Regressão (Random Forest Regressor): Prever o preço de venda de imóveis com base em características como tamanho, número de quartos e outras variáveis do dataset de preços de imóveis.

Metodologia:

Pré-processamento:

Limpeza de dados (imputação de valores ausentes).

Codificação de variáveis categóricas usando OneHotEncoder.

Normalização de variáveis numéricas.

Modelos de Machine Learning:

Aplicação de Random Forest tanto para tarefas de classificação quanto de regressão.

Ajuste de hiperparâmetros usando GridSearchCV para melhorar a performance do modelo.

Avaliação e Métricas:

Para a classificação, são utilizadas métricas como Acurácia, Precision, Recall, F1-Score, Matriz de Confusão e Curva ROC.

Para a regressão, as métricas de avaliação incluem MAE, RMSE e R².

Visualizações:

Gráficos de Importância das Features.

Matriz de Confusão (para classificação).

Gráfico Real vs Predito e Distribuição dos Resíduos (para regressão).

Estrutura do Repositório:

notebook/: Jupyter Notebook contendo o código completo do projeto, incluindo análise exploratória de dados (EDA), pré-processamento, treinamento dos modelos e avaliação dos resultados.

data/: Diretório com os datasets mushrooms.csv e house-prices.csv.

figures/: Diretório com as visualizações geradas durante a análise.

models/: Diretório contendo os modelos treinados salvos com a biblioteca joblib.

Tecnologias Utilizadas:

Python: Linguagem de programação principal para análise de dados.

Pandas: Manipulação e análise de dados.

NumPy: Cálculos numéricos.

Scikit-learn: Implementação do modelo Random Forest e cálculo de métricas.

Matplotlib/Seaborn: Visualização de dados e gráficos.
