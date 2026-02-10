# 📊 E-commerce Data Quality Analysis

## Análise de Dados – E-commerce
Este projeto realiza uma análise básica de qualidade de dados utilizando um dataset de e-commerce, com foco em limpeza, validação e cálculo de métricas simples de faturamento.

## 🎯 Objetivo
Analisar a qualidade dos dados de um dataset de e-commerce, identificando inconsistências nos registros e avaliando o impacto financeiro das devoluções.

## 📂 Dados
O dataset contém informações de transações de e-commerce, incluindo:
- InvoiceNo
- StockCode
- Description
- Quantity
- UnitPrice
- InvoiceDate
- CustomerID
- Country

## 🗂️ Estrutura do Projeto
```text
project/
├── data/
│   └── raw/
│       └── online_retail.csv
├── notebooks/
│   └── analysis.ipynb
├── README.md
└── requirements.txt

## 🛠️ Etapas da Análise
- Leitura e tratamento inicial dos dados
- Conversão de tipos (datas e valores monetários)
- Identificação de inconsistências:
  - Quantidades inválidas (≤ 0)
  - Preços iguais ou menores que zero
  - Registros sem identificação de cliente
- Criação de flags para controle de qualidade dos dados
- Cálculo do faturamento por transação
- Análise do impacto financeiro das devoluções

## 📈 Resultados
A análise indicou que as devoluções representam aproximadamente **8,4% do faturamento bruto**, demonstrando impacto relevante sobre o resultado financeiro.  
Também foi identificado um volume significativo de registros sem identificação de cliente, o que pode comprometer análises mais detalhadas de comportamento e relacionamento com clientes.

## 💻 Tecnologias Utilizadas
- Python
- Pandas
- NumPy
- Jupyter Notebook / VS Code

## 📌 Observação
Projeto desenvolvido com fins educacionais, com foco em análise de dados, qualidade da informação e interpretação de resultados.