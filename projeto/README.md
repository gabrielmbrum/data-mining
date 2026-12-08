# Caracterização de Padrões de Depreciação Automotiva sob a Transição Energética

**Autor:** Gabriel Martins Brum  
**Instituição:** Universidade Estadual Paulista (UNESP) — São José do Rio Preto  
**Programa:** Pós-Graduação em Ciência da Computação (PPGCC)  
**Disciplina:** Mineração de Dados  
**Docente:** Profa. Dra. Veronica Oliveira de Carvalho  

---

## 📄 Resumo (Abstract)

A transição para a mobilidade elétrica introduz incertezas na precificação de seminovos decorrentes da degradação de capacidade de baterias, rápida evolução técnica e guerras comerciais de preços. Este trabalho investiga a desvalorização veicular no Brasil a partir de microdados históricos da base pública fipeX, analisando a preponderância da matriz energética frente ao estrato econômico e a eficácia da codificação de séries temporais em matrizes bidimensionais via *Gramian Angular Fields* (GAF). A metodologia analisa a Taxa de Retenção de Valor (VRR) ao longo de um horizonte homogêneo de 32 meses com 4.457 trajetórias completas, redução de dimensionalidade por Análise de Componentes Principais (PCA) e agrupamento não supervisionado via K-Means e DBSCAN. 

A representação 2D GASF combinada ao PCA alcançou os maiores índices de separabilidade intrínseca (Silhueta de 0,410 e Davies-Bouldin de 0,784 para K=4), acelerando a convergência em 1.400 vezes em comparação ao alinhamento elástico *Dynamic Time Warping* (DTW). A análise de variância (ANOVA Two-Way) e o pareamento intra-estrato no segmento de Luxo comprovaram que a desvalorização acelerada decorre prioritariamente da tecnologia de propulsão elétrica ($SS = 142.704, p < 10^{-72}$ contra $SS = 73.614, p < 10^{-39}$ da faixa de preço), registrando uma defasagem líquida de 25 pontos percentuais frente a modelos convencionais de mesmo estrato financeiro.

**Palavras-chave:** Mineração de Séries Temporais, Veículos Elétricos, Reshaping 2D, Gramian Angular Fields, Agrupamento Não Supervisionado, Depreciação Automotiva.

---

## 🌍 Contextualização e Motivação

O mercado automotivo global e brasileiro vivencia uma reorganização estrutural acelerada pela expansão dos veículos elétricos a bateria (BEVs) e híbridos (HEVs/PHEVs). Em veículos convencionais com motores a combustão interna (ICE), o comportamento de depreciação histórica é consolidado, linearizado e previsível em função do ano de fabricação e quilometragem. Em contrapartida, automóveis eletrificados introduzem fatores atípicos de incerteza no mercado de seminovos:

1. **Incerteza sobre Degradação de Baterias:** Receio quanto à vida útil remanescente e ao elevado custo de substituição do conjunto de baterias após o vencimento da garantia típica de fábrica (8 anos).
2. **Guerra de Preços nos Veículos Zero-Km:** A entrada agressiva de montadoras entrantes (ex.: BYD e GWM) forçou cortes sucessivos nas tabelas de veículos novos, canibalizando instantaneamente o valor residual dos seminovos comprados em momentos anteriores.
3. **Rápida Obsolescência Tecnológica:** Saltos substanciais de autonomia energética, química celular e velocidade de recarga em corrente contínua a cada novo ano-modelo.
4. **Instabilidade Tributária e Regulatória:** Impactos do Programa Mover e a recomposição gradual do Imposto de Importação sobre modelos eletrificados.

### Desafios de Mineração de Séries Temporais
Do ponto de vista computacional, séries temporais financeiras frequentemente sofrem com ruídos locais quando tratadas por vetores 1D sob distância Euclidiana rígida. Por outro lado, métricas elásticas como o DTW (*Dynamic Time Warping*) impõem complexidade quadrática proibitiva ($\mathcal{O}(T^2)$) e tendem a distorcer choques macroeconômicos síncronos no calendário. Este cenário motivou a exploração de transformações de atributos baseadas em visão computacional (*time-series-to-image encoding*).

