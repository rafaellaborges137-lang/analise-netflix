# Análise do Catálogo da Netflix

Análise exploratória do catálogo de filmes e séries da Netflix, com gráficos estáticos e interativos.

## O que o projeto analisa

- Proporção entre filmes e séries de TV
- Número de produções lançadas por ano
- Distribuição da duração dos filmes e duração média
- Dados ausentes em cada coluna do dataset

Os gráficos interativos foram reunidos em um dashboard único feito com Plotly.

## Dataset

[Netflix Movies and TV Shows](https://www.kaggle.com/datasets/shivamb/netflix-shows), do Kaggle, baixado com a biblioteca `kagglehub`.

## Tecnologias

- Python
- Pandas
- Matplotlib e Seaborn
- Plotly
- Google Colab / Jupyter Notebook

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| `netflix.ipynb` | Notebook com a análise completa e os gráficos |
| `netflix.py` | Mesma análise exportada como script Python |
| `cópia_de_dados.py` | Exercício extra: análise de uma base de clientes de banco com Pandas e Plotly. Precisa do arquivo `ClientesBanco.csv` na mesma pasta (não incluído no repositório) |

## Como executar

A forma mais simples é abrir o `netflix.ipynb` no [Google Colab](https://colab.research.google.com/) e executar as células em ordem. Para rodar localmente:

```bash
pip install pandas matplotlib seaborn plotly kagglehub
jupyter notebook netflix.ipynb
```
