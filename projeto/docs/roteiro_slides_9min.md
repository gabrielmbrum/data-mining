# Roteiro Completo de Apresentação de Slides (12 Minutos)
**Projeto:** Caracterização de Padrões de Depreciação Automotiva sob a Transição Energética  
**Autor:** Gabriel Martins Brum | UNESP — Mineração de Dados  
**Distribuição de Tempo:**  
- **Introdução:** 3 min (já realizada previamente)  
- **Fundamentação Teórica:** 2 min (Slides 1 e 2)  
- **Materiais e Métodos:** 2.5 min (Slides 3 e 4)  
- **Resultados e Discussão:** 3.5 min (Slides 5, 6 e 7)  
- **Conclusão:** 1 min (Slide 8)  
- **Total da apresentação:** **12 minutos**

---

## Estrutura Geral dos 8 Slides (9 Minutos)

```
[00:00 - 03:00] INTRODUÇÃO (Contexto, Problema e Questões de Pesquisa) [3 min]
─────────────────────────────────────────────────────────────────────────────
[03:00 - 04:15] SLIDE 1: Fundamentação I — Conceitos-Chave e Fórmulas (VRR, Euclidiana vs. DTW, GASF, GADF, MTF)
[04:15 - 05:30] SLIDE 2: Fundamentação II — Espaços Latentes, Agrupamento e Validação
─────────────────────────────────────────────────────────────────────────────
[05:00 - 06:15] SLIDE 3: Materiais — Base fipeX, Amostragem e VRR
[06:15 - 07:30] SLIDE 4: Métodos — Pipeline de Transformação e Protocolo Experimental
─────────────────────────────────────────────────────────────────────────────
[07:30 - 08:45] SLIDE 5: Resultados I — Eficácia das Representações (GASF vs. 1D vs. DTW)
[08:45 - 10:00] SLIDE 6: Resultados II — Os 4 Arquétipos e Concentração dos Elétricos
[10:00 - 11:00] SLIDE 7: Discussão — Diagnóstico Causal: Combustível vs. Preço
─────────────────────────────────────────────────────────────────────────────
[11:00 - 12:00] SLIDE 8: Conclusão — Respostas às Hipóteses, Contribuições e Futuro
```

---

# BLOCO 1: FUNDAMENTAÇÃO TEÓRICA (2.5 min)

### Slide 1: Conceitos-Chave e Formulações Principais (VRR, Euclidiana vs. DTW, GASF, GADF e MTF)
* **Tempo sugerido:** 1m15s [03:00 → 04:15]
* **Objetivo:** Ensinar e formalizar matematicamente como cada uma das métricas e codificações funciona.
* **Layout do Slide:** Grade 2x2 ou 2 colunas com cards compactos contendo fórmula + intuição operacional.

#### Conteúdo em Tela:

1. **Taxa de Retenção de Valor (VRR) & Escala Global:**
   $$\mathrm{VRR}_{i,t} = \frac{P_{i,t}}{P_{i,0}} \quad \xrightarrow{\text{escala}} \quad \tilde{x}_t = \frac{\mathrm{VRR}_t}{1{,}5} \in [0, 1]$$
   * *O que faz:* Mede a razão entre o preço no mês $t$ e o preço de lançamento no mês zero ($t=0$). Ancora a trajetória em $100\%$ e elimina a escala monetária em reais.

2. **Medidas de Similaridade Temporal 1D (Linhas de Base):**
   * **Distância Euclidiana (Alinhamento Rígido $t_i \leftrightarrow t_i$):**
     $$d_{\mathrm{Euc}}(X, Y) = \sqrt{\sum_{t=1}^T (x_t - y_t)^2}$$
     * *O que faz:* Pareamento ponto a ponto estrito no tempo ($1 \leftrightarrow 1$). Sensível a variações de fase, porém preserva a sincronia exata de choques macroeconômicos exógenos.
   * **Dynamic Time Warping (DTW) — Alinhamento Elástico ($t_i \leftrightarrow t_j$):**
     $$D(i, j) = |x_i - y_j| + \min \big\{ D(i-1, j),\, D(i, j-1),\, D(i-1, j-1) \big\}$$
     * *O que faz:* Encontra o caminho de alinhamento ótimo não linear na matriz de distâncias acumuladas ($1 \leftrightarrow N$), permitindo associar picos e vales defasados, ao custo de complexidade $O(T^2)$.

