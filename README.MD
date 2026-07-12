# Classificação da Qualidade de Vinhos com Machine Learning

## Sobre o projeto

Este projeto foi desenvolvido para o Tech Challenge – Fase 2 da pós-graduação em Data Analytics.

O objetivo foi analisar as características físico-químicas dos vinhos e desenvolver modelos de Machine Learning capazes de classificá-los em duas categorias: vinhos de alta qualidade e vinhos de baixa qualidade.

Durante o desenvolvimento foram realizadas etapas de análise exploratória dos dados, pré-processamento, treinamento dos modelos e avaliação dos resultados obtidos.

---

## Estrutura do projeto

```text
data/
    Base de dados utilizada no projeto.

notebooks/
    Notebook contendo toda a análise exploratória, preparação dos dados, treinamento dos modelos e avaliação dos resultados.

results/
    Gráficos gerados durante a análise e avaliação dos modelos.

requirements.txt
    Bibliotecas necessárias para execução do projeto.

README.md
    Documentação do projeto.
```

---

## Base de dados

A base contém informações físico-químicas de diferentes vinhos, como:

* Fixed Acidity
* Volatile Acidity
* Citric Acid
* Residual Sugar
* Chlorides
* Free Sulfur Dioxide
* Total Sulfur Dioxide
* Density
* pH
* Sulphates
* Alcohol

A variável **quality** foi transformada em uma variável binária denominada **quality_class**, considerando:

* 0 – Vinhos com qualidade inferior a 7.
* 1 – Vinhos com qualidade maior ou igual a 7.

---

## Etapas realizadas

* Importação da base de dados;
* Análise exploratória dos dados (EDA);
* Verificação de valores nulos;
* Análise de correlação entre as variáveis;
* Identificação de outliers por meio de boxplots;
* Criação da variável alvo;
* Separação dos dados em treino e teste;
* Padronização das variáveis;
* Treinamento dos modelos de Machine Learning;
* Avaliação dos resultados;
* Comparação entre os modelos;
* Análise da importância das variáveis.

---

## Modelos utilizados

Foram avaliados dois modelos de classificação:

* Regressão Logística;
* Random Forest.

Após a comparação dos resultados, o modelo Random Forest apresentou o melhor desempenho para o conjunto de dados utilizado.

---

## Principais resultados

O modelo Random Forest apresentou desempenho superior ao modelo de Regressão Logística.

Resultados obtidos:

| Métrica   | Resultado |
| --------- | --------: |
| Accuracy  |    91,70% |
| Precision |    78,26% |
| Recall    |    56,25% |
| F1 Score  |    65,45% |

As variáveis com maior influência na classificação foram:

* Alcohol
* Citric Acid
* Sulphates
* Volatile Acidity
* Density

---

## Tecnologias utilizadas

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Jupyter Notebook

---

## Como executar

Instale as dependências:

```bash
pip install -r requirements.txt
```

Em seguida, abra o notebook localizado na pasta **notebooks** e execute as células na ordem em que foram desenvolvidas.

---

## Autor

Tiago de Almeida Gomes

Projeto desenvolvido para pós-graduação em Data Analytics.
