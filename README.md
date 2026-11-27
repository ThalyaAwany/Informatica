# Trabalhos de Informática

Repositório com os trabalhos e atividades práticas da disciplina de Informática.

## Atividades

| Atividade | Descrição | Ferramenta | Status |
|---|---|---|---|
| **1. Apresentação Pessoal – 13/08** | Apresentação pessoal, interesses, experiências e perspectivas profissionais. | Canva | ✅ Concluída |
| **2. Aula 28 de agosto** | Análise de dados de empresas habilitadas como Operador de Transporte Multimodal (ANTT), respondendo perguntas por meio de fórmulas, tabela dinâmica e gráficos. | Excel | ✅ Concluída |
| **3. Planilhas Eletrônicas e Dados Abertos** | Coleta e análise de dados abertos sobre Autos de Infração Ambiental do Estado de São Paulo, respondendo 5 perguntas. | Excel | ✅ Concluída |
| **4. Empresas Multimodais e Perguntas** | Análise dos dados de empresas habilitadas como Operador de Transporte Multimodal por meio de perguntas e visualizações. | Power BI | ✅ Concluída |
| **5. Dados Abertos: Análise no Power BI** | Reaproveitamento do dataset de Autos de Infração Ambiental, com as mesmas 5 perguntas respondidas por meio de um dashboard interativo. | Power BI | ✅ Concluída |
| **6. Dados Abertos: Power BI com imagens** | análise de dados de biomas brasileiros, com perguntas e uma tabela interativa com imagens.| Power BI | ✅ Concluída |
| **7. Regressão linear, uso de IA e visualizações** | Dashboard de expectativa de vida (Our World in Data) e regressão linear entre horas de estudo e nota da prova, feita no Excel e no Google Colab e depois comparada. | Power BI, Excel, Google Colab | ✅ Concluída |

## Estrutura do repositório

```text
├── README.md
│
├── Apresentação/
│   └── Trabalho Informatica Thalya.pdf
│
├── Planilhas e Gráficos/
│   ├── Atividade_Inicial_de_2_Perguntas.xlsx
│   ├── Planilhas_Eletrônicas_e_dados_abertos_de_5_perguntas.xlsx
│   ├── 4.Empresas Multimodais+Perguntas.pbix
│   ├── Dados_abertos_5_perguntas.pbix
│   ├── Biomas_Brasileiros_Dados_Abertos_Com_Imagens.pbit
│   ├── Expectativa_de_Vida1.pbix
│   └── Regressao_Horas.xlsx
│
└── Google Colab/
    └── Colab_Regressao.ipynb


```

---

## 1. Apresentação Pessoal – 13/08

<img width="955" height="533" alt="image" src="https://github.com/user-attachments/assets/f830eacc-aa1e-4832-b047-d1241f6b7525" />


**Data de conclusão:** 13 de agosto de 2026.

Apresentação pessoal sobre minha trajetória, experiências, interesses e perspectivas profissionais.

### Conteúdo apresentado

- **Apresentação pessoal:** Thalya Awany Berti.
- **Trabalho autônomo:** T&Personalizados, atuando com produtos personalizados, impressão 3D e sublimação.
- **Produtos fabricados:** canecas, camisetas, azulejos, almofadas, figuras e chaveiros.
- **Interesses:** jogos, entretenimento e afinidades pessoais.
- **Perspectivas profissionais:** interesse nas áreas de tecnologia, manutenção e logística.
- **Objetivo futuro:** cursar Engenharia da Computação.

---

## 2. Aula 28 de agosto

<img width="1729" height="711" alt="image" src="https://github.com/user-attachments/assets/9ed7f579-5ab1-4477-9956-97ace572bec0" />

