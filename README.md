<picture>
  <source media="(max-width: 600px)" srcset="docs/images/abertura-celular.svg">
  <img src="docs/images/abertura.svg" width="100%" alt="Títulos da Netflix por ano de entrada no catálogo, de 2008 a 2021. O pico é 2019, com 2.016 títulos.">
</picture>

# Pipeline ETL Netflix

Pipeline em Python que lê o catálogo público da Netflix, limpa e enriquece os dados, grava no PostgreSQL e gera gráficos e relatórios. São 8.807 títulos: 6.131 filmes e 2.676 séries. Dez não têm data de entrada e ficam fora da imagem acima.

[Rodar agora](#rodar) | [O que os dados mostram](#resultados) | [Página do projeto](https://thiago-code-lab.github.io/data-engineering-netflix/)

## O que a transformação faz

<picture>
  <source media="(max-width: 600px)" srcset="docs/images/colunas-celular.svg">
  <img src="docs/images/colunas.svg" width="100%" alt="As 12 colunas do CSV passam pela transformação e chegam ao banco com mais 20 colunas criadas.">
</picture>

| Etapa | Arquivo | O que faz |
| --- | --- | --- |
| Extrair | `src/extract.py` | Lê o CSV e tenta outra codificação se a primeira falhar |
| Transformar | `src/transform.py` | Trata valores vazios, converte datas e durações e cria 20 colunas |
| Carregar | `src/load.py` | Grava no PostgreSQL em blocos de 1.000 linhas e confere a contagem no fim |
| Analisar | `src/visualizations.py` | Gera quatro painéis em PNG, um relatório e consultas SQL |

O `src/pipeline.py` chama as etapas em ordem.

<a id="rodar"></a>

## Rodar

Você precisa do Python 3.8 a 3.11, por causa das versões fixadas em `requirements.txt`.

**1. Baixe o projeto e as dependências**

```bash
git clone https://github.com/Thiago-code-lab/data-engineering-netflix.git
cd data-engineering-netflix
pip install -r requirements.txt
```

**2. Baixe os dados**

O CSV não vem no repositório. Baixe o conjunto [Netflix Movies and TV Shows](https://www.kaggle.com/datasets/shivamb/netflix-shows) no Kaggle e deixe o arquivo uma pasta acima do projeto:

```text
sua-pasta/
├── netflix_titles.csv
└── data-engineering-netflix/
```

**3. Teste sem banco de dados**

```bash
python demo_pipeline.py
```

Extrai, transforma e gera os gráficos em `output/`.

**4. Rode completo, com PostgreSQL**

Copie `.env.example` para `.env`, troque a senha nos dois lugares e suba o banco com Docker:

```bash
cp .env.example .env
docker compose up -d
python src/pipeline.py
```

<a id="resultados"></a>

## O que os dados mostram

- O catálogo cresceu mais em 2019, com 2.016 títulos. Em 2015 tinham sido 82.
- Filmes duram em média 99,6 minutos.
- 15% dos títulos são produções de mais de um país.
- Os títulos se dividem em 86 países e 36 gêneros principais.

Os dados vão até setembro de 2021, então a queda daquele ano é só de um ano incompleto.

<details>
<summary>Ver os quatro painéis gerados</summary>

![Entrada de títulos ao longo do tempo](output/netflix_temporal_analysis_20250801_195228.png)

![Conteúdo](output/netflix_content_analysis_20250801_195228.png)

![Países](output/netflix_geographic_analysis_20250801_195228.png)

![Gêneros](output/netflix_genre_analysis_20250801_195228.png)

</details>

O [relatório completo](output/netflix_analysis_report_20250801_195232.md) e as [consultas SQL](output/netflix_sql_queries_20250801_195233.sql) também estão em `output/`.

<details>
<summary>As 20 colunas criadas</summary>

| Grupo | Colunas |
| --- | --- |
| Data de entrada | `date_added_year`, `date_added_month`, `date_added_day_of_week`, `content_age_when_added` |
| Lançamento e duração | `decade`, `duration_value`, `duration_unit` |
| Tipo e classificação | `is_movie`, `is_tv_show`, `rating_category` |
| Contagens | `cast_count`, `director_count`, `country_count`, `listed_in_count`, `genre_diversity` |
| País e gênero | `primary_country`, `is_international`, `primary_genre` |
| Descrição | `description_length`, `description_word_count` |

</details>

## Tecnologias

Python, Pandas, SQLAlchemy, PostgreSQL, Docker, Matplotlib e Seaborn.

Feito por [Thiago Cardoso](https://github.com/Thiago-code-lab), sob a [licença MIT](LICENSE). Projeto de estudo, sem ligação com a Netflix.
