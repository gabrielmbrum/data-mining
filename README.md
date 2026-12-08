# Mineração de Dados — PPGCC / UNESP

Repositório da disciplina de **Mineração de Dados** do Programa de Pós-Graduação em Ciência da Computação (PPGCC) da Universidade Estadual Paulista (UNESP), ministrada pela Profa. Dra. Veronica Oliveira de Carvalho.

**Aluno / Autor:** Gabriel Martins Brum

---

## 🏆 Projeto Final

### [Caracterização de Padrões de Depreciação Automotiva sob a Transição Energética](projeto/README.md)

O projeto final investiga a dinâmica de desvalorização veicular no Brasil a partir de microdados da base pública fipeX (+9,2 milhões de registros), confrontando a taxa de retenção de veículos elétricos (BEVs) e a combustão por meio de técnicas de **Reshaping de Séries Temporais em Imagens 2D (GASF/GADF/MTF)**, **Redução Dimensional via PCA**, **Agrupamento Não Supervisionado (K-Means++ e DBSCAN)** e **Inferência Causal por ANOVA Two-Way**.

👉 **[Acesse o README Completo do Projeto (em formato de artigo)](projeto/README.md)**

---

## 📂 Estrutura do Repositório

```
├── projeto/               # Projeto final da disciplina
│   ├── README.md          # Artigo completo com fundamentação, métodos, resultados e How-To-Run
│   ├── assets/            # Bases de dados históricas (fipeX em .parquet e .csv)
│   ├── docs/              # Artigo em LaTeX (IEEE conference), relatórios e roteiro dos slides
│   ├── output/            # Gráficos, métricas consolidadas, matrizes 2D e clusters gerados
│   ├── src/               # Código-fonte Python (pré-processamento, EDA, encoding 2D, clustering, ANOVA)
│   └── study/             # Materiais de estudo e revisão conceitual/matemática
│       ├── fundamentacao_matematica_distancias.md  # Formulação detalhada: Euclidiana vs. DTW (DBA)
│       └── plano_de_estudos_revisao.md             # Plano de estudos em 6 módulos e simulado de banca
│
├── slides/                # Slides oficiais da apresentação final em PDF
│   └── Caracterização de Padrões de Depreciação Automotiva sob a Transição Energética.pdf
│
├── aula01/                # Atividades e materiais da Aula 01
├── aula02/                # Atividades e materiais da Aula 02
├── aula03/                # Atividades e materiais da Aula 03
├── book-notes/            # Anotações do livro-texto de Mineração de Dados (Tan et al.)
└── refs/                  # Artigos de referência científica da literatura
```

---

## 🚀 Como Executar o Projeto

Para reproduzir os experimentos do projeto final:

```bash
cd projeto
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt # ou: pip install polars numpy matplotlib scikit-learn tslearn scipy statsmodels
python src/main.py
python src/eval_fuel_vs_price.py
```

Consulte o [README do Projeto](projeto/README.md) para instruções detalhadas sobre cada etapa do pipeline e visualização das saídas.
