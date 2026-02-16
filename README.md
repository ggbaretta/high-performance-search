# Product Search API

API Laravel para busca de produtos com foco em **Search Performance** utilizando Meilisearch como motor de busca.

## Stack

- **Laravel 12** - Framework PHP
- **Laravel Scout** - Full-text search abstraction
- **Meilisearch** - Motor de busca de alta performance
- **PostgreSQL** - Banco de dados relacional
- **Docker** - Containerização via Laravel Sail

## Arquitetura de Busca

```
┌─────────────┐     ┌─────────────┐     ┌─────────────────┐
│   Cliente   │────▶│   Laravel   │────▶│   Meilisearch   │
│  (API Call) │     │   Scout     │     │   (Search Index)│
└─────────────┘     └─────────────┘     └─────────────────┘
                           │
                           ▼
                    ┌─────────────┐
                    │  PostgreSQL │
                    │  (Storage)  │
                    └─────────────┘
```

## Por que Meilisearch?

| Feature | Benefício |
|---------|-----------|
| Busca em < 50ms | Respostas instantâneas para o usuário |
| Typo tolerance | Encontra resultados mesmo com erros de digitação |
| Ranking relevante | Resultados ordenados por relevância |
| Filtros facetados | Busca por categoria, preço, etc. |

## Configuração

### 1. Subir os containers

```bash
./vendor/bin/sail up -d
```

### 2. Executar migrations

```bash
./vendor/bin/sail artisan migrate
```

### 3. Indexar produtos existentes

```bash
./vendor/bin/sail artisan scout:import "App\Models\Product"
```

## Variáveis de Ambiente

```env
SCOUT_DRIVER=meilisearch
MEILISEARCH_HOST=http://meilisearch:7700
MEILISEARCH_KEY=masterKey
```

## API Endpoints

### Buscar Produtos

```http
GET /api/products?q={termo}
```

**Exemplo:**
```bash
curl "http://localhost/api/products?q=notebook"
```

**Resposta:**
```json
{
  "status": "success",
  "data": {
    "data": [
      {
        "id": 1,
        "name": "Notebook Pro",
        "description": "Laptop de alta performance",
        "category": "electronics",
        "price": "2999.99"
      }
    ],
    "current_page": 1,
    "per_page": 15,
    "total": 1
  }
}
```

### Criar Produto

```http
POST /api/products
Content-Type: application/json

{
  "name": "Produto X",
  "description": "Descrição do produto",
  "category": "categoria",
  "price": 99.99
}
```

### Remover Produto

```http
DELETE /api/products/{id}
```

## Campos Indexados

O modelo `Product` indexa os seguintes campos para busca:

```php
public function toSearchableArray(): array
{
    return [
        'id' => (int) $this->id,
        'name' => $this->name,
        'description' => $this->description,
        'category' => $this->category,
    ];
}
```

## Comandos Úteis

```bash
# Importar todos os produtos para o índice
sail artisan scout:import "App\Models\Product"

# Limpar índice
sail artisan scout:flush "App\Models\Product"

# Sincronizar configurações do índice
sail artisan scout:sync-index-settings
```

## Performance Tips

1. **Queue indexing** - Habilite `SCOUT_QUEUE=true` para indexação assíncrona
2. **Chunk size** - Ajuste em `config/scout.php` para imports em massa
3. **Filterable attributes** - Configure no Meilisearch para filtros rápidos

## Acessar Meilisearch Dashboard

```
http://localhost:7700
```

## License

MIT
