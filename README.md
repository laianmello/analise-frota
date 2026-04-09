# 🚚 Gestão Estratégica e Otimização de Custos



## 📋 Sobre o Projeto
Este dashboard de Business Intelligence foi desenvolvido para fornecer uma visão 360º da operação logística de uma frota. O objetivo é transformar dados brutos de manutenção e viagens em decisões estratégicas para redução de custos e aumento da eficiência operacional.

---

## 🛠️ Arquitetura de Dados & Modelagem
O projeto utiliza uma estrutura **Star Schema (Multi-Fato)**, considerada a melhor prática para performance em BI:
*   **Fatos:** `Viagens` e `Manutenções` (onde ocorrem os registros numéricos).
*   **Dimensões:** `dCalendario`, `Veículos` e `Motoristas` (filtros e categorias).
*   **Destaque Técnico:** Uso de medidas DAX otimizadas e relacionamentos que permitem a análise cruzada entre custos de rodagem e custos de oficina em uma única visão.

---

## 📈 Detalhamento dos Indicadores (KPIs)

### 1. Custo Total Operacional
*   **O que é:** Soma de Combustível + Manutenção + Pedágio.
*   **Insight:** Define o volume financeiro movimentado pela frota no período selecionado.

### 2. Custo por KM (KPI Crítico)
*   **O que é:** `Custo Total / KM Total Rodado`.
*   **Insight:** É o indicador de eficiência. Se o custo por KM sobe sem um aumento no frete, a margem de lucro está sendo corroída. No projeto, foi utilizada a função `DIVIDE` para tratar erros de divisão por zero.

### 3. Percentual de Manutenções Preventivas
*   **O que é:** Proporção de paradas planejadas sobre o total de ordens de serviço.
*   **Insight:** Indica o nível de maturidade da gestão. Quanto maior este índice, menor o risco de quebras inesperadas na estrada.

---

## 📊 Análise Visual e Insights por Gráfico

### Página 1: Visão Executiva

#### **Gráfico de Evolução Mensal (Custo Operacional por Mês)**
*   **Insight:** Identifica a sazonalidade. No dashboard, nota-se um aumento expressivo em Dezembro. Isso permite ao gestor planejar o fluxo de caixa para os meses de pico de demanda.

#### **Distribuição do Custo (Gráfico de Rosca)**
*   **Insight:** Revela o maior "ralo" de dinheiro. Aqui, o combustível representa ~45%. Isso indica que investimentos em treinamento de direção econômica para motoristas podem gerar um retorno financeiro imediato.

#### **Dias Parado por Tipo de Manutenção (Barras)**
*   **Insight:** Embora as corretivas sejam menos frequentes, elas mantêm o caminhão parado por muito mais tempo. **Insight Gerado:** Reduzir o tempo médio de reparo em corretivas é mais urgente do que reduzir o custo da peça em si.

---

### Página 2: Performance de Ativos

#### **Análise de Dispersão (Idade vs. Custo de Manutenção)**
*   **Insight:** Crucial para a **estratégia de renovação de frota**. 
    *   Veículos no topo direito (Velhos e Caros) devem ser vendidos imediatamente.
    *   Veículos no topo esquerdo (Novos e Caros) indicam problemas de fabricação ou mau uso.

#### **Mapa de Custo por Destino**
*   **Insight:** Análise de rentabilidade por rota. Bolhas vermelhas indicam regiões onde o lucro está sendo consumido por pedágios ou estradas ruins. Permite renegociar fretes para destinos específicos.

#### **Tooltip Dinâmico (Raio-X do Veículo)**
*   **Insight:** Ao passar o mouse sobre um veículo ou cidade, o dashboard revela detalhes específicos (como o histórico de quebras daquele caminhão). Isso evita generalizações, permitindo uma gestão personalizada por ativo.

#### **Ranking de Manutenção por Modelo**
*   **Insight:** Ajuda na tomada de decisão de compra. Se o modelo "X" gasta 3x mais que o "Y" em manutenção para a mesma quilometragem, a empresa deve padronizar a frota com o modelo "Y" nas próximas aquisições.

---

## 📧 Contato
Desenvolvido por **Laian Mello**  
[LinkedIn](https://www.linkedin.com/in/laian-mello-8a29a6230/) | [Email](laian_mello@hotmail.com)