3. **Mapeamento Polar & Campos Angulares de Gramian (GASF e GADF):**
   $$\phi_t = \arccos(\tilde{x}_t), \quad r_t = \frac{t}{T} \quad (\tilde{x}_t \in [0, 1] \implies \text{transformação bijetora})$$
   * **GASF (Soma Cosseno):** $\mathrm{GASF}_{(i,j)} = \cos(\phi_i + \phi_j) = \tilde{X}^T \tilde{X} - \sqrt{I - \tilde{X}^2}^T \sqrt{I - \tilde{X}^2}$  
     $\rightarrow$ *Preserva níveis médios e correlações temporais; diagonal $G_{ii} = \cos(2\phi_i)$ reconstrói a série original.*
   * **GADF (Diferença Seno):** $\mathrm{GADF}_{(i,j)} = \sin(\phi_i - \phi_j) = \sqrt{I - \tilde{X}^2}^T \tilde{X} - \tilde{X}^T \sqrt{I - \tilde{X}^2}$  
     $\rightarrow$ *Atua como derivada/gradiente temporal, destacando taxas instantâneas de variação da depreciação.*

4. **Markov Transition Field (MTF) — Dinâmica Estocástica:**
   $$M_{(i,j)} = W_{q_i, q_j} \quad (\text{com } W_{Q \times Q} \text{ sendo a matriz de transição de Markov entre quantis})$$
   * *O que faz:* Discretiza a série em $Q=8$ quantis e mapeia as probabilidades de transição de 1ª ordem entre cada par de instantes temporais $i$ e $j$.

