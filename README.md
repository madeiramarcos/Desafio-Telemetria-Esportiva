# 🏎️ Desafio - Telemetria Esportiva

**Estudo de caso acadêmico** · Ciência de Dados · Python · Pandas · Estatística

Este repositório contém a análise de dados desenvolvida para o desafio **Tema 07 — Telemetria Esportiva**, ambientado no cenário de uma liga de automobilismo virtual. A investigação avalia o comportamento de pilotos e veículos a partir dos registros de telemetria e cadastro das equipes.

---

Atividade baseada em exercício proposto no Bootcamp de Análise de Dados da Generation-Brasil, sob supervisão do professor **[Luyz Chiavini](http://github.com/ChiaviniK)**.

Repositório da atividade: **[Tema 07 - Telemetria Esportiva](http://github.com/ChiaviniK/desafio2)**. 

> **Nota:** Trata-se de um cenário simulado para fins de estudo e prática de análise estatística de dados.

---

## 📋 Objetivo do Projeto
Avaliar o desempenho dos pilotos, a consistência de ritmo (variabilidade dos tempos de volta) e a gestão de combustível ao longo das corridas, fornecendo subsídios estatísticos para orientar ajustes nas regras de *pit-stop* e no balanceamento entre as categorias da liga.

## 🛠️ Tecnologias Utilizadas
- **Python 3**
- **Pandas** (manipulação, cruzamento e agregação de dados)
- **NumPy** (operações numéricas e estatísticas)
- **Plotly** (visualizações gráficas interativas)

---

## 📓 Notebook de Análise (Google Colab)
Todo o código-fonte, validação de qualidade, cálculos estatísticos e gráficos analíticos podem ser acessados diretamente no notebook do projeto:

- 🔗 **[Visualizar o notebook neste repositório](Desafio_Telemetria_Esportiva.ipynb)**

### 🚀 O que foi desenvolvido no Notebook Python
1. **Inspeção e Estatística Descritiva (`.describe()` e `.agg()`):**
   - Validação da integridade das bases (`pilotos.csv` e `voltas.csv`) e cálculo de medidas de tendência central (média, mediana, moda) e dispersão (desvio padrão, variância e amplitude) para tempo de volta, velocidade média e combustível restante.
2. **Categorização por Faixas (`pd.cut`):**
   - Segmentação do número de voltas em três fases de corrida (início, meio e fim) para analisar a evolução do consumo e identificar o risco de pane seca.
3. **Integração de Bases (`pd.merge`):**
   - Cruzamento dos registros de voltas com o cadastro dos pilotos por meio da chave `piloto_id`, permitindo associar o desempenho na pista às respectivas categorias e equipes.
4. **Agrupamento Comparativo (`groupby`):**
   - Consolidação das métricas de ritmo, consumo e consistência (desvio padrão do tempo de volta) por categoria (`kart`, `formula_sim`, `stock_sim`, `rally_sim`), equipes e progressão de voltas.
5. **Visualizações Gráficas:**
   - Geração de boxplots para análise de distribuição e dispersão das métricas principais, histograma de frequência dos tempos de volta e gráfico de linha ilustrando a queda média do nível de combustível ao longo da corrida.

---

## 📄 Relatório Executivo
Os resultados consolidados da análise e as recomendações práticas para a direção da liga estão reunidos no documento **[Relatório Executivo - Telemetria Esportiva.pdf](relatorio/Relatório%20Executivo%20-%20Telemetria%20Esportiva.pdf)**:

- **Diagnóstico Numérico:** Síntese da estatística descritiva, análise de assimetria e risco de pane seca por fase de corrida.
- **Comparativo de Categorias:** Avaliação de desempenho e consistência entre as modalidades da liga.
- **Insights e Recomendações:** Respostas às questões do estudo e diretrizes práticas para regras de *pit-stop* e balanceamento.

---

## 📊 Dashboard Executivo Interativo
Para facilitar a consulta rápida dos indicadores e a exploração visual dos resultados em formato web, foi desenvolvido o painel interativo em **[Dashboard Interativo](https://madeiramarcos.github.io/Desafio-Telemetria-Esportiva)**:

- **Síntese Visual:** Painel com os principais indicadores de desempenho, consistência de ritmo, consumo de combustível e recomendações do relatório executivo.

---

*DISCLAIMER: A formatação e a estilização dos gráficos, diagramação de relatório executivo e dashboard em html apresentados neste projeto foram auxiliadas por ferramentas de IA.*