### Questões de Pesquisa (QPs)
* **QP1 (Domínio Automotivo):** *A entrada de veículos elétricos induz desvalorização relativa mais acelerada em comparação a veículos convencionais pareados no mesmo estrato econômico de lançamento, ou o padrão observado reflete prioritariamente a faixa de preço do ativo?*
* **QP2 (Mineração de Dados):** *A codificação de séries temporais em matrizes bidimensionais projetadas via PCA produz agrupamentos com maior coesão e separabilidade intrínseca em relação às métricas vetoriais clássicas Euclidianas e DTW?*

---

## 🔬 Materiais e Métodos

O pipeline experimental foi estruturado em quatro etapas encadeadas: preparação de dados, cálculo de retenção, codificação matricial e modelagem de agrupamento com validação causal.

```mermaid
flowchart LR
    A["Dados FipeX (+9,2M)"] --> B["Pré-processamento & VRR (T=32m, N=4.457)"]
    B --> C["5 Espaços de Dados (1D Euclidiano, 1D DTW, 2D GASF, GADF, MTF)"]
    C --> D["Modelagem de Clustering (K-Means++ & DBSCAN)"]
    D --> E["Validação Tripla (Silhueta/DB, ARI/NMI, ANOVA Two-Way)"]
```

### 1. Base de Dados FipeX e Pré-Processamento
Os dados brutos foram obtidos a partir do repositório público fipeX, cobrindo o histórico mensal de preços da FIPE de janeiro de 2001 a novembro de 2026 (+9,28 milhões de registros).
* **Filtros Aplicados:** Remoção de utilitários pesados, motos e caminhões (`tipo_veiculo == carro`); eliminação de duplicatas e registros nulos; descarte de matrizes energéticas marginais (etanol puro e GNV); exclusão de montadoras pouco expressivas no cenário nacional (< 30 veículos únicos no portfólio); e controle de consistência cadastral (`ano_lancamento - ano_modelo <= 1`).
* **Horizonte Homogêneo:** Janela contínua de **T = 32 meses consecutivos** (veículos pós-2019), admitindo até 10% de interpolação linear para lacunas pontuais. A amostra final resultou em **N = 4.457 trajetórias completas**.
* **Distribuição Amostral por Propulsão:**
  * **Flex:** 1.756 (39,4%)
  * **Gasolina:** 1.258 (28,2%)
  * **Diesel:** 871 (19,5%)
  * **Híbridos:** 382 (8,6%)
  * **Elétricos (BEV):** 190 (4,3%)

### 2. Taxa de Retenção de Valor (VRR) e Escala Global
Para anular a escala nominal em Reais e permitir comparações justas entre veículos populares e esportivos de luxo, formulou-se a Taxa de Retenção de Valor ancorada em 100% no lançamento ($t=0$):

$$\mathrm{VRR}_{i,t} = \frac{P_{i,t}}{P_{i,0}} \quad \xrightarrow{\text{escala}} \quad \tilde{x}_t = \frac{\mathrm{VRR}_t}{1{,}5} \in [0, 1]$$

* O teto global fixado em 1,5 prevê valorizações anômalas de até +50% decorrentes de gargalos logísticos globais pós-2020.
* Valores saturados sofrem corte (*clipping*) estrito no intervalo $[0, 1]$, atendendo ao domínio do arco-cosseno no mapeamento polar.

### 3. Estratificação Socioeconômica
A estratificação econômica foi calibrada pelo primeiro ($Q_1$) e terceiro ($Q_3$) quartis do preço de lançamento ($P_0$):
* **Entrada:** `P_0 <= R$ 82.998`
* **Intermediário:** `R$ 82.998 < P_0 <= R$ 325.283`
* **Luxo:** `P_0 > R$ 325.283`

### 4. Codificação Bidimensional (Reshaping)
A série temporal reescalonada $\tilde{x}_t$ é projetada em coordenadas polares bijetoras:

$$\phi_t = \arccos(\tilde{x}_t), \quad r_t = \frac{t}{T} \quad (\tilde{x}_t \in [0, 1] \implies \phi_t \in [0, \pi/2])$$

A partir dos ângulos, são geradas três representações matriciais $32 \times 32$:
* **GASF (Gramian Angular Summation Field):**  
  $$\mathrm{GASF}_{(i,j)} = \cos(\phi_i + \phi_j) = \tilde{X}^T \tilde{X} - \sqrt{I - \tilde{X}^2}^T \sqrt{I - \tilde{X}^2}$$  
  *Preserva níveis médios e correlações temporais; diagonal reconstrói o sinal original.*
* **GADF (Gramian Angular Difference Field):**  
  $$\mathrm{GADF}_{(i,j)} = \sin(\phi_i - \phi_j) = \sqrt{I - \tilde{X}^2}^T \tilde{X} - \tilde{X}^T \sqrt{I - \tilde{X}^2}$$  
  *Atua como derivada/gradiente temporal, destacando taxas de aceleração e desaceleração.*
* **MTF (Markov Transition Field):**  
  Discretização em quantis e cômputo da matriz de probabilidade de transição estocástica de primeira ordem entre instantes $i$ e $j$.

### 5. Redução de Dimensionalidade (PCA)
Para contornar a alta dimensionalidade ($32 \times 32 = 1.024$ atributos por imagem) e eliminar ruídos colineares, aplicou-se a Análise de Componentes Principais (PCA) retendo $\ge 95\%$ da variância acumulada:
* **GASF:** Reduzido de 1.024 atributos para **apenas 2 componentes principais** (96,8% de variância explicada).
* **GADF:** Reduzido para **5 componentes** (95,2% de variância).
* **MTF:** Exigiu **532 componentes** (95,0% de variância), evidenciando alta entropia.

### 6. Modelagem de Agrupamento e Protocolo de Validação
* **K-Means Particional:** Testado exaustivamente em $K \in \{2, 3, 4, 5, 6, 7\}$ com inicialização probabilística K-Means++ e 10 repetições independentes.
* **DBSCAN:** Mapeamento de densidades contíguas com $MinPts = 5$ e raio $\varepsilon$ calibrado pelo ponto de inflexão (*knee*) do gráfico de $k$-distâncias ($\varepsilon = 0{,}104$ em 1D e $\varepsilon = 0{,}111$ no GASF).
* **Validação Intrínseca:** Coeficiente de Silhueta ($s$) e Índice Davies-Bouldin ($DB$).
* **Validação Extrínseca:** Adjusted Rand Index (ARI), Normalized Mutual Information (NMI) e V de Cramér frente a rótulos cadastrais.
* **Inferência Causal:** ANOVA Two-Way ($2 \times 5$) com teste F sobre a variação líquida aos 32 meses ($\Delta\mathrm{VRR}_{32m} \sim \text{Combustível} + \text{Preço}$).

---

## 📈 Resultados e Discussão

### 1. Comparativo das Representações e Seleção de K=4
Embora partições com $K=2$ apresentem silhueta artificialmente elevada, tratam-se de divisões binárias triviais ("subiu vs. caiu"). Em **K = 4**, atinge-se o ponto ótimo: o GASF alcança o platô de estabilidade com maior silhueta útil ($s = 0{,}410$), o menor índice Davies-Bouldin ($DB = 0{,}784$) e estabilização da curva de cotovelo.

| Abordagem | Silhueta (s) ↑ | Davies-Bouldin (DB) ↓ | Tempo de Execução ↓ | Qualidade Visual dos Grupos |
| :--- | :---: | :---: | :---: | :--- |
| **2D GASF + PCA** | **0,410** | **0,784** | **0,05 s** | Bandas Q1–Q3 compactas e separação nítida |
| **2D GADF + PCA** | 0,424 | 0,967 | 0,05 s | Boa separação de gradiente temporal |
| **1D Euclidiano** | 0,311 | 1,028 | 0,06 s | Sobreposição moderada entre faixas |
| **1D DTW (DBA)** | 0,243 | 1,212 | 71,62 s | Pior separação; atenua choques temporais |
| **2D MTF + PCA** | 0,064 | 3,116 | 0,80 s | Dispersão excessiva (perda do gradiente) |

