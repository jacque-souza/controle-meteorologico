# Análise e Projeção de Dados Meteorológicos com Python

Este projeto foi desenvolvido com o objetivo de ir além de planilhas prontas: buscar dados reais diretamente da web, organizar a base bruta e analisar tendências climáticas ao longo do tempo.

## Objetivo

Automatizar a coleta de registros meteorológicos históricos via API, estruturar e limpar os dados em DataFrames e explorar séries temporais para identificar padrões de variação e tendências.

## Ferramentas e bibliotecas utilizadas

- **Linguagem:** Python
- **Coleta de dados:** Requests (consumo de endpoints de API)
- **Manipulação e limpeza (ETL):** Pandas
- **Ambiente de desenvolvimento:** Google Colab e Jupyter Notebook
- **Versionamento:** Git e GitHub

## Como o projeto funciona

1. **Coleta automatizada:** Uso da biblioteca `Requests` para conectar direto a uma API meteorológica e puxar os registros históricos sem trabalho manual.
2. **Limpeza e organização (ETL):** Estruturação dos dados em DataFrames com `Pandas`, corrigindo valores ausentes, ajustando formatos de data e padronizando as colunas para deixar a base confiável.
3. **Análise de séries temporais:** Exploração do histórico climático ao longo do tempo para entender como os indicadores se comportam em diferentes períodos e mapear tendências.
