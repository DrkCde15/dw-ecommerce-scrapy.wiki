# 🛒 Data Warehouse E-Commerce

> **Data warehouse de e-commerce com Scrapy + dbt para scraping e transformação de dados.**

O **Data Warehouse E-Commerce** utiliza Scrapy para coletar dados de produtos de múltiplos sites (Mercado Livre, Amazon, books.toscrape.com), armazena em PostgreSQL e aplica transformações dbt para construir camadas staging e marts.

| | |
|---|---|
| 🐍 **Stack** | Python 3.x, Scrapy, dbt |
| 🗄️ **Banco** | PostgreSQL 16 |
| 🐳 **Deploy** | Podman / Docker |
| 📊 **Transform** | dbt (staging → marts) |
| 🧪 **Testes** | pytest + dbt tests |

---

## 🚀 Getting Started

### Pré-requisitos

- Python 3.x
- PostgreSQL 16
- Podman / Docker

### Instalação

```bash
# Clonar
git clone https://github.com/seu-usuario/03-data-warehouse-ecommerce.git
cd 03-data-warehouse-ecommerce

# Subir PostgreSQL
podman-compose up -d

# Instalar dependências
pip install -r requirements.txt

# Setup dbt
cd dbt
dbt deps
```

### Executar

```bash
# 1. Scrape dos dados
scrapy crawl books
scrapy crawl mercadolivre -a query="celular" -a limit=100
scrapy crawl amazon -a query="notebook" -a pages=3

# 2. Transformar com dbt
cd dbt
dbt run
dbt test

# 3. Gerar documentação
dbt docs generate
dbt docs serve
```

---

## 🏗️ Architecture

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  books.toscrape │────▶│  Scrapy Spiders  │────▶│   PostgreSQL    │
│  Mercado Livre  │     │                  │     │   (raw schema)  │
│  Amazon.com.br  │     └─────────────────┘     └────────┬────────┘
└─────────────────┘                                      │
                                                         │
                                                         ▼
                                                ┌─────────────────┐
                                                │      dbt        │
                                                │  stg_books →    │
                                                │  dim_books      │
                                                └────────┬────────┘
                                                         │
                                                         ▼
                                                ┌─────────────────┐
                                                │   Analytics /   │
                                                │   Notebooks     │
                                                └─────────────────┘
```

---

## 🕷️ Spiders

| Spider | Site | Parâmetros |
|--------|------|------------|
| `books` | books.toscrape.com | — |
| `mercadolivre` | Mercado Livre | `query`, `limit` |
| `amazon` | Amazon.com.br | `query`, `pages` |
| `configurable` | Qualquer site | `config` (JSON/YAML) |
| `products` | Genérico e-commerce | `url`, `selectors` |

### Exemplos de Uso

```bash
# Books (livros)
scrapy crawl books

# Mercado Livre (celulares)
scrapy crawl mercadolivre -a query="celular" -a limit=100

# Amazon (notebooks)
scrapy crawl amazon -a query="notebook" -a pages=3

