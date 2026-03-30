# 🏅 Data Lake - Análise de Medalhas Olímpicas (1896–2024)

Este repositório contém a implementação de um **Data Lake local** focado na consolidação e análise do quadro de medalhas dos Jogos Olímpicos, englobando dados históricos (desde 1896) e os dados recentes de Paris 2024.

O projeto utiliza a **Arquitetura Medalhão (Medallion Architecture)** para organizar o fluxo e o tratamento dos dados, garantindo rastreabilidade e qualidade desde a ingestão até a geração de relatórios.

---

## 🏛️ Arquitetura do Data Lake

Os dados fluem através de três camadas principais:

### 1. Zona RAW (Dados Brutos)

Pasta: `raw/`

* **Objetivo:** Armazenar os dados exatamente como foram extraídos de suas fontes originais. Esta zona é imutável.
* **Formatos comuns:** `.csv`, `.json`, `.gz`.
* **Conteúdo atual:** Dados históricos completos do quadro de medalhas e o consolidado de Paris 2024.

### 2. Zona BRONZE (Dados Limpos e Padronizados)

Pasta: `bronze/`

* **Objetivo:** Receber os dados da zona Raw, aplicar limpeza básica (remoção de colunas inúteis, renomeação padronizada, tratamento de valores nulos) e convertê-los para um formato de armazenamento otimizado para análise.
* **Formato padrão:** `.parquet`.
* **Conteúdo atual:** Tabelas históricas e de Paris 2024 limpas, além de um artefato de teste de integração (JOIN).

### 3. Zona GOLD (Dados de Negócio e Agregações)

Pasta: `gold/`

* **Objetivo:** Fornecer os dados prontos para o consumo final. Aqui os dados estão agregados, consolidados e respondem a perguntas de negócio específicas.
* **Conteúdo atual:** * `analise_medalhas/`: Contém a tabela final consolidada (`medalhas_summary.csv`) com a separação de medalhas de Verão, Inverno e Total Geral por país. Também inclui as visualizações em gráficos de barras (`.png`) dos Top 50 países.
  * `analise_genero/` e `analise_modalidades/`: Pastas reservadas para futuras expansões do projeto.

---

## 📂 Estrutura de Diretórios

```text
olympics-datalake/
│
├── README.md                 # Documentação principal do projeto
├── metadata_schema.json      # Schema de validação dos metadados
├── datalake_setup.ipynb      # Notebook responsável por orquestrar o pipeline
│
├── raw/                  
│   ├── historical_medals_tally.csv.gz
│   ├── historical_medals_tally.json
│   ├── paris_2024_total.csv
│   └── paris_2024_total.json
│
├── bronze/               
│   ├── historical_medals_cleaned.parquet
│   ├── historical_medals_cleaned.json
│   ├── paris_2024_medals.parquet
│   ├── paris_2024_medals.json
│   ├── integrated_flawed_results.parquet
│   └── integrated_flawed_results.json
│
└── gold/                 
    ├── analise_medalhas/
    │   ├── medalhas_summary.csv
    │   ├── plot_summer.png
    │   ├── plot_winter.png
    │   ├── plot_total.png
    │   └── metadata.json
    ├── analise_genero/       # (Placeholder)
    └── analise_modalidades/  # (Placeholder)
```
