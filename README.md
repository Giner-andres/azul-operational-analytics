# ✈️ Azul Linhas Aéreas — Análise Operacional & Eficiência (2018–2025)

Projeto de Business Intelligence desenvolvido a partir de dados oficiais de Relações com Investidores (RI) da **Azul Linhas Aéreas Brasileiras**, com foco na análise de eficiência operacional, receita unitária, custos, variação trimestral (QoQ) e governança de indicadores do setor aéreo.

[![Power BI Dashboard](https://img.shields.io/badge/📊_Acessar_Dashboard_Interativo-Power_BI_Service-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://app.powerbi.com/view?r=eyJrIjoiYWYyZmQ1NTItZjljMi00NTJiLWJlYjMtZDU0MzdlZGJhOGQ3IiwidCI6IjY1OWNlMmI4LTA3MTQtNDE5OC04YzM4LWRjOWI2MGFhYmI1NyJ9)

---

## 🎯 Contexto & Problema de Negócio

O setor de aviação comercial opera com margens sensíveis a custos de combustível, ocupação de aeronaves e sazonalidade. Avaliar apenas o faturamento bruto não revela se a companhia está crescendo com eficiência.

O objetivo deste projeto foi consolidar a série histórica trimestral da Azul (2018–2025) em um painel executivo interativo capaz de responder:
* Como evoluíram os principais indicadores unitários do setor (**RASK, PRASK, CASK, CASK ex-fuel e Yield**) antes, durante e após a pandemia?
* Qual é o equilíbrio entre malha **Doméstica vs. Internacional** em passageiros pagantes e capacidade ofertada (**ASK**)?
* Como se comportou o crescimento de receita trimestre contra trimestre (**QoQ**) e o dimensionamento operacional de frota e equipe?

---

## 🛠️ ETL, Modelagem & Regras de Negócio (DAX)

* **Fonte de Dados Pública:** Bases operacionais trimestrais e anuais extraídas diretamente do portal oficial de Relações com Investidores da companhia (`ri.voeazul.com.br`).
* **Tratamento (Power Query):** Padronização de cabeçalhos, tratamento de tipagem numérica/datas trimestrais e estruturação de tabelas dedicadas para análise temporal e glossário técnico.
* **Inteligência Analítica (DAX):**
  * Criação de tabela exclusiva de **Medidas** para organização e manutenção do modelo.
  * Cálculo de **Variação Trimestral (QoQ)** comparando o faturamento atual com o trimestre imediatamente anterior.
  * Tratamento correto de **métricas semi-aditivas (estoque)** — como *Média de Funcionários* e *Média de Aeronaves Operacionais* — utilizando `AVERAGEX` + `AVERAGE` por ano/trimestre, evitando a distorção comum de somar quadros de pessoal ou frota entre trimestres.

---

## 📊 Visão Executiva do Dashboard

### 1. Visão Geral Operacional
Painel principal com KPIs unitários no topo (**Receita Total, RASK, PRASK, CASK ex-fuel, CASK e Yield**), segmentação Doméstico vs. Internacional, evolução anual de passageiros, taxa de ocupação (%) e comparativos de *Horas-bloco × Combustível* e *PRASK × RASK*.

<p align="center">
  <img src="./visao_geral.jpeg" alt="Tela Visão Geral Operacional - Azul Linhas Aéreas" width="850"/>
</p>

### 2. Crescimento Trimestral (QoQ) & Indicadores de Frota
Matriz detalhada de variação percentual do faturamento trimestre a trimestre com formatação condicional para identificar rapidamente choques e recuperações, acompanhada pelos cartões de médias operacionais (combustível, horas-bloco, decolagens, funcionários e aeronaves).

<p align="center">
  <img src="./crescimento_trimestral.jpeg" alt="Tela de Crescimento Trimestral e Médias Operacionais" width="850"/>
</p>

### 3. Glossário Técnico & Governança (LGPD)
Tela dedicada à alfabetização de dados (*Data Literacy*) para executivos e stakeholders que não são do setor aéreo, detalhando todas as siglas técnicas (ASK, RPK, PRASK, RASK, CASK, Yield) junto à referência da fonte oficial e nota de conformidade com a **LGPD** (uso exclusivo de dados públicos agregados, sem dados pessoais).

<p align="center">
  <img src="./glossario_lgpd.jpeg" alt="Tela de Glossário Técnico e Governança LGPD" width="850"/>
</p>

---

## 💡 Principais Insights de Negócio

* **Choque Pandêmico e Retomada Acelerada:** O 2º trimestre de 2020 registrou queda abrupta de **-89,35%** no faturamento em relação ao trimestre anterior e recuo da taxa de ocupação para **72,8%**, seguido por forte recuperação operacional que elevou o volume de passageiros de **15K** (2020) até o pico histórico de **31K** em 2024 (em milhares).
* **Predominância da Malha Doméstica:** Mais de **80%** dos passageiros pagantes e dos assentos-km ofertados (ASK) concentram-se em voos domésticos, reforçando o perfil regional e capilar da operação.
* **Margem Unitária e Impacto do Combustível:** O acompanhamento conjunto de **RASK (R$ 35,42)** frente ao **CASK (34,35)** e **CASK ex-fuel (23,37)** evidencia o peso estrutural do querosene de aviação nos custos da operação e a importância do ganho de *Yield* a partir de 2022.

---

## 🧰 Tecnologias Utilizadas

* **ETL & Modelagem:** Power Query (Linguagem M)
* **Análise & Cálculos:** Power BI Desktop, DAX (`AVERAGEX`, `CALCULATE`, inteligência de tempo QoQ)
* **Publicação & Storytelling:** Power BI Service, UI/UX de Dashboards, Governança de Dados (LGPD)

---

## 📂 Estrutura do Repositório

```text
azul-operational-analytics/
├── visao_geral.jpeg              # Tela principal de KPIs operacionais e unitários
├── crescimento_trimestral.jpeg   # Tela de variação QoQ e médias de frota/operação
├── glossario_lgpd.jpeg           # Glossário técnico da aviação e nota de LGPD
└── README.md                     # Documentação executiva do projeto
```

---

## 📫 Contato

Desenvolvido por **Giner Andres Lozano** — Analista de Dados & BI.  
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/giner-andres)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:giner1895@gmail.com)