# Configurável (via YAML)
scrapy crawl configurable -a config=configs/books_toscrape.yml
```

---

## 🔧 Pipelines

| Pipeline | Prioridade | Função |
|----------|------------|--------|
| `CleaningPipeline` | 100 | Normaliza nomes, preços, categorias |
| `ValidationPipeline` | 200 | Rejeita itens com campos obrigatórios faltando |
| `DuplicatesFilterPipeline` | 300 | Remove duplicatas por hash de product_id |
| `PostgresPipeline` | 400 | Batch insert no PostgreSQL |
| `JsonExportPipeline` | — | Exporta para JSON |
| `PandasExportPipeline` | — | Exporta para Parquet |

---

## 🗄️ Database Schema

### Schema `raw`

#### `raw.books`
| Coluna | Tipo | Descrição |
|--------|------|-----------|
| book_id | SERIAL PK | ID único |
| product_id | VARCHAR | ID do produto |
| name | VARCHAR | Nome |
| price | DECIMAL | Preço |
| rating | INTEGER | Avaliação (1-5) |
| availability | VARCHAR | Disponibilidade |
| image_url | VARCHAR | URL da imagem |
| url | VARCHAR | URL original |
| category | VARCHAR | Categoria |
| source | VARCHAR | Fonte |
| scraped_at | DATETIME | Data da coleta |

### dbt Models

#### `stg_books` (View)
- Limpa dados brutos de `raw.books`
- Remove espaços em branco
- Filtra preços > 0

#### `dim_books` (Table)
- Adiciona `rating_label` (Excelente, Bom, Regular, Ruim)
- Calcula `category_avg_price`
- Classifica `price_vs_category` (Acima, Abaixo, Na média)

### dbt Tests

| Teste | Coluna | Tipo |
|-------|--------|------|
| `unique` | book_id | Único |
| `not_null` | name | Não nulo |
| `not_null` | price | Não nulo |
| `freshness` | scraped_at | warn: 7d, error: 30d |

---

## ⚙️ Configuration

### Docker Compose

```yaml
# PostgreSQL
services:
  postgres:
    image: postgres:16
    ports:
      - "5432:5432"
    environment:
      POSTGRES_DB: ecommerce
      POSTGRES_USER: ecommerce
      POSTGRES_PASSWORD: ecommerce123
```

### dbt Profile

```yaml
# dbt/profiles.yml
ecommerce_dw:
  target: dev
  outputs:
    dev:
      type: postgres
      host: localhost
      port: 5432
      dbname: ecommerce
      user: postgres
      password: postgres
      schema: public
      threads: 4
```

### Scrapy Settings

```python
# settings.py
POSTGRES_URL = "postgresql://ecommerce:ecommerce123@localhost:5432/ecommerce"
POSTGRES_TABLE = "raw.books"

ITEM_PIPELINES = {
    'ecommerce_scraper.pipelines.CleaningPipeline': 100,
    'ecommerce_scraper.pipelines.ValidationPipeline': 200,
    'ecommerce_scraper.pipelines.DuplicatesFilterPipeline': 300,
}
```

---

## 📁 Estrutura do Projeto

```
03-data-warehouse-ecommerce/
├── 🐳 docker-compose.yml
├── 📄 requirements.txt
├── 📄 scrapy.cfg
├── 📁 configs/
│   ├── 📄 books_toscrape.yml
│   └── 📄 mercadolivre_celulares.json
├── 📁 scripts/
│   └── 🚀 load_books.py
├── 📁 src/
│   └── 📁 scraping/
│       └── 📁 ecommerce_scraper/
│           ├── ⚙️ settings.py
│           ├── 🔧 pipelines.py
│           └── 🕷️ spiders/
│               ├── 📚 books_spider.py
│               ├── 🛒 mercadolivre_spider.py
│               ├── 📦 amazon_spider.py
│               ├── ⚙️ configurable_spider.py
│               └── 🏷️ products_spider.py
├── 📁 sql/
│   └── 📁 init/
│       └── 📄 init_schema.sql
├── 📁 dbt/
│   ├── 📄 dbt_project.yml
│   ├── 📄 profiles.yml
│   └── 📁 models/
│       ├── 📁 staging/
│       │   └── 📄 stg_books.sql
│       └── 📁 marts/
│           └── 📄 dim_books.sql
├── 📓 notebooks/
└── 🧪 tests/
    ├── test_spiders.py
    └── test_pipelines.py
```

---

## 🤝 Contributing

1. Fork o projeto
2. Crie uma branch (`git checkout -b feature/nova-feature`)
3. Faça suas alterações
4. Rode os testes (`pytest tests/ -v`)
5. Commit (`git commit -m 'Adiciona nova feature'`)
6. Push (`git push origin feature/nova-feature`)
7. Abra um Pull Request