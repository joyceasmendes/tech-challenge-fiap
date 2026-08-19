# Tech Challenge — Análise de Dados

## Sobre o projeto

Este projeto faz parte do Tech Challenge e tem como objetivo analisar os dados disponibilizados da Olist para identificar padrões, comportamentos e possíveis pontos de atenção na operação.

Nesta etapa, o foco está na **análise exploratória dos dados**, buscando entender o cenário.

---

## Objetivo da análise

Explorar os dados disponíveis e responder algumas perguntas relacionadas a:

- pedidos e status das entregas;
- prazos e atrasos logísticos;
- relação entre entrega e avaliação dos clientes;
- comportamento e recorrência dos clientes;
- atividade dos sellers;
- avaliações e comentários dos clientes.

A análise busca transformar os dados disponíveis em informações que possam apoiar as próximas etapas do projeto.

---

## Fonte dos dados

Os dados utilizados neste projeto são provenientes do **Brazilian E-Commerce Public Dataset by Olist**, disponibilizado publicamente no Kaggle.

O dataset contém informações de pedidos realizados na Olist entre 2016 e 2018, incluindo dados de clientes, pedidos, produtos, pagamentos, logística, sellers, localização e avaliações.

**Fonte:** [Brazilian E-Commerce Public Dataset by Olist — Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

Os arquivos de dados não foram versionados neste repositório. Eles devem ser disponibilizados localmente na pasta `data/` para execução do notebook.

---

## Estrutura do projeto

```text
.
├── notebooks/
│   └── 01_analise_exploratoria_olist.ipynb
│
├── data/
│   └── arquivos da base de dados
│
├── .gitignore
└── README.md