**Fonte dos dados:** [Operador de Transporte Multimodal – ANTT](https://dados.antt.gov.br/dataset/operador-transporte-multimodal/resource/9f76aca6-0e8d-4c13-8851-0ad8ced5c5b7)

Base com 1.382 empresas habilitadas como Operador de Transporte Multimodal (OTM) no Brasil.

### Perguntas respondidas

1. **Qual o estado com a maior contagem de empresas?**
   → Estado de São Paulo, com 569 empresas.

2. **Qual(is) o(s) país(es) com menor contagem de empresas?**
   → Alemanha, Paraguai e Suíça (empatados, 1 empresa cada).

3. **Quantas empresas cumprem e não cumprem a adesão ao Decreto nº 1.563/95?**
   → Cumprem: 275; Não cumprem: 1.107.

### Técnicas utilizadas

- Tabela Dinâmica (campo `uf` em linhas, contagem de `cnpj` em valores).
- Fórmula `CONT.SE` / `COUNTIF` para contagem por categoria.
- Ordenação (maior → menor) via Colar Especial (valores) + Classificar.
- Gráficos de colunas para cada pergunta.

---

## 3. Planilhas Eletrônicas e Dados Abertos

<img width="1862" height="561" alt="image" src="https://github.com/user-attachments/assets/57a12939-df04-431c-9b97-d34d73577b79" />


**Autos de Infração Ambiental (a partir de 2019)** — Estado de São Paulo.

**Fonte:** [dadosabertos.sp.gov.br](https://dadosabertos.sp.gov.br/)

Base com 147.051 registros de autos de infração ambiental, contendo classe da infração, situação/status do processo, data e município.

### Perguntas respondidas

1. **Quantas infrações existem em cada classe? Qual classe tem mais infrações?**
   → FLORA lidera, com 68.720 infrações.

2. **Quantos municípios causaram ao menos uma infração?**
   → 650 municípios distintos.

3. **Como evoluiu o número de infrações registradas por ano (2019–2026)?**
   → Pico em 2020, com 22.636 infrações. 2026 está incompleto (ano corrente).

4. **Quais são os 5 municípios com maior número de infrações registradas?**
   → São Paulo (6.678), Ubatuba (3.059), Itanhaém (2.669), Caraguatatuba (2.409), Icém (1.908).

5. **Qual é o status mais comum dos processos de infração ambiental?**
   → "AIA pago", com 20.959 processos.

## Ferramentas utilizadas

- `CONT.SE` — contar ocorrências de um valor numa coluna (P1, P2, P5).
- `CONTAR.VALORES` (COUNTA) — contar células preenchidas (P2 e P5).
- `ÍNDICE + CORRESP + MÁXIMO` — achar o item com maior valor (P3).
- `Colar especial (valores) + Classificar` — técnica manual para congelar resultados e ordenar do maior para o menor (P1, P2, P4).

---

## 4. Empresas Multimodais e Perguntas

<img width="1306" height="730" alt="image" src="https://github.com/user-attachments/assets/d2eb0620-8453-40a2-ae60-38161a1654cf" />


**Base de dados:** Operadores de Transporte Multimodal (OTM) — ANTT.

Continuação da análise dos dados de empresas multimodais, utilizando o Power BI para trabalhar com as informações e responder às perguntas propostas.

### Ferramenta utilizada

- Power BI Desktop.
- Importação e organização dos dados.
- Criação de visualizações para análise das empresas multimodais.

**Arquivo:** `4.Empresas Multimodais+Perguntas.pbix`

---

## 5. Dados Abertos: Análise no Power BI

<img width="1310" height="735" alt="image" src="https://github.com/user-attachments/assets/dcf14449-d122-497d-87df-f2c6f2674e18" />


**Reaproveitamento do dataset de Autos de Infração Ambiental** (mesma base de 147.051 registros), com as mesmas 5 perguntas respondidas em um painel no Power BI Desktop.

### Visuais utilizados

1. P1: Infrações por classe — `GRÁFICO DE BARRAS` → Classe Infração × Quantidade de Infrações.

2. P2: Quantos municípios — `CARTÃO` → Quantidade de Municípios.

3. P3: Evolução por ano — `GRÁFICO DE LINHAS` → Ano × Quantidade de Infrações.

4. P4: Top 5 municípios — `GRÁFICO DE COLUNAS (FILTRO N SUPERIOR = 5)` → Município × Quantidade de Infrações.

5. P5: Status mais comum — `GRÁFICO DE PIZZA (FILTRO N SUPERIOR)` → Status × Quantidade de Infrações.

O painel também tem um cartão com o total de infrações e uma caixa de texto explicando as medidas.

## Medidas DAX

- Quantidade de Infrações = COUNTROWS ( 'Autos-de-Infracao-Ambiental-a-p' )
- Quantidade de Municipios = DISTINCTCOUNT ( 'Autos-de-Infracao-Ambiental-a-p'[Municipio] )

- `COUNTROWS`: número total de linhas (cada linha é uma infração).
- `DISTINCTCOUNT`: número de valores únicos (cada município contado uma vez).

## Ferramentas utilizadas

- `Power Query` — importar, tipar e limpar os dados.
- `Medidas DAX` (COUNTROWS, DISTINCTCOUNT) — cálculos dos visuais.
- `Filtro N Superior` — rankings (P4 e P5).
- `Visuais` — barras, colunas, linhas, pizza e cartões.

---

## 6. Dados Abertos: Power BI com imagens

<img width="1287" height="709" alt="image" src="https://github.com/user-attachments/assets/8098bf50-1a84-497c-b44b-18a6cd4a6bcd" />


**Biomas Brasileiros: Unidades de Conservação (CNUC, 2026)**
Fonte: [dados.mma.gov.br](https://dados.mma.gov.br/dataset/unidadesdeconservacao) — Cadastro Nacional de Unidades de Conservação (CNUC), arquivo `cnuc_2026_07.csv`. Licença Creative Commons Atribuição.

Base com o cadastro das Unidades de Conservação (UCs) brasileiras, contendo nome da UC, esfera administrativa, categoria de manejo, UF, municípios abrangidos, área por bioma (Amazônia, Caatinga, Cerrado, Mata Atlântica, Pampa, Pantanal e Área Marinha), bioma declarado e grupo (Proteção Integral ou Uso Sustentável).

### Modelo de dados

- `Fato_Unidades_Conservacao` — tabela fato importada do CSV (delimitador `;`, codificação 1252). No Power Query, os tipos foram ajustados e 17 colunas foram removidas (Informações Gerais, Código UC, Categoria IUCN, atos legais, Plano de Manejo, Conselho Gestor, Órgão Gestor, Código WDPA, Sítios Ramsar, Mosaico e outras).
- `Dim_Biomas` — tabela criada manualmente no Power Query (`#table`) com os 7 biomas e uma URL de imagem para cada.

### Visuais utilizados

1. **Total de UCs** — `CARTÃO` → Contagem de `ID_UC` (3.575 UCs).
2. **Distribuição das UCs por bioma** — `GRÁFICO DE BARRAS` → Bioma declarado × Contagem de `ID_UC`.
3. **UCs por categoria de manejo** — `GRÁFICO DE PIZZA` → Categoria de Manejo × Contagem de `ID_UC`.
4. **Filtro de biomas** — `SEGMENTAÇÃO DE DADOS` → Bioma declarado (filtra o cartão, as barras e a pizza).
5. **Biomas com imagens** — `TABELA` → Bioma × URL_Imagem (vindos da `Dim_Biomas`).

O painel também tem uma caixa de texto com o título "BIOMAS BRASILEIROS" sobre uma forma de fundo.

### Agregação

- Contagem de `ID_UC` — número de linhas preenchidas (cada linha é uma UC).

### Ferramentas utilizadas

- `Power Query (M)` — importar, tipar e limpar os dados (`Csv.Document`, `Table.PromoteHeaders`, `Table.TransformColumnTypes`, `Table.RemoveColumns`) e criar a dimensão (`#table`).
- `Modelagem` — tabela fato + tabela dimensão de biomas.
- `Segmentação de dados` — filtro interativo por bioma.
- `Visuais` — cartão, barras, pizza, segmentação e tabela com imagens.
---

## 7. Regressão linear, uso de IA e visualizações

<img width="1295" height="723" alt="image" src="https://github.com/user-attachments/assets/7979407b-319d-4e48-86ca-470c5ecf129b" />


Atividade em três partes: um dashboard de expectativa de vida no Power BI, uma regressão linear entre horas de estudo e nota da prova no Excel e a mesma regressão no Google Colab, seguida da comparação dos dois modelos.

### Parte 1 — Dashboard de expectativa de vida (Power BI)

**Fonte dos dados:** [Our World in Data – Life expectancy](https://ourworldindata.org/grapher/life-expectancy.csv)

**Arquivo:** `Expectativa_de_Vida1.pbix`

**Visuais utilizados:**

1. **Expectativa de vida por país (2023)** — `MAPA PREENCHIDO` → país (`Code`), com a expectativa de vida na dica de ferramenta.
2. **Evolução da expectativa de vida no Mundo** — `GRÁFICO DE COLUNAS` → Ano × Expectativa de vida.
3. **Expectativa de vida ao longo do tempo (Brasil, EUA, Japão e Mundo)** — `GRÁFICO DE LINHAS` → Ano × Expectativa de vida, uma linha por país/região.
4. **Top 10 países com maior expectativa de vida (último ano)** — `GRÁFICO DE BARRAS` → País × Expectativa de vida.
5. **Cartões** — `Expectativa Mundo`, `Expectativa Brasil` e `Ultimo Ano` (medidas criadas no modelo).
6. **Filtros** — `SEGMENTAÇÃO DE DADOS` por país (`Entity`) e por ano (`Year`).

O painel também tem uma caixa de texto com o título "Expectativa de Vida no Mundo: Evolução, Ranking e Mapa por País" e um tema de cores personalizado.

### Parte 2 — Gráfico de dispersão e regressão no Excel

<img width="1489" height="671" alt="image" src="https://github.com/user-attachments/assets/1790a2d0-0eee-4c54-aa5f-7a48f7c542aa" />


**Fonte dos dados:** [student_exam_scores.csv](https://github.com/Sainathmudigonda/Student-Result-Analysis/blob/main/student_exam_scores.csv) — 200 alunos, com horas de estudo, horas de sono, frequência, notas anteriores e nota da prova.

**Arquivo:** `Regressao_Horas.xlsx`

* **Gráfico de dispersão:** eixo X = `hours_studied` (horas de estudo) e eixo Y = `exam_score` (nota da prova).
* **Regressão linear** calculada na própria planilha (aba `Dados`):

| Resultado | Valor |
|---|---|
| Inclinação (b) | 1,634 |
| Intercepto (a) | 23,618 |
| R² | 0,603 |
| Nº de alunos | 200 |

**Equação da reta:** `nota = 23,62 + 1,634 × horas de estudo`

**Mais horas de estudo estão associadas a notas maiores?**
→ **Sim.** A inclinação é positiva: em média, cada hora a mais de estudo está associada a cerca de **1,63 ponto** a mais na nota. O R² de 0,60 indica que aproximadamente 60% da variação das notas é explicada pelas horas de estudo (correlação r ≈ 0,78, positiva e forte). Os outros 40% dependem de outros fatores, como notas anteriores e frequência. Vale lembrar que isso mostra uma **associação**, não prova que estudar mais é a única causa da nota maior.

### Parte 3 — Regressão linear no Google Colab

<img width="669" height="741" alt="image" src="https://github.com/user-attachments/assets/bc1ed3e6-9fec-4a8b-9b82-164a88a7342c" />


**Arquivo:** `Colab_Regressao.ipynb`

O notebook lê o mesmo CSV direto do GitHub e ajusta um modelo de regressão linear simples:

* `pandas` — leitura e organização dos dados.
* `sklearn.linear_model.LinearRegression` — ajuste do modelo (X = `hours_studied`, y = `exam_score`).
* `matplotlib` — gráfico de dispersão com a reta de regressão em vermelho.
* Saídas impressas: inclinação, intercepto e R².

### Comparação: os dois modelos são iguais?

**Sim.** Excel e Colab usam os mesmos dados e o mesmo método (mínimos quadrados ordinários), então encontram a mesma reta: inclinação ≈ 1,634, intercepto ≈ 23,62 e R² ≈ 0,60. A diferença está só na ferramenta:

| | Excel | Google Colab |
|---|---|---|
| Forma de trabalho | Interface visual, fórmulas e gráfico de dispersão | Código em Python |
| Cálculo | Funções da planilha | `LinearRegression` (scikit-learn) |
| Vantagem | Rápido de montar e de visualizar | Reproduzível e fácil de estender para mais variáveis |

### Ferramentas utilizadas

* `Power BI Desktop` — dashboard com mapa, gráficos, cartões e segmentações.
* `Excel` — gráfico de dispersão e cálculo da regressão.
* `Google Colab (Python)` — `pandas`, `scikit-learn` e `matplotlib`.
* `IA (Claude)` — apoio no colab.

---
