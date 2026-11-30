# 📱 Análise de Vendas de Dispositivos Móveis

Análise exploratória de **50.000 registros de vendas** de celulares e notebooks (mar/2023 a mai/2025), feita em Python (pandas, matplotlib e seaborn).

O projeto cobre o ciclo completo de uma análise de dados: **carga → validação de qualidade → tratamento → análise → conclusões**.

> ⚠️ **Sobre os dados:** o dataset é **sintético** (gerado aleatoriamente). Por isso o valor do projeto está no **processo analítico** e na interpretação cuidadosa dos resultados, e não em descobertas de negócio reais.

## 🎯 Perguntas respondidas

1. Qual o panorama geral de vendas (receita, volume e preço médio)?
2. Como a receita se distribui por **região**, **produto** e **marca**?
3. Quanto tempo os produtos ficam em **estoque** antes do despacho?
4. Existe **sazonalidade** real na receita mensal?

## 📊 Principais resultados

| Indicador | Valor |
|---|---|
| Registros analisados | 50.000 |
| Receita total | ~28,3 bilhões (u.m.)* |
| Unidades vendidas | 275.689 |
| Preço médio por unidade | ~102,6 mil (u.m.)* |
| Tempo médio em estoque | ~31 dias (1 a 60) |

\*O dataset não informa a moeda, então os valores são tratados como unidades monetárias (u.m.).

- **Região:** distribuição quase uniforme (cada região ≈ 20% da receita; West lidera com 21%).
- **Produto:** laptops e celulares geram receita praticamente igual (diferença < 1%).
- **Marcas:** Google, Nokia e Apple lideram, mas a diferença entre as 20 marcas é pequena (~13% da média).
- **Estoque:** ~31 dias em média, sem diferença entre celulares e laptops.
- **Sazonalidade:** **não há evidência.** Veja o destaque abaixo.

### 🔍 Destaque: um falso sinal de sazonalidade

A série mensal bruta tem quedas fortes no início e no fim, e o coeficiente de variação calculado com todos os meses dá **~31%**, o que sugeriria forte sazonalidade. Porém, esses meses (mar/2023, abr/2023, abr/2025 e mai/2025) estão **incompletos** no dataset: as entradas em estoque vão de 21/03/2023 a 20/03/2025, e o despacho acontece até 60 dias depois.

Removendo os 4 meses incompletos, o coeficiente de variação cai para **~4,3%** e a receita oscila em torno de ~1,17 bilhão por mês, sem padrão sazonal.

![Receita mensal](images/receita_mensal.png)

| Receita por região | Top 10 marcas |
|---|---|
| ![Receita por região](images/receita_por_regiao.png) | ![Top 10 marcas](images/top10_marcas.png) |

## 🧹 Tratamento dos dados

- Verificação de duplicatas (0), `Product Code` repetido (0) e inconsistência de datas (0 despachos antes da entrada em estoque).
- Os 24.983 nulos de `Core Specification` e `SSD` **não são erro**: correspondem exatamente aos celulares, que não possuem esses componentes. Foram mantidos como nulos.
- Variáveis criadas:
  - `RAM_GB`, `ROM_GB`, `SSD_GB`: capacidades em número (1 TB = 1024 GB)
  - `Revenue` = `Price` × `Quantity Sold`
  - `Dias_Estoque` = data de despacho − data de entrada
  - `Sale_Year`, `Sale_Month`, `Sale_YearMonth`, `Sale_Weekday`: derivadas da data de despacho

## 🗂️ Dataset

- **Nome:** *Mobiles & laptop Sales Data* (arquivo `mobile_sales_data.csv`), disponível no Kaggle.
- **Conteúdo:** 50.000 linhas e 16 colunas simulando transações de venda de celulares e notebooks, com especificações, datas de entrada/despacho, cliente, região e quantidade.
- **Origem dos dados:** gerados aleatoriamente (segundo a própria descrição do dataset).
- **Link / autor / licença:** `(https://www.kaggle.com/datasets/vinothkannaece/mobiles-and-laptop-sales-data)`


## 🛠️ Tecnologias

Python · pandas · NumPy · matplotlib · seaborn · Jupyter Notebook

## 📁 Estrutura do repositório

```
├── data/
│   └── raw/mobile_sales_data.csv      # dados originais
├── notebooks/
│   └── analise_dados.ipynb            # análise completa (com saídas)
├── images/                            # gráficos gerados pelo notebook
├── requirements.txt
└── README.md
```

O arquivo tratado (`data/processed/mobile_sales_data_tratado.csv`) é gerado ao executar o notebook.

## ▶️ Como executar

```bash
git clone https://github.com/nicoleestudos3113-ctrl/analise-de-vendas-de-dispositivos-moveis.git
cd analise-de-vendas-de-dispositivos-moveis

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt

jupyter notebook notebooks/analise_dados.ipynb
```

## 🚀 Próximos passos

- Testes estatísticos (ANOVA / qui-quadrado) para confirmar formalmente a ausência de diferenças entre grupos
- Dashboard interativo (Power BI ou Streamlit)
- Aplicar o mesmo pipeline a um dataset real de vendas

## 📊 Dashboard no Power BI

Além da análise em Python, desenvolvi um **dashboard interativo no Power BI** (`Power BI analise de dispositivos.pbix`) para explorar os dados de forma visual.

![Dashboard Power BI](images/dashboard_powerbi.png)

**O que o dashboard apresenta:**

- **KPIs:** valor total vendido (~28,3 bi), ticket médio (~102,5 mil) e quantidade vendida (276 mil unidades)
- **Total vendido por mês:** gráfico de linhas da evolução das vendas
- **Produtos vendidos:** proporção entre laptops e celulares (~50% cada)
- **Vendido por região:** mapa com a distribuição geográfica
- **Total vendido por marca:** ranking das 20 marcas em ordem decrescente
- **Filtro por produto:** segmentação para alternar entre Laptop e Mobile Phone

> ⚠️ **Nota de interpretação:** o eixo do gráfico mensal não começa em zero, o que faz pequenas oscilações parecerem grandes. Como mostra a análise em Python, a variação real é de apenas ~4% nos meses completos, sem sazonalidade. Os valores não têm moeda definida no dataset.

**Como abrir:** baixe o arquivo `.pbix` e abra no Power BI Desktop.
## 👤 Autor

Nicole S. Damaceno · [LinkedIn](https://www.linkedin.com/in/nicole-s-damaceno-182886363/)) · [GitHub] https://github.com/nicoleestudos3113-ctrl
