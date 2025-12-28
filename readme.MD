# Tratamento de Dados para Sistema de Precificação Inteligente

Este projeto tem como objetivo realizar o **tratamento, transformação e manipulação de dados** visando a **criação futura de um algoritmo de precificação inteligente** para imóveis destinados à hospedagem.

O foco do projeto está na **preparação dos dados**, etapa fundamental em qualquer pipeline de Ciência de Dados ou Machine Learning, garantindo que as informações estejam estruturadas, normalizadas e no tipo correto para uso posterior em modelos preditivos.

---

## Conhecendo o Problema

### O que é Precificação Inteligente?

A **precificação inteligente** consiste em um algoritmo capaz de analisar as características de um imóvel — como tamanho, ocupação em determinado período, comodidades e avaliações — e, a partir disso, **sugerir um preço ideal para a diária**.

Esse tipo de sistema busca:
- Maximizar o lucro em períodos de alta demanda;
- Manter competitividade em períodos de baixa ocupação;
- Auxiliar a pessoa anfitriã na tomada de decisão baseada em dados.

---

### O Problema a Ser Resolvido

Antes de construir qualquer modelo de precificação, é necessário **tratar os dados disponíveis**, pois eles apresentam:

- Estruturas aninhadas em dicionários;
- Dados numéricos armazenados como texto;
- Informações temporais não padronizadas;
- Colunas que exigem transformação e tokenização.

Dessa forma, este projeto se concentra exclusivamente na **limpeza, manipulação e preparação das bases de dados**.

---

## Bases de Dados Utilizadas

Os dados utilizados no projeto estão no formato JSON e podem ser acessados pelos links abaixo:

- **Móveis disponíveis:**  
  https://cdn3.gnarususercontent.com.br/2928-transformacao-manipulacao-dados/moveis_disponiveis.json

- **Dados de hospedagem:**  
  https://cdn3.gnarususercontent.com.br/2928-transformacao-manipulacao-dados/dados_hospedagem.json

Os dados possuem estruturas aninhadas em dicionários, sendo necessário o processo de **normalização** para utilização em DataFrames.

---

## Etapas do Projeto

Durante o desenvolvimento do projeto, foram realizadas as seguintes etapas:

- Leitura das bases de dados em JSON  
- Normalização de dados aninhados em dicionários  
- Conversão de dados numéricos  
- Conversão e tratamento de dados textuais  
- Tokenização de informações relevantes  
- Tratamento de dados temporais  
- Agrupamento de vagas disponíveis por mês  

Todas as etapas foram documentadas diretamente no notebook, facilitando o entendimento do processo de tratamento dos dados.

---

## Ferramentas Utilizadas

- **Python**
- **Pandas**
- **Jupyter Notebook**

---

## Como Executar o Projeto

1. Faça o download do notebook do projeto;
2. Baixe os arquivos JSON disponibilizados nos links;
3. Abra o notebook utilizando:
   - Google Colaboratory ou
   - Jupyter Notebook local;
4. Execute as células sequencialmente.

---

## Conclusão

Ao final do projeto, foi possível concluir com sucesso o **tratamento e a preparação dos dados**, deixando a base pronta para:

- Análises exploratórias;
- Criação de features;
- Desenvolvimento futuro de um **sistema de precificação inteligente**.

Este projeto representa uma etapa essencial de **pré-processamento de dados**, comum em aplicações reais de Ciência de Dados e Machine Learning.

---

### 👨🏻‍💻 Autor
Luís Henrique

Data Scientist | UX/UI Designer 

[Conecte-se comigo no LinkedIn](https://www.linkedin.com/in/luishenrique-ia/)