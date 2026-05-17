````markdown
# 📊 Observatório de Inclusão e Mercado de Trabalho Brasileiro

Pipeline de Engenharia de Dados para análise de empregabilidade, diversidade, inclusão social e desigualdade no mercado formal brasileiro.

---

## 📌 Sobre o Projeto

Este projeto tem como objetivo construir um Data Warehouse analítico sobre o mercado de trabalho brasileiro, utilizando dados públicos do Novo CAGED e outras bases governamentais complementares.

A proposta é criar um pipeline de Engenharia de Dados capaz de coletar, tratar, armazenar e disponibilizar informações estratégicas sobre empregabilidade, diversidade, inclusão social e desigualdade no mercado formal brasileiro.

O projeto pretende analisar fatores como:

- gênero;
- raça;
- escolaridade;
- faixa etária;
- região geográfica;
- setores econômicos;
- empregabilidade;
- rotatividade;
- distribuição ocupacional;
- desigualdade salarial;
- inclusão no mercado formal.

O objetivo é transformar dados públicos em inteligência analítica para compreensão dos padrões de inclusão e desigualdade no Brasil.

---

## 🎯 Objetivos do Projeto

- Coletar dados públicos do Novo CAGED
- Integrar bases complementares do governo
- Construir pipelines ETL automatizados
- Padronizar e tratar grandes volumes de dados
- Construir um Data Warehouse dimensional
- Automatizar processos com Apache Airflow
- Criar dashboards analíticos no Power BI
- Desenvolver análises históricas e sociais
- Produzir indicadores de diversidade e inclusão
- Gerar insights sobre desigualdade no mercado formal

---

## 📊 Objetivos Analíticos

- Identificar desigualdades no mercado de trabalho
- Analisar inclusão por gênero e raça
- Avaliar concentração ocupacional por grupos sociais
- Identificar setores com maior inclusão feminina
- Identificar setores com menor diversidade racial
- Avaliar empregabilidade por escolaridade
- Analisar distribuição regional de empregos
- Identificar padrões de desigualdade salarial
- Avaliar rotatividade no mercado formal
- Produzir indicadores sociais e econômicos

---

## ❓ Perguntas Analíticas do Projeto

- Existe desigualdade salarial entre homens e mulheres?
- Quais grupos raciais possuem menor participação em determinados setores?
- Quais estados apresentam maior inclusão no mercado formal?
- Quais empregos concentram trabalhadores com baixa escolaridade?
- Jovens estão concentrados em empregos de baixa remuneração?
- Existe diferença regional na empregabilidade feminina?
- Quais setores possuem maior diversidade?
- Quais grupos apresentam maior rotatividade?
- Como o mercado formal evoluiu nos últimos anos para grupos historicamente menos favorecidos?
- Quais regiões apresentam maior desigualdade ocupacional?

---

## 🏗️ Arquitetura do Projeto

<p align="center">
  <img src="docs/imagens/arquitetura_dw_mercado_trabalho.png"
       alt="Arquitetura Observatório de Inclusão e Mercado de Trabalho Brasileiro"
       width="1000">
</p>

A arquitetura contempla ingestão de dados públicos, processamento ETL/ELT, orquestração com Apache Airflow, armazenamento dimensional em Data Warehouse e consumo analítico via Power BI.

---

## 🧠 Fontes de Dados Pretendidas

- Novo CAGED
- RAIS
- IBGE
- PNAD Contínua
- IPEA
- Dados.gov.br

---

## ⚙️ Tecnologias Utilizadas

- Python
- Pandas
- SQLAlchemy
- MySQL
- Docker
- Apache Airflow
- Power BI
- Git e GitHub
- APIs públicas
- OpenPyXL

---

## 📈 Indicadores Pretendidos

- Total de admissões
- Total de desligamentos
- Saldo de empregos
- Empregabilidade por estado
- Empregabilidade por município
- Empregabilidade por faixa etária
- Empregabilidade por escolaridade
- Empregabilidade por gênero
- Empregabilidade por raça
- Participação feminina no mercado formal
- Distribuição ocupacional por grupos sociais
- Índices de rotatividade
- Evolução mensal do mercado de trabalho
- Setores econômicos com maior inclusão
- Setores econômicos com menor diversidade
- Indicadores regionais de desigualdade
- Ocupações com maior concentração de trabalhadores vulneráveis

---

## 🗂️ Estrutura do Projeto

```text
observatorio-inclusao-mercado-trabalho-br/
│
├── data/
│   ├── raw/
│   ├── processed/
│   └── exports/
│
├── dags/
│
├── scripts/
│   ├── extract/
│   ├── transform/
│   └── load/
│
├── sql/
│   ├── ddl/
│   └── dml/
│
├── docs/
│   ├── imagens/
│   └── diagramas/
│
├── dashboards/
│
├── README.md
├── .gitignore
├── .env.example
└── requirements.txt
````

---

## 🔄 Pipeline de Dados

O pipeline será dividido nas seguintes etapas:

### 1️⃣ Extração

Coleta automatizada de dados públicos governamentais.

### 2️⃣ Transformação

Tratamento, limpeza, padronização e enriquecimento dos dados.

### 3️⃣ Carga

Armazenamento em modelo dimensional no Data Warehouse.

### 4️⃣ Orquestração

Automação dos processos com Apache Airflow.

### 5️⃣ Consumo Analítico

Dashboards e análises no Power BI.

---

## 🚀 Futuras Evoluções

* Data Lake
* Apache Spark
* GeoAnalytics
* Machine Learning
* Modelos preditivos de empregabilidade
* Indicadores ESG
* API pública
* Dashboards interativos online
* Mapas analíticos por região
* Séries temporais avançadas

---

## 📌 Status do Projeto

🚧 Projeto em fase inicial de estruturação arquitetural e definição das fontes de dados.

---

## 👨‍💻 Autor

Lúcio Fábio Barbosa de Lima

Graduando em Análise e Desenvolvimento de Sistemas
Estudante Full Stack de Dados e Analytics - Engenharia de Dados - Pod Academy

---


## 📫 Contato

LinkedIn:
https://www.linkedin.com/in/lúcio-fábio-barbosa

GitHub:
https://github.com/lucio-barbosa/Lucio-Fabio-Engenheiro-de-Dados

Email: engenheirodedadosluciofabio@gmail.com


```
