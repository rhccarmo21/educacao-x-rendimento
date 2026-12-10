# Education and Earnings

## Project overview

Education and socioeconomic outcomes in Brazilian municipalities.

## Research or development question

How are schooling, earnings and employment associated?

## Objectives and proposed methodology

Compare municipal indicators and assess confounding and ecological inference limits.

## Data and evidence

Source versions, access conditions, variable definitions and provenance must be recorded before analytical claims are made.

## Repository structure

The local laboratory baseline reserves `data/`, `src/`, `notebooks/`, `scripts/`, `tests/`, `docs/` and `reports/`. Existing project-specific directories may coexist. Empty directories may not appear in Git.

## Reproducibility and limitations

Execution instructions, dependencies, data availability and validation results require confirmation against the selected code revision. No new results or verified execution are claimed by this documentation update.

## Project status

Documented project scope — implementation and reproducibility not independently verified in this editorial pass.

## Licensing

Consult the applicable repository license and third-party data terms; this README grants no additional rights.

---

## Historical project documentation

The following material reproduces the previously published README in its original language. It records historical project descriptions, methods, reported results and execution instructions, not a new validation. Where it conflicts with the current overview, the discrepancy remains open for project-level review. Historical claims, links, commands and dependencies have not been independently verified.

# 🎓 Educação x Rendimento  
Análise da correlação entre **escolaridade** e **indicadores socioeconômicos** nos municípios brasileiros, explorando como o nível educacional impacta renda, empregabilidade e outros aspectos sociais.

---

## 🎯 Objetivo  
- 📚 Investigar a relação entre educação formal e condições socioeconômicas;  
- 📈 Identificar padrões regionais e desigualdades associadas à escolaridade;  
- 🧭 Apoiar o planejamento de políticas públicas com foco em educação e redução de desigualdades.

---

## 🧰 Tecnologias e Ferramentas  
- 🐍 Python (Pandas, NumPy, Seaborn, Plotly, Statsmodels)  
- 📊 Jupyter Notebooks  
- 🔍 Análise estatística e correlação multivariada  
- 📂 Dados do IBGE, INEP, RAIS, PNAD Contínua  
- 🔗 Git e GitHub

---

## 📁 Estrutura do Projeto educacao-x-rendimento/

├── data/ # Dados brutos e tratados

├── notebooks/ # Notebooks com análises

├── src/ # Funções auxiliares e scripts

├── preprocessing/ # Limpeza e transformação dos dados

├── outputs/ # Gráficos, relatórios e tabelas

├── analise/ # Interpretações e insights

├── docs/ # Documentação complementar

├── tests/ # Testes de validação

├── README.md # Este arquivo

├── requirements.txt # Dependências do projeto

├── .gitignore # Arquivos ignorados pelo Git

└── LICENSE # Licença do projeto



---

## 📊 Fontes de Dados  
- 📌 IBGE – PNAD Contínua, Censo Demográfico  
- 📚 INEP – Censo Escolar  
- 💼 RAIS – Relação Anual de Informações Sociais  
- 📈 Dados abertos sobre indicadores municipais

---

## 🔍 Possíveis Perguntas de Pesquisa  
- Qual o impacto do nível de escolaridade na renda média dos municípios?  
- A taxa de analfabetismo influencia o desemprego regional?  
- Existe relação entre IDEB e renda per capita municipal?  
- Como variam os efeitos da escolaridade entre diferentes regiões do país?

---

## 📌 Status do Projeto  
🟢 Em desenvolvimento

---

## 📄 Licença  
Este projeto está licenciado sob os termos da **MIT License**.