* **Elemento Visual:** [`examples_fuel.png`](file:///home/brum/pos-graduacao/mineracao-de-dados/projeto/docs/artigo/img/examples_fuel.png) (mostra: Série VRR $\rightarrow$ GASF $\rightarrow$ GADF $\rightarrow$ MTF).

> **Texto de Apoio / Fala Sugerida (75s):**  
> *"Nesta fundamentação, estruturamos as formulações essenciais que sustentam o projeto.*  
> *Primeiro, a Taxa de Retenção de Valor (VRR): dividimos o preço no mês t pelo preço de lançamento no mês zero e reescalonamos para o intervalo [0, 1]. Isso ancora toda série em 100%, eliminando o valor em reais e permitindo comparar um carro popular a um esportivo.*  
> *Para mensurar a similaridade entre as séries unidimensionais, confrontamos duas métricas fundamentais: a Distância Euclidiana rígida, que compara estritamente cada mês t com t preservando a sincronia temporal dos choques de mercado; e o Dynamic Time Warping (DTW), que flexibiliza o eixo temporal permitindo um alinhamento elástico entre picos e vales defasados, embora ao custo de complexidade quadrática.*  
> *Para superar o alto custo do DTW e capturar padrões bidimensionais, adotamos o método de Wang e Oates: projetamos a série reescalonada em coordenadas polares, onde o valor vira o ângulo via arco-cosseno e o tempo vira o raio. Essa projeção é bijetora, ou seja, sem perda de informação.*  
> *A partir desses ângulos, formulamos três representações bidimensionais: o GASF, baseado na soma trigonométrica, que preserva correlações cruzadas e reconstrói o sinal na diagonal; o GADF, baseado na diferença seno, que atua como uma derivada temporal medindo acelerações da curva; e o MTF, que fatia a série em 8 quantis e calcula as probabilidades de transição de Markov de primeira ordem entre cada instante de tempo."*

---

### Slide 2: Conceitos Didáticos Complementares: Espaços Latentes, Agrupamento e Validação
* **Tempo sugerido:** 1m15s [04:15 → 05:30]
* **Objetivo:** Ensinar de forma didática os conceitos de redução dimensional (PCA), os dois paradigmas de clustering (K-Means vs. DBSCAN) e as métricas de validação (Silhueta, Davies-Bouldin e ANOVA).
* **Layout do Slide:** 3 blocos horizontais didáticos com fluxos de causa e efeito.

#### Conteúdo em Tela:

1. **PCA (Análise de Componentes Principais) — Redução Dimensional:**
   * *O que é:* Técnica não supervisionada de transformação linear ortogonal que projeta dados de alta dimensionalidade em um subespaço de menor dimensão, maximizando a variância retida.
   * *Mecânica Matemática (Como funciona):*
     1. **Centralização:** Subtrai a média de cada variável: $\tilde{X} = X - \mu$.
     2. **Matriz de Covariância:** $\Sigma = \frac{1}{N} \tilde{X}^T \tilde{X}$, medindo a dispersão conjunta e redundância entre atributos.
     3. **Decomposição Espectral:** $\Sigma v_k = \lambda_k v_k$, obtendo:
        * **Autovetores ($v_k$):** Definem as direções dos novos eixos ortogonais descorrelacionados (componentes principais).
        * **Autovalores ($\lambda_k$):** Quantificam a magnitude da variância explicada por cada eixo.
     4. **Projeção:** Ordenam-se os eixos por $\lambda_1 \ge \lambda_2 \ge \dots$ e projeta-se $Z = \tilde{X} V_p$, retendo apenas os $p$ primeiros componentes que acumulam a variância desejada (ex: $95\%$), eliminando ruídos colineares de alta frequência.

2. **Dois Paradigmas de Agrupamento:**
   * **K-Means++ (Baseado em Centróides):**
     * *Mecânica:* Itera entre associar cada ponto ao centróide mais próximo e recalcular o centróide pela média. Minimiza a Soma dos Erros Quadráticos:
       $$\mathrm{SSE} = \sum_{k=1}^K \sum_{x \in C_k} \|x - m_k\|^2$$
     * *Inicialização inteligente (K-Means++):* Sorteia centróides iniciais com probabilidade proporcional a $D(x)^2$, evitando convergência para mínimos locais ruins.
   * **DBSCAN (Baseado em Densidade):**
     * *Mecânica:* Agrupa pontos por vizinhança contígua de raio $\varepsilon$ exigindo pelo menos $MinPts$ vizinhos. Separa **Pontos Núcleo**, **Borda** e isola **Ruído (outliers)**. O parâmetro $\varepsilon$ é fixado pelo ponto de inflexão (*knee*) do gráfico de $k$-distâncias.

3. **Protocolo Didático de Validação:**
   * **Coeficiente de Silhueta ($s$):** Mede a qualidade intrínseca do grupo ponto a ponto ($\uparrow$ Maior é Melhor):
     $$s(i) = \frac{b(i) - a(i)}{\max(a(i),\, b(i))}, \quad s \in [-1, +1]$$
     * $a(i)$ = **Coesão:** distância média do ponto aos outros membros do seu grupo (*quanto menor, mais compacto*).
     * $b(i)$ = **Separação:** distância média ao cluster vizinho mais próximo (*quanto maior, mais isolado*).
   * **Índice Davies-Bouldin ($DB$):** Razão média entre a dispersão intra-cluster e a distância entre centróides ($\downarrow$ Menor é Melhor):
     $$DB = \frac{1}{K} \sum_{i=1}^K \max_{j \ne i} \left( \frac{\bar{d}_i + \bar{d}_j}{\|m_i - m_j\|} \right)$$
     * $\bar{d}_i$ = dispersão média dos pontos do cluster $C_i$ ao seu centróide $m_i$.
     * $\|m_i - m_j\|$ = distância euclidiana entre os centros dos clusters $C_i$ e $C_j$.
   * **ANOVA Two-Way (Inferência Causal):** Decompõe a soma dos quadrados ($SS_{\text{Total}} = SS_{\text{Combustível}} + SS_{\text{Preço}} + \dots$) para testar qual fator realmente comanda a variação líquida de retenção aos 32 meses ($\Delta \mathrm{VRR}_{32m}$).

> **Texto de Apoio / Fala Sugerida (75s):**  
> *"Neste segundo slide teórico, ensinamos os conceitos de redução dimensional, os algoritmos de clustering e a validação matemática.*  
> *Para tratar espaços de alta dimensionalidade sem sofrer com a 'maldição da dimensionalidade' ou variáveis altamente correlacionadas, utilizamos o PCA. Ele centraliza os dados, calcula a matriz de covariância para mensurar as correlações mútuas e decompõe essa matriz em autovetores e autovalores. Os autovetores fornecem novas direções ortogonais totalmente descorrelacionadas, enquanto os autovalores indicam quanta informação cada eixo carrega. Ao reter apenas os componentes que explicam 95% da variância acumulada, filtramos ruídos e preservamos a geometria essencial dos dados.*  
> *Em seguida, confrontamos dois paradigmas de agrupamento: o K-Means particional, que minimiza a soma dos erros quadráticos (SSE) com inicialização inteligente K-Means++ para escapar de mínimos locais, e o DBSCAN, que mapeia densidades contíguas separando pontos núcleo, bordas e ruídos via raio epsilon.*  
> *Por fim, a qualidade dos clusters é validada por duas métricas complementares: o Coeficiente de Silhueta local, que maximiza a coesão interna frente à separação do vizinho mais próximo, e o Índice Davies-Bouldin global, que minimiza a razão entre o espalhamento interno e o afastamento dos centróides. Já a ANOVA decompõe a variância total para isolar efeitos causais sobre o valor residual."*

---

# BLOCO 2: MATERIAIS E MÉTODOS (2.5 min)

### Slide 3: Materiais — Base de Dados FipeX e Preparação da Amostra
* **Tempo sugerido:** 1 min [05:00 → 06:00]
* **Objetivo:** Apresentar a fonte, critérios de inclusão, controle da Taxa de Retenção e estratos.
* **Layout do Slide:** Cards com números de impacto + Tabela resumida de classes.

#### Conteúdo em Tela:
1. **Filtros e Amostragem:**
   * Base pública FipeX ($9{,}28$ milhões de registros, $2001$ a $2026$).
   * Automóveis de passeio lançados a partir de **2019** ($\textit{ano\_modelo} \ge 2019$).
   * Janela temporal homogênea e contínua de **$T = 32$ meses** ($2{,}6$ anos de mercado).
   * Interpolação linear permitida até $10\%$ de faltantes (séries com lacuna $>10\%$ descartadas).
2. **Taxa de Retenção de Valor (VRR):**
   $$\mathrm{VRR}_{i,t} = \frac{P_{i,t}}{P_{i,0}} \quad (\text{Ancorada em } 100\% \text{ no mês } 0)$$
   * Normalização global com corte: $\tilde{x} = \mathrm{VRR} / 1{,}5 \in [0, 1]$.
3. **Distribuição Amostral ($N = 4.457$ trajetórias):**
   * **Flex:** $1.756$ ($39{,}4\%$) | **Gasolina:** $1.258$ ($28{,}2\%$) | **Diesel:** $871$ ($19{,}5\%$)
   * **Híbridos:** $382$ ($8{,}6\%$) | **Elétricos (BEV):** $190$ ($4{,}3\%$)
4. **Estratos de Preço de Lançamento ($P_0$):**
   * *Entrada:* $\le \text{R\$ } 83\text{k}$ | *Intermediário:* $\text{R\$ } 83\text{k} \text{ a } 325\text{k}$ | *Luxo:* $> \text{R\$ } 325\text{k}$

> **Fala Sugerida (60s):**  
> *"Extraímos da base histórica FipeX 4.457 trajetórias completas de automóveis lançados entre 2019 e 2026 com exatos 32 meses de acompanhamento contínuo. Esse recorte temporal é cirúrgico: captura a maturação de seminovo da frota eletrificada pós-pandemia. Para eliminar a escala monetária, calculamos a Taxa de Retenção de Valor (VRR) ancorada no preço de lançamento como 100%. A amostra contempla todos os combustíveis e segmenta os veículos pelos quartis de preço de entrada, criando as faixas de Entrada, Intermediário e Luxo."*

---

### Slide 4: Métodos — Pipeline Experimental e Espaços Comparados
* **Tempo sugerido:** 1.5 min [06:00 → 07:30]
* **Objetivo:** Apresentar a arquitetura metodológica completa e a bifurcação entre os espaços de dados comparados.
* **Layout do Slide:** O fluxograma horizontal ocupa o centro do slide (em tela cheia ou com legendas laterais).

#### Conteúdo em Tela / Elemento Visual Principal:
* **Fluxograma Horizontal TikZ em Página Inteira / Tela Cheia:** Arquivo [`pipeline_experimental.tex`](file:///home/brum/pos-graduacao/mineracao-de-dados/projeto/docs/relatorio/pipeline_experimental.tex).
  * **Etapa 1 (Entrada e Normalização):** $4.457$ trajetórias FipeX ($T=32$ meses), VRR $[0, 1]$ com *clipping* em $150\%$.
  * **Etapa 2 (Matriz dos 5 Espaços Experimentais):**
    * *Espaço 1 (1D Euclidiano):* Vetores brutos em $\mathbb{R}^{32}$ (alinhamento rígido $t_i \leftrightarrow t_i$).
    * *Espaço 2 (1D DTW):* Distâncias elásticas não lineares com centróides DBA.
    * *Espaço 3 (2D GASF + PCA):* Soma cosseno $32 \times 32 \rightarrow$ **2 componentes** ($96{,}8\%$ variância explicada).
    * *Espaço 4 (2D GADF + PCA):* Diferença seno $32 \times 32 \rightarrow$ **5 componentes** ($95{,}2\%$ variância).
    * *Espaço 5 (2D MTF + PCA):* Transições de Markov $Q=8 \rightarrow$ **532 componentes** ($95{,}0\%$ variância).
  * **Etapa 3 (Modelagem de Agrupamento):**
    * *K-Means Particional:* Avaliado nos 5 espaços com $K \in \{2, 3, 4, 5, 6, 7\}$, K-Means++ e 10 repetições.
    * *DBSCAN:* Baseado em densidade com $MinPts=5$ e $\varepsilon$ via joelho da curva de $k$-distâncias.
  * **Etapa 4 (Protocolo Triplo de Validação & Testes):**
    * *Validação Intrínseca:* Silhueta ($s$) e Davies-Bouldin ($DB$) para seleção da partição ótima ($K^* = 4$).
    * *Validação Extrínseca:* ARI, NMI e $V$ de Cramér frente a combustível e estrato de preço.
    * *Inferência Causal:* ANOVA Two-Way ($2 \times 5$, $\Delta \mathrm{VRR}_{32m} \sim \text{Combustível} + \text{Preço}$) e caracterização dos 4 Arquétipos.

> **Fala Sugerida (90s):**  
> *"Como sintetizado no fluxograma metodológico, nosso protocolo experimental bifurca as 4.457 séries de VRR em cinco espaços de dados distintos para uma comparação exaustiva.*  
> *Mantemos duas linhas de base unidimensionais: o vetor euclidiano bruto em R32 e o DTW elástico com centróides DBA. Para o domínio bidimensional, codificamos cada série em imagens de textura 32 por 32 e aplicamos o PCA retendo 95% da variância: o GASF foi comprimido para 2 componentes, o GADF para 5 e o MTF para 532 componentes.*  
> *Todos esses cinco espaços alimentaram o K-Means particional, testado exaustivamente de K=2 a 7 com dez inicializações inteligentes K-Means++, além do DBSCAN para controle de densidades e ruídos.*  
> *Por fim, aplicamos um protocolo de validação em três frentes: métricas intrínsecas de Silhueta e Davies-Bouldin para definir a partição ótima em K=4; métricas extrínsecas como ARI e V de Cramér para checar que os clusters não são meras cópias cadastrais; e a ANOVA bidirecional para isolar formalmente a primazia da matriz energética sobre a desvalorização veicular."*

---

# BLOCO 3: RESULTADOS E DISCUSSÃO (3.5 min)

### Slide 5: Resultados I — Eficácia das Representações e Escolha de K=4
* **Tempo sugerido:** 1 min [07:30 → 08:30]
* **Objetivo:** Justificar matematicamente a escolha de $K=4$ e confrontar visualmente como cada abordagem (1D Euclidiano, DTW e 2D GASF) particionou as séries.
* **Layout do Slide:** Duas colunas visuais:
  * *Coluna Esquerda:* Gráfico de Silhueta (`silhouette_comparison.png`) + Tabela com métricas estruturais e tempos.
  * *Coluna Direita:* Comparativo visual das trajetórias e dispersão dos clusters (Euclidiano vs. DTW vs. GASF).

#### Conteúdo em Tela:
1. **Justificativa da Escolha de $K=4$:**
   * Embora $K=2$ tenha silhueta numericamente alta, trata-se de uma divisão binária trivial ("subiu vs. caiu").
   * Em **$K=4$**, a curva de Silhueta do GASF atinge um **platô de estabilidade ótimo ($s = 0,410$)**, o Davies-Bouldin atinge o menor valor ($DB = 0,784$) e a inércia (SSE) desacelera, revelando os 4 arquétipos econômicos reais.

2. **Tabela de Desempenho Comparativo do K-Means ($K=4$):**

| Abordagem | Silhueta ($s$) $\uparrow$ | Davies-Bouldin ($DB$) $\downarrow$ | Tempo de Execução $\downarrow$ | Qualidade Visual dos Grupos |
| :--- | :---: | :---: | :---: | :--- |
| **2D GASF + PCA** | 0,410 | **0,784** | **0,05 s** | Bandas Q1--Q3 compactas e separação nítida |
| 2D GADF + PCA | **0,424** | 0,967 | 0,05 s | Boa separação de gradiente temporal |
| 1D Euclidiano | 0,311 | 1,028 | 0,06 s | Sobreposição de faixas e dispersão moderada |
| 1D DTW (DBA) | 0,243 | 1,212 | 71,62 s | Pior separação; atenua choques temporais |
| 2D Multicanal + PCA | 0,200 | 1,502 | 0,24 s | Dispersão intermediária com alta dimensionalidade |
| 2D MTF + PCA | 0,064 | 3,116 | 0,80 s | Dispersão excessiva (perda do gradiente) |

3. **Tabela de Desempenho Comparativo do DBSCAN ($MinPts = 5$):**

| Abordagem | $\varepsilon$ (Eps) | Clusters | Ruído / Outliers (\%) | Silhueta ($s$)* $\uparrow$ | Davies-Bouldin ($DB$)* $\downarrow$ | Tempo $\downarrow$ | Diagnóstico Prático |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **2D GASF + PCA** | $0{,}111$ | 68 | 3.560 (**$79{,}9\%$**) | **$+0{,}212$** | **$0{,}587$** | **$0{,}06$ s** | Único com silhueta positiva; isola núcleos densos |
| 2D GADF + PCA | $0{,}322$ | 38 | 3.510 (**$78{,}8\%$**) | $-0{,}178$ | $0{,}918$ | $0{,}07$ s | Alta sobreposição entre micro-clusters |
| 1D Euclidiano | $0{,}104$ | 39 | 3.484 (**$78{,}2\%$**) | $-0{,}222$ | $1{,}049$ | $0{,}09$ s | Silhueta negativa; fragmentação excessiva |
| 2D Multicanal + PCA | $3{,}989$ | 35 | 3.447 (**$77{,}3\%$**) | $-0{,}004$ | $1{,}468$ | $0{,}43$ s | Separação neutra com alta dispersão |
| 2D MTF + PCA | $3{,}787$ | 15 | 3.644 (**$81{,}8\%$**) | $-0{,}018$ | $1{,}578$ | $0{,}73$ s | Maior descarte; perda do gradiente contínuo |

*\*Métricas intrínsecas calculadas sobre os pontos válidos dos clusters (excluindo os ruídos).*

* **Conclusão Metodológica:** Em todas as representações, o DBSCAN descartou entre $77\%$ e $82\%$ da frota como ruído, comprovando empiricamente que as séries temporais de desvalorização formam um **contínuo com densidade variável** e sem vazios espaciais. Esse descarte maciço inviabilizaria a segmentação de mercado, justificando a superioridade prática do K-Means particional.

4. **Elementos Visuais no Slide:**
   * **Gráfico 1 (Seleção de K):** [`silhouette_comparison.png`](file:///home/brum/pos-graduacao/mineracao-de-dados/projeto/docs/artigo/img/silhouette_comparison.png) — destaca a dominância contínua da curva verde (GASF) sobre o 1D e DTW em todos os $K$.
   * **Gráfico 2 (Confronto de Agrupamentos):** Colocar lado a lado as miniaturas das trajetórias de [`archetypes_trajectories_1d_euclidean.png`](file:///home/brum/pos-graduacao/mineracao-de-dados/projeto/output/clustering/archetypes_trajectories_1d_euclidean.png), [`archetypes_trajectories_1d_dtw.png`](file:///home/brum/pos-graduacao/mineracao-de-dados/projeto/output/clustering/archetypes_trajectories_1d_dtw.png) e [`archetypes_trajectories_2d_gasf.png`](file:///home/brum/pos-graduacao/mineracao-de-dados/projeto/output/clustering/archetypes_trajectories_2d_gasf.png).

> **Texto de Apoio / Fala Sugerida (65s):**  
> *"Neste primeiro slide de resultados, respondemos à segunda questão de pesquisa: qual espaço gera os melhores agrupamentos e por que escolhemos K=4?*  
> *Olhando o gráfico de Silhueta à esquerda, notamos que divisões com K=2 ou 3 são excessivamente simplistas — dividem o mercado apenas em quem valorizou e quem depreciou. Em K=4 encontramos o ponto de inflexão ideal: a representação GASF atinge a maior silhueta útil (0,410) e o menor índice Davies-Bouldin (0,784).*  
> *Para confrontar os paradigmas, testamos também o DBSCAN em todas as cinco representações. Como sintetizado na tabela, o DBSCAN descartou entre 77% e 82% de toda a frota como ruído e fragmentou o restante em dezenas de micro-clusters. Isso comprova que as trajetórias de depreciação formam um contínuo espacial e não ilhas isoladas. Curiosamente, mesmo no DBSCAN o GASF foi o único espaço com silhueta positiva (+0,212) e menor Davies-Bouldin (0,587), mas o descarte inviabilizaria traçar o panorama geral, confirmando a necessidade do K-Means particional.*  
> *Agora, comparem visualmente as três abordagens à direita: o vetor 1D euclidiano apresenta grande sobreposição entre as faixas interquartis. O DTW, além de ser computacionalmente inviável levando mais de 70 segundos, distorceu os choques sincronizados de mercado e teve a pior silhueta (0,243). Já o espaço 2D GASF com PCA convergiu em apenas 0,05 segundos — mil e quatrocentas vezes mais rápido — e produziu envelopes interquartis muito mais limpos, isolando perfeitamente a trajetória de perda contínua onde os elétricos se concentram."*

---

### Slide 6: Arquétipos de Depreciação e o Destino dos Elétricos
* **Tempo sugerido:** 1.25 min [08:30 → 09:45]
* **Objetivo:** Apresentar a morfologia dos 4 clusters descobertos e a concentração dos elétricos.
* **Layout do Slide:** Figura com as 4 trajetórias em cima; Tabela de caracterização dos arquétipos embaixo.

#### Conteúdo em Tela:
* **Caracterização dos 4 Arquétipos ($K=4$, GASF + PCA):**

| Cluster | Perfil Temporal | Volume N (\%) | $\mathbf{\Delta VRR_{32m}}$ | \% dos Elétricos | \% dos Híbridos |
| :---: | :--- | :---: | :---: | :---: | :---: |
| **$C_1$** | Valorização Moderada | $1.005$ ($22{,}5\%$) | $+23{,}3\%$ | $6{,}3\%$ | $14{,}4\%$ |
| **$C_2$** | **Depreciação Acelerada** | **$1.624$ ($36{,}4\%$)** | **$-13{,}6\%$** | **65,8%** | **48,4%** |
| **$C_3$** | Super-Valorização | $338$ ($7{,}6\%$) | $+39{,}6\%$ | **0,0%** | $0{,}5\%$ |
| **$C_4$** | Estabilidade | $1.490$ ($33{,}4\%$) | $+5{,}7\%$ | $27{,}9\%$ | $36{,}6\%$ |

* **Evidências Empíricas:**
  * **$65{,}8\%$ de todos os veículos elétricos** da base foram agrupados em $C_2$ (Depreciação Acelerada).
  * **Nenhum veículo elétrico ($0{,}0\%$)** ingressou no cluster de Super-Valorização ($C_3$).
  * Baixo alinhamento trivial com rótulos cadastrais ($ARI = 0,012$, $V = 0,140$): o modelo agrupou pela dinâmica temporal real e não por rótulo pré-estabelecido.
* **Elemento Visual:** [`archetypes_trajectories_2d_gasf.png`](file:///home/brum/pos-graduacao/mineracao-de-dados/projeto/docs/artigo/img/archetypes_trajectories_2d_gasf.png).

> **Fala Sugerida (75s):**  
> *"Ao examinar a semântica dos 4 clusters formados, emergiram quatro arquétipos bem definidos. Note-se o contraste violento de mercado: enquanto veículos a combustão experimentaram uma valorização nominal atípica decorrente da crise de insumos pós-2020 (Clusters C1 e C3), os veículos 100% elétricos apresentaram um comportamento totalmente segregado. Quase 66% de todos os veículos elétricos do Brasil foram capturados no Cluster C2 de Depreciação Acelerada, e absolutamente nenhum elétrico atingiu o grupo de Super-Valorização. Os testes de concordância externa como ARI e V de Cramér foram baixos, provando que o algoritmo aprendeu dinâmicas reais das curvas em vez de simplesmente reproduzir categorias cadastrais."*

---

### Slide 7: Diagnóstico Causal: Combustível vs. Preço e Discussão
* **Tempo sugerido:** 1.25 min [09:45 → 11:00]
* **Objetivo:** Refutar a hipótese de viés econômico e discutir os 3 fatores da depreciação dos elétricos.
* **Layout do Slide:** Dois blocos lado a lado (ANOVA + Pareamento no Luxo à esquerda; Discussão de Mercado à direita).

#### Conteúdo em Tela:
1. **Decomposição por ANOVA Bidirecional ($2 \times 5$):**
   * **Tipo de Combustível:** $SS = 142.704$ ($F = 89{,}51, p = 2{,}8 \times 10^{-73}$).
   * **Estrato de Preço:** $SS = 73.614$ ($F = 92{,}34, p = 5{,}1 \times 10^{-40}$).
   * $\rightarrow$ A tecnologia de propulsão explica **o dobro da variabilidade** frente ao patamar de preço!
2. **Controle Intra-Estrato no Segmento de LUXO ($> \text{R\$ } 325.000$):**
   * **Elétrico de Luxo:** mediana de **$-23{,}8\%$** de depreciação.
   * **Gasolina de Luxo:** mediana de **$+1{,}2\%$** (valorização residual).
   * **Diesel de Luxo:** mediana de **$+12{,}1\%$**.
   * $\rightarrow$ **Defasagem líquida de 25 pontos percentuais** entre elétricos e combustão no mesmo nível de preço!
3. **Discussão dos Três Fatores de Mercado:**
   * *Degradação de Bateria:* incerteza sobre custos de reposição no pós-garantia.
   * *Guerra de Preços:* redução agressiva nos zero-km (BYD/GWM) desvalorizando seminovos.
   * *Rápida Obsolescência Técnica:* aumento célere de autonomia e velocidade de recarga.

> **Fala Sugerida (75s):**  
> *"Chegamos à questão crítica do trabalho: os elétricos desvalorizam mais porque são elétricos ou simplesmente porque 93% deles custam mais de 150 mil reais e carros de luxo desvalorizam mais? A ANOVA bidirecional e o pareamento intra-estrato respondem com clareza: a matriz energética explica quase o dobro da variabilidade da depreciação em comparação ao estrato de preço. Quando isolamos apenas o estrato de Luxo — comparando veículos de patamar similar acima de R$ 325 mil —, o modelo a gasolina valorizou +1,2% enquanto o elétrico perdeu -23,8%. Essa defasagem de 25 pontos percentuais comprova que a desvalorização decorre da motorização. Na prática, o comprador de seminovos teme a degradação e o custo de troca da bateria, enquanto a intensa guerra de preços das montadoras chinesas nos zero-quilômetro acelerou a queima do valor residual dos seminovos comprados antes."*

---

# BLOCO 4: CONCLUSÃO (1 min)

### Slide 8: Conclusão, Contribuições e Trabalhos Futuros
* **Tempo sugerido:** 1 min [11:00 → 12:00]
* **Objetivo:** Fechar a apresentação respondendo diretamente às duas questões de pesquisa, apontando contribuições e limitações.
* **Layout do Slide:** Duas colunas (Respostas às Questões à esquerda; Contribuições e Futuro à direita).

#### Conteúdo em Tela:
1. **Respostas às Questões de Pesquisa:**
   * **Q1 (Domínio Automotivo):** A desvalorização acelerada decorre prioritariamente da **propulsão elétrica** e não do estrato econômico, com **defasagem de 25 p.p.** frente a veículos a combustão pareados no mesmo estrato de luxo.
   * **Q2 (Mineração de Dados):** A codificação **GASF + PCA** superou significativamente os baselines 1D, elevando o coeficiente de Silhueta de $0{,}311$ para **$0{,}410$** e reduzindo o tempo de convergência em **três ordens de grandeza frente ao DTW** ($1.400\times$).
2. **Contribuições Principais:**
   * Primeira caracterização empírica em microdados da FIPE sobre a desvalorização na transição energética brasileira.
   * Validação da codificação matricial 2D para análise eficiente de séries de retenção de valor.
3. **Limitações e Trabalhos Futuros:**
   * Horizonte fixado em $32$ meses (limitação da safra recente de BEVs no país).
   * Próximos passos: monitorar o ciclo de fim de garantia de baterias (8 anos) e os impactos do Programa Mover e recomposição de alíquotas de importação.

> **Fala Sugerida (60s):**  
> *"Para concluir, este estudo responde a duas perguntas fundamentais. Em termos de domínio automotivo, provamos estatisticamente que a desvalorização acelerada é orientada pela matriz de propulsão elétrica e não pelo preço do veículo, com uma defasagem de 25 pontos percentuais no estrato de luxo. Em termos de mineração de dados, demonstramos que transformar séries temporais em matrizes GASF com redução via PCA não apenas eleva a separabilidade dos agrupamentos como elimina o gargalo computacional do DTW com aceleração de mil e quatrocentas vezes. Como trabalhos futuros, pretendemos monitorar o ciclo de expiração da garantia de 8 anos das baterias e o impacto da recomposição de impostos sobre a taxa de retenção. Muito obrigado e fico à disposição para as perguntas da banca."*

---

## Tabela de Gestão de Tempo Durante a Apresentação

| Marcador no Cronômetro | Slide em Apresentação | Ação do Apresentador |
| :---: | :--- | :--- |
| **00:00 - 03:00** | *Introdução & Contexto* | Falar de mobilidade elétrica, FIPE e apresentar as 2 QPs |
| **03:00 - 04:00** | Slide 1: Reshaping 1D $\rightarrow$ 2D | Apontar a fórmula polar e a imagem `examples_fuel.png` |
| **04:00 - 05:00** | Slide 2: Espaços Latentes e Silhueta | Destacar PCA com 2 componentes e fórmula da Silhueta |
| **05:00 - 06:00** | Slide 3: Amostragem e VRR | Enfatizar os 4.457 carros, 32 meses e os 190 elétricos |
| **06:00 - 07:30** | Slide 4: Pipeline Metodológico | Mostrar o fluxo de ponta a ponta e a ANOVA |
| **07:30 - 08:30** | Slide 5: Vitória do GASF + PCA | Apresentar Silhueta $0,410$ e a velocidade $1.400\times$ vs DTW |
| **08:30 - 09:45** | Slide 6: Os 4 Arquétipos | Destacar os $65,8\%$ dos elétricos em Depreciação Acelerada |
| **09:45 - 11:00** | Slide 7: Causalidade e Discussão | Apresentar o gap de 25 p.p. no luxo e os 3 fatores de mercado |
| **11:00 - 12:00** | Slide 8: Conclusão | Responder às 2 QPs, pontuar contribuições e fechar |