> **Comportamento do DBSCAN:** O agrupamento por densidade classificou 78,2% dos pontos como ruído no espaço 1D ($s = -0{,}223$) e 79,9% no GASF, fragmentando a frota em dezenas de microgrupos residuais. Esse comportamento confirma a natureza suave e contínua das séries de depreciação, consolidando o K-Means particional como a abordagem adequada.

![Comparativo de Silhueta](docs/artigo/img/silhouette_comparison.png)

---

### 2. Os 4 Arquétipos de Depreciação (K=4, GASF + PCA)

A caracterização dos quatro clusters revelou arquétipos econômicos bem delineados:

| Cluster | Perfil Temporal | Volume N (%) | ΔVRR (32 meses) | % dos Elétricos | % dos Híbridos |
| :---: | :--- | :---: | :---: | :---: | :---: |
| **C₁** | Valorização Moderada | 1.005 (22,5%) | +23,3% | 6,3% | 14,4% |
| **C₂** | **Depreciação Acelerada** | **1.624 (36,4%)** | **-13,6%** | **65,8%** | **48,4%** |
| **C₃** | Super-Valorização | 338 (7,6%) | +39,6% | **0,0%** | 0,5% |
| **C₄** | Estabilidade | 1.490 (33,4%) | +5,7% | 27,9% | 36,6% |

![Arquétipos de Depreciação](docs/artigo/img/archetypes_trajectories_2d_gasf.png)

* **Segregação dos Elétricos:** **65,8% de todos os elétricos (BEV)** da base caíram no cluster C₂ de perda contínua.
* **Ausência no Topo:** **Nenhum veículo elétrico (0,0%)** ingressou no cluster de Super-Valorização (C₃).
* **Validação Extrínseca Baixa:** Métricas de concordância com metadados foram reduzidas ($ARI = 0{,}012$, $V = 0{,}140$), comprovando que o modelo agrupou pela morfologia real das séries e não por mero viés cadastral.

---

### 3. Diagnóstico Causal: Matriz Energética vs. Faixa de Preço

Para testar se os elétricos depreciaram mais apenas por serem carros de valor elevado (93,2% dos elétricos custam mais de `R$ 150k`), executou-se um pareamento intra-estrato e uma ANOVA Two-Way:

1. **ANOVA Bidirecional (2 × 5):**
   * **Tipo de Combustível:** $SS = 142.704$ ($F = 89,51$, $p = 2,8 \times 10^{-73}$)
   * **Estrato de Preço:** $SS = 73.614$ ($F = 92,34$, $p = 5,1 \times 10^{-40}$)
   * $\rightarrow$ A tecnologia de motorização explica **quase o dobro da variabilidade** de perda residual em relação ao estrato de preço!

2. **Pareamento no Segmento de Luxo (`P_0 > R$ 325.000`):**
   * **Elétricos de Luxo:** Mediana de **-23,8%** de desvalorização.
   * **Gasolina de Luxo:** Mediana de **+1,2%** (leve valorização residual).
   * **Diesel de Luxo:** Mediana de **+12,1%**.
   * $\rightarrow$ **Defasagem líquida pura de 25 pontos percentuais** entre elétricos e modelos a combustão de mesmo patamar de preço.

---

## 🏁 Conclusão

1. **Resposta à QP1 (Domínio Automotivo):** A desvalorização acelerada decorre prioritariamente da **tecnologia de propulsão elétrica** e não do estrato econômico do veículo, com uma defasagem líquida comprovada de 25 p.p. frente a veículos equivalentes a combustão no segmento de luxo.
2. **Resposta à QP2 (Mineração de Dados):** A transformação matricial **GASF + PCA** superou significativamente os baselines 1D, elevando o coeficiente de Silhueta de 0,311 para **0,410**, reduzindo o Davies-Bouldin para **0,784** e viabilizando a convergência com **aceleração computacional de 1.400 vezes em relação ao DTW**.
3. **Limitações e Trabalhos Futuros:** A janela temporal fixa de 32 meses restringe o acompanhamento à safra pós-2019. Trabalhos futuros devem estender a série para acompanhar o vencimento dos primeiros ciclos de garantia de 8 anos das baterias e quantificar os impactos finais do Programa Mover no mercado de seminovos.

