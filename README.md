# Atividade 3 — Ciência de Dados: limpeza e análise exploratória

Atividade de análise exploratória e tratamento de dados com Python, pandas, Matplotlib e Seaborn, feita no Google Colab.

## Dataset

Base fictícia de vendas com 510 registros e 8 colunas:

| Coluna | Descrição |
|---|---|
| `ID` | Identificador da venda |
| `Nome` | Nome do cliente |
| `Idade` | Idade do cliente |
| `Cidade` | Cidade da compra |
| `Produto` | Produto vendido (Tablet, Teclado, Monitor, Notebook, Smartphone…) |
| `Preço` | Preço unitário |
| `Quantidade` | Quantidade comprada |
| `Data_Compra` | Data da compra (`dd-mm-aaaa`) |

Problemas encontrados na inspeção inicial:

- 21 idades e 37 preços ausentes;
- 8 linhas duplicadas;
- `Preço` lido como texto, porque parte dos valores usa vírgula como separador decimal (`2010,87`);
- nomes de cidade escritos de formas diferentes (maiúsculas e minúsculas).

## Etapas

1. **Leitura e inspeção:** `head`, `info`, `describe`, tipos, nulos e duplicados.
2. **Valores ausentes:** a `Idade` foi preenchida com a mediana, por não ser influenciada por valores extremos; `Cidade` e `Produto` receberiam "Desconhecido". Nenhuma linha foi removida, para não perder informação.
3. **Duplicados:** os 8 registros repetidos foram removidos, mantendo a primeira ocorrência (510 → 502 linhas).
4. **Correções:** as cidades foram padronizadas em maiúsculas (de 16 grafias para 8 cidades) e o `Preço` foi convertido para número, trocando a vírgula por ponto.
5. **Exploração após a limpeza:** estatísticas descritivas, histograma e boxplot da idade e matriz de correlação das variáveis numéricas.
6. **Desafio:** criação das colunas `Valor_Total` (`Preço × Quantidade`) e `Classificacao_Renda` (Baixa < R$ 2.500 ≤ Média < R$ 5.000 ≤ Alta).

## Resultados

- Base final com **502 registros**, salva em [`base_limpa.csv`](base_limpa.csv).
- Idade dos clientes entre 18 e 70 anos, com mediana de 44.
- Preço unitário mediano de R$ 2.830. Alguns preços passam de R$ 40.000, muito acima do restante da base, e merecem investigação como possíveis erros de digitação.
- As variáveis numéricas (idade, preço e quantidade) praticamente não têm correlação entre si.

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| [`Atividade_3_Dataset_Definitivo.ipynb`](Atividade_3_Dataset_Definitivo.ipynb) | Notebook com todas as etapas |
| [`base_limpa.csv`](base_limpa.csv) | Base após o tratamento |

## Como executar

O notebook foi feito no Google Colab e lê o arquivo `atividade3_dataset.csv` (separado por `;`) de uma pasta do Google Drive. Para rodar, coloque o arquivo no seu Drive e ajuste a variável `path` na segunda célula de código, ou troque a leitura por um caminho local.

## Tecnologias

Python · pandas · NumPy · Matplotlib · Seaborn · Google Colab