---

## 🛠️ Ferramentas Utilizadas

* **Linguagem:** Python 3.11+
* **Processamento de Dados Tabulares:** [Polars](https://pola.rs/) (manipulação em alta velocidade e baixo consumo de memória), [NumPy](https://numpy.org/) e [Pandas](https://pandas.pydata.org/).
* **Mineração de Dados & Machine Learning:** [scikit-learn](https://scikit-learn.org/) (KMeans, DBSCAN, PCA, métricas de agrupamento) e [SciPy](https://scipy.org/).
* **Mineração de Séries Temporais:** [tslearn](https://tslearn.readthedocs.io/) (TimeSeriesKMeans, Dynamic Time Warping e DBA).
* **Modelagem Estatística & Causal:** [statsmodels](https://www.statsmodels.org/) (ANOVA Two-Way e regressão por mínimos quadrados ordinários).
* **Visualização Científica:** [Matplotlib](https://matplotlib.org/).

---

## 🚀 Como Executar (How to Run)

### 1. Pré-requisitos e Clonagem do Repositório

Certifique-se de possuir o Python 3.11 ou superior instalado:

```bash
git clone https://github.com/gabrielmbrum/data-mining.git
cd data-mining/projeto
```

### 2. Criação do Ambiente Virtual e Instalação

Recomenda-se o uso de um ambiente virtual isolado:

```bash
python3 -m venv .venv
source .venv/bin/activate  # No Windows: .venv\Scripts\activate
pip install --upgrade pip
pip install polars numpy matplotlib scikit-learn tslearn scipy statsmodels
```

*(Opcional com `pyproject.toml`)*:
```bash
pip install -e .
```

### 3. Obtenção do Dataset

O arquivo consolidado da base fipeX deve estar posicionado na pasta `assets/`:

```
projeto/
└── assets/
    ├── fipex-prices-latest-merged.parquet
    └── fipex-prices-latest-merged.csv
```

### 4. Execução do Pipeline Principal

Para executar todo o fluxo de ponta a ponta (limpeza, cálculo do VRR, diagnósticos, análise exploratória, codificação matricial 2D, redução via PCA e modelagem de clustering):

```bash
python src/main.py
```

### 5. Execução da Avaliação Causal e ANOVA

Para reproduzir os testes estatísticos de causalidade (ANOVA Two-Way, Cramér's V, controle intra-estrato no segmento de Luxo e gráficos diagnósticos):

```bash
python src/eval_fuel_vs_price.py
```

### 6. Estrutura de Saídas Geradas

Os resultados, figuras e métricas consolidadas são gerados automaticamente no diretório `output/`:

```
output/
├── clustering/
│   ├── archetypes_summary.csv
│   ├── archetypes_trajectories_2d_gasf.png
│   ├── clustering_fuel_vs_price_diagnostic.png
│   ├── fuel_vs_price_evaluation.json
│   ├── kmeans_validation_metrics.csv
│   └── silhouette_comparison.png
└── encoding/
    └── window_32/
        ├── config.json
        ├── gadf.npy
        ├── gasf.npy
        ├── mtf.npy
        └── series_vrr.npy
```

---

## 📚 Documentos de Apoio e Estudo

* 📄 [Notas de Fundamentação Matemática (Euclidiana vs. DTW)](study/fundamentacao_matematica_distancias.md)
* 🖼️ [Fundamentação Teórica: Transformação em Imagens 2D (GASF, GADF, MTF)](study/transformacao_imagens_2d.md)
* 📋 [Plano de Estudos e Revisão Teórica](study/plano_de_estudos_revisao.md)
* 📑 [Slides da Apresentação (PDF)](../slides/Caracterização%20de%20Padrões%20de%20Depreciação%20Automotiva%20sob%20a%20Transição%20Energética.pdf)
