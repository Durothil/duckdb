# Relatório de Viabilidade: Adoção do DuckDB no Barreira Legal Desktop (BLD)

## Contexto

O Barreira Legal Desktop (BLD) é uma aplicação Electron que funciona como ponte entre o SaaS jurídico Lysis e uma interface desktop rica. O fluxo de dados é unidirecional: Playwright → SQLite (cache) → Fastify API → React frontend. Em sessões anteriores, foi analisada e aprovada a integração do **KuzuDB** como camada de grafo complementar ao SQLite. Este relatório avalia a viabilidade de adotar **DuckDB** como terceiro motor de banco de dados embarcado, focando em capacidades analíticas (OLAP) que complementem tanto o SQLite (OLTP/cache) quanto o KuzuDB (grafos).

---

## 1. O que é o DuckDB

DuckDB é um banco de dados analítico (OLAP) embarcado, frequentemente descrito como "o SQLite para analytics". Principais características:

| Aspecto | Detalhe |
|---------|---------|
| **Tipo** | OLAP colunar, in-process (sem servidor) |
| **Licença** | MIT (permanente, via DuckDB Foundation) |
| **Linguagem** | C++ com bindings para Node.js, Python, R, Java, Wasm |
| **Execução** | Vetorizada por colunas (batch processing) |
| **SQL** | Dialeto rico: window functions, CTEs recursivas, PIVOT, UNPIVOT, GROUP BY ALL, SELECT * EXCLUDE, tipos complexos (ARRAY, STRUCT, MAP, LIST) |
| **Formatos** | Lê CSV, JSON, Parquet, Arrow, Excel nativamente |
| **Extensões** | Sistema modular: sqlite_scanner, fts, vss, httpfs, spatial, duckpgq, etc. |

---

## 2. Compatibilidade com SQLite

### 2.1 Extensão `sqlite_scanner` (built-in, mantida pelo time DuckDB)

O DuckDB possui uma extensão oficial `sqlite_scanner` que permite:

- **Leitura direta** de arquivos `.db` SQLite sem cópia de dados
- **Escrita** de volta para SQLite
- **ATTACH** de bancos SQLite como se fossem schemas DuckDB nativos
- **Concorrência**: leitura paralela com SQLite, escrita serializada via locks do SQLite

```sql
INSTALL sqlite;
LOAD sqlite;
ATTACH 'lysis-cache.db' AS lysis (TYPE sqlite);
SELECT * FROM lysis.processos WHERE status = 'Ativo';
```

### 2.2 Mapeamento de Tipos

| SQLite | DuckDB |
|--------|--------|
| INTEGER | BIGINT |
| TEXT/CHAR/CLOB | VARCHAR |
| REAL/FLOAT/DOUBLE | DOUBLE |
| BLOB | BLOB |
| DATE | DATE |
| DATETIME/TIMESTAMP | TIMESTAMP |

**Impacto para o BLD**: Como o BLD armazena a maioria dos campos como `text()` no Drizzle (incluindo datas em formato BR `DD/MM/YYYY` e valores monetários como `R$ 1.234,56`), o DuckDB leria tudo como VARCHAR e permitiria transformações analíticas on-the-fly via funções SQL.

### 2.3 Modo de Operação no BLD

O DuckDB pode operar de duas formas:
1. **ATTACH direto**: Lê do `lysis-cache.db` em tempo real (zero cópia de dados)
2. **Importação**: Copia dados do SQLite para formato colunar DuckDB (mais rápido para analytics pesadas)

**Recomendação**: ATTACH direto para queries ad-hoc; importação periódica para dashboards/relatórios pesados.

---

## 3. API Node.js

### 3.1 Pacote Atual: `@duckdb/node-api` (Node Neo)

O pacote legado `duckdb` no npm foi **descontinuado**. O novo pacote oficial é `@duckdb/node-api`:

```typescript
import { DuckDBInstance } from '@duckdb/node-api';

const instance = await DuckDBInstance.create(':memory:');
const connection = await instance.connect();

// Carregar extensão SQLite
await connection.run('INSTALL sqlite; LOAD sqlite;');
await connection.run("ATTACH 'lysis-cache.db' AS lysis (TYPE sqlite)");

// Query analítica direta sobre o cache SQLite
const reader = await connection.runAndReadAll(`
  SELECT advogado, COUNT(*) as total,
         SUM(TRY_CAST(REPLACE(REPLACE(REPLACE(valor_causa, 'R$', ''), '.', ''), ',', '.') AS DOUBLE)) as soma_valor
  FROM lysis.processos
  WHERE status = 'Ativo'
  GROUP BY advogado
  ORDER BY soma_valor DESC
`);
const rows = reader.getRowObjects();
```

### 3.2 Características da API

- Promises nativas (sem wrappers async)
- Suporte lossless a todos os tipos DuckDB
- Usa binários pré-compilados (não recompila DuckDB do fonte)
- Plataformas: Linux x64/arm64, macOS x64/arm64, Windows x64

---

## 4. Funcionalidades que o DuckDB Habilitaria

### 4.1 Analytics Avançadas (OLAP)

**O que existe hoje no BLD** (implementação atual em `src/server/routes/`):

| Funcionalidade | Implementação Atual | Limitação |
|---|---|---|
| Gráficos (`graficos.ts`) | GROUP BY simples + parsing de moeda em JS | Sem window functions, sem percentis, sem tendências |
| Controladoria (`controladoria.ts`) | N queries separadas com COUNT/GROUP BY | Cada ranking é uma query independente; sem cross-tabulation |
| Relatórios (`relatorios.ts`) | SELECT com 50+ subqueries correlatas | Extremamente pesado; cada campo computado é um subquery |
| Dashboard stats | Contagens simples | Sem séries temporais, sem comparações período-a-período |
| FTS (busca textual) | SQLite FTS5 (4 tabelas indexadas) | Funciona bem, não precisa ser substituída |

**O que DuckDB adicionaria**:

#### 4.1.1 Window Functions e Analytics SQL
```sql
-- Ranking de advogados com % cumulativo (impossível hoje sem JS manual)
SELECT advogado, total,
       total * 100.0 / SUM(total) OVER() as percentual,
       SUM(total) OVER(ORDER BY total DESC) * 100.0 / SUM(total) OVER() as pareto_cumulativo
FROM (SELECT advogado, COUNT(*) as total FROM lysis.processos GROUP BY advogado)
ORDER BY total DESC;

-- Tendência de novos processos por mês (série temporal)
SELECT strftime(CAST(
  substr(data_distribuicao,7,4)||'-'||substr(data_distribuicao,4,2)||'-01' AS DATE
), '%Y-%m') as mes,
       COUNT(*) as novos,
       LAG(COUNT(*), 1) OVER(ORDER BY mes) as mes_anterior,
       COUNT(*) - LAG(COUNT(*), 1) OVER(ORDER BY mes) as variacao
FROM lysis.processos
WHERE data_distribuicao IS NOT NULL
GROUP BY mes ORDER BY mes;
```

#### 4.1.2 Relatórios Complexos sem Subqueries
A rota `relatorios.ts` hoje usa até 50+ subqueries correlatas (`COMPUTED_CAMPOS`). DuckDB resolve isso com JOINs analíticos eficientes:

```sql
-- Em vez de 50 subqueries, um único JOIN com window functions
SELECT p.*,
       COUNT(pt.*) OVER(PARTITION BY p._lysis_isn) as partes_count,
       STRING_AGG(pt.nome, '; ') OVER(PARTITION BY p._lysis_isn) as partes_nomes,
       COUNT(a.*) OVER(PARTITION BY p._lysis_isn) as andamentos_count,
       MAX(a.data) OVER(PARTITION BY p._lysis_isn) as ultimo_andamento
FROM lysis.processos p
LEFT JOIN lysis.partes pt ON pt.processo_isn = p._lysis_isn
LEFT JOIN lysis.andamentos a ON a.processo_isn = p._lysis_isn;
```

#### 4.1.3 PIVOT e Cross-Tabulation
```sql
-- Tabela cruzada: Status × Risco (impossível hoje)
PIVOT lysis.processos
ON risco IN ('Possivel', 'Provavel', 'Remoto')
USING COUNT(*)
GROUP BY status;
```

#### 4.1.4 Parsing Nativo de Moeda e Datas
Hoje o BLD faz parsing de moeda brasileira em JavaScript (`parseBRCurrency` em `graficos.ts`). DuckDB pode fazer isso em SQL:
```sql
-- Parsing de R$ 1.234,56 direto em SQL
SELECT TRY_CAST(
  REPLACE(REPLACE(REPLACE(valor_causa, 'R$', ''), '.', ''), ',', '.')
  AS DOUBLE
) as valor_numerico
FROM lysis.processos;
```

#### 4.1.5 Estatísticas Descritivas
```sql
-- Quartis, mediana, desvio padrão de valor_causa (impossível hoje)
SELECT
  QUANTILE_CONT(valor_numerico, 0.25) as q1,
  QUANTILE_CONT(valor_numerico, 0.50) as mediana,
  QUANTILE_CONT(valor_numerico, 0.75) as q3,
  STDDEV(valor_numerico) as desvio_padrao,
  AVG(valor_numerico) as media
FROM (
  SELECT TRY_CAST(REPLACE(REPLACE(REPLACE(valor_causa,'R$',''),'.',''),',','.') AS DOUBLE) as valor_numerico
  FROM lysis.processos WHERE valor_causa IS NOT NULL
);
```

### 4.2 Extensão DuckPGQ (Graph Queries via SQL/PGQ)

O DuckDB possui a extensão comunitária **DuckPGQ** que implementa o padrão **SQL/PGQ** (ISO SQL:2023) para queries de grafo:

```sql
INSTALL duckpgq FROM community;
LOAD duckpgq;

-- Criar property graph sobre as tabelas existentes do SQLite
CREATE PROPERTY GRAPH lysis_graph
VERTEX TABLES (
  lysis.processos LABEL Processo,
  lysis.pessoas LABEL Pessoa
)
EDGE TABLES (
  lysis.partes SOURCE KEY(processo_isn) REFERENCES processos(_lysis_isn)
              DESTINATION KEY(nome) REFERENCES pessoas(nome)
              LABEL EhParte
);

-- Query de grafo via SQL/PGQ
FROM GRAPH_TABLE(lysis_graph
  MATCH (p:Pessoa)-[r:EhParte]->(proc:Processo)
  WHERE p.nome = 'Joao Silva'
  COLUMNS (proc.titulo, proc.status)
);
```

**Nota importante**: O DuckPGQ é **complementar** ao KuzuDB, não um substituto. O KuzuDB é otimizado para traversals multi-hop, algoritmos de grafo (PageRank, Louvain, shortest path), e armazenamento persistente de grafos. O DuckPGQ oferece pattern matching SQL-nativo para queries pontuais sobre dados relacionais existentes, sem necessidade de materializar um grafo separado.

### 4.3 Extensão VSS (Vector Similarity Search)

```sql
INSTALL vss; LOAD vss;
-- Busca por similaridade semântica (útil para name resolution no Kuzu)
CREATE TABLE embeddings (nome VARCHAR, vec FLOAT[384]);
CREATE INDEX idx ON embeddings USING HNSW(vec);
SELECT nome FROM embeddings ORDER BY array_distance(vec, [0.1, 0.2, ...]) LIMIT 5;
```

**Caso de uso no BLD**: A resolução de nomes textuais para ISNs (problema central identificado no relatório Kuzu) poderia usar embeddings vetoriais para match fuzzy.

### 4.4 Exportação de Dados

```sql
-- Exportar para Parquet (backup analítico compacto)
COPY (SELECT * FROM lysis.processos) TO 'processos.parquet' (FORMAT PARQUET);

-- Exportar para CSV com formatação
COPY (SELECT * FROM lysis.processos) TO 'relatorio.csv' (HEADER, DELIMITER ',');

-- Exportar para JSON
COPY (SELECT * FROM lysis.processos) TO 'processos.json' (FORMAT JSON);
```

---

## 5. Funcionalidades Existentes que Poderiam ser Substituídas ou Incrementadas

### 5.1 Substituição Recomendada

| Funcionalidade Atual | Arquivo | Problema Atual | Solução DuckDB |
|---|---|---|---|
| Parsing de moeda BR em JS | `graficos.ts:51-56` | `parseBRCurrency()` executado row-by-row em JavaScript | `TRY_CAST` + `REPLACE` em SQL, processado vetorialmente |
| Agregações de gráficos | `graficos.ts:108-157` | Sum/avg calculados em JS após fetch de todas as rows | Agregação em SQL com window functions, percentis, etc. |
| Relatórios com 50+ subqueries | `relatorios.ts:113-204` | `COMPUTED_CAMPOS` com subqueries correlatas extremamente pesados | JOINs laterais + window functions em DuckDB |
| Conversão de datas BR→ISO | `controladoria.ts:13` | `CASE WHEN` manual com `substr` | `strptime(data, '%d/%m/%Y')` nativo do DuckDB |
| Dashboard stats (contagens) | Múltiplas queries separadas | N roundtrips ao SQLite | Uma única query DuckDB com múltiplas agregações |

### 5.2 Incremento (Funcionalidades Novas)

| Funcionalidade Nova | Impacto | Complexidade |
|---|---|---|
| Séries temporais (tendências por mês/trimestre) | Alto — permite ver evolução do contencioso | Baixa — window functions |
| Análise de Pareto (80/20) | Alto — identifica advogados/clientes mais relevantes | Baixa — percentual cumulativo |
| Cross-tabulation (PIVOT) | Médio — tabelas cruzadas status×risco, advogado×tipo | Baixa — PIVOT nativo |
| Estatísticas descritivas (mediana, quartis, desvio) | Alto — provisioning financeiro mais preciso | Baixa — funções estatísticas nativas |
| Exportação Parquet/CSV/JSON nativa | Médio — relatórios em múltiplos formatos | Mínima — `COPY TO` |
| Queries de grafo ad-hoc via DuckPGQ | Médio — pattern matching sem KuzuDB para queries simples | Média — configuração do property graph |
| Busca vetorial (VSS) para name resolution | Alto — melhora a resolução fuzzy de nomes | Média — geração de embeddings |

### 5.3 Não Substituir

| Funcionalidade | Motivo para Manter |
|---|---|
| SQLite como cache principal | DuckDB é OLAP — não é otimizado para upserts frequentes do sync |
| FTS5 (busca textual) | FTS5 do SQLite já funciona bem e está integrado; a FTS do DuckDB é experimental |
| Drizzle ORM | Mantém type-safety nas operações CRUD; DuckDB seria usado para analytics puras |
| KuzuDB para grafos | KuzuDB é superior para traversals profundos, algoritmos de grafo, e persistência |
| WAL mode + concorrência do SQLite | Essencial para sync em background; DuckDB leria via ATTACH |

---

## 6. Arquitetura Proposta (Três Motores Complementares)

```
┌─────────────────────────────────────────────────────────┐
│                   Barreira Legal Desktop                 │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  ┌─────────────┐  ┌──────────────┐  ┌───────────────┐  │
│  │   SQLite     │  │   DuckDB     │  │   KuzuDB      │  │
│  │  (Cache/     │──│  (Analytics/ │  │  (Grafo/      │  │
│  │   OLTP)      │  │   OLAP)      │  │   Relações)   │  │
│  └──────┬───────┘  └──────┬───────┘  └──────┬────────┘  │
│         │                 │                  │           │
│  - Upserts do sync  - Window functions  - Traversals    │
│  - CRUD básico      - PIVOT/UNPIVOT    - PageRank       │
│  - FTS5 busca       - Estatísticas     - Shortest path  │
│  - Drizzle ORM      - Exportação       - Comunidades    │
│  - Audit log        - Séries temporais - Name resolution│
│  - WAL concurrency  - Cross-tabulation - Impact analysis│
│                     - ATTACH ao SQLite                  │
│                     - DuckPGQ (grafos                   │
│                       ad-hoc simples)                   │
└─────────────────────────────────────────────────────────┘
```

---

## 7. Análise de Riscos e Mitigações

| Risco | Probabilidade | Impacto | Mitigação |
|---|---|---|---|
| Overhead de memória (3 DBs) | Média | Médio | DuckDB é lazy; carrega dados sob demanda. Pode ser instanciado apenas quando analytics são solicitadas |
| Conflito de lock com SQLite | Baixa | Alto | DuckDB sqlite_scanner respeita locks do SQLite; leitura paralela é suportada |
| Complexidade de manutenção | Média | Médio | DuckDB é usado apenas para rotas analytics; SQLite e Drizzle continuam para CRUD |
| `@duckdb/node-api` estabilidade | Baixa | Médio | Pacote oficial mantido pelo DuckDB Labs; versão 1.5.0+ |
| Tamanho do binário Electron | Baixa | Baixo | DuckDB binário nativo ~30MB; aceitável para desktop |
| Colisão de símbolos SQLite | Média | Alto | `sqlite_scanner` nota que múltiplas cópias do SQLite podem causar erros. Testar cuidadosamente com `better-sqlite3` |

**Risco crítico**: A colisão de símbolos entre o `better-sqlite3` (já usado no BLD) e o `sqlite_scanner` do DuckDB precisa ser testada. Se houver conflito, a alternativa é que o DuckDB leia o arquivo SQLite diretamente sem a extensão, ou que se use importação explícita de dados.

---

## 8. Compatibilidade com KuzuDB

O DuckDB e KuzuDB são **altamente compatíveis** e inclusive projetados para trabalhar juntos:

- KuzuDB possui extensão nativa para **ATTACH de bancos DuckDB**
- Ambos são embarcados, in-process, MIT
- Fluxo possível: SQLite → DuckDB (analytics) → KuzuDB (grafos)
- O DuckDB pode servir como camada intermediária de transformação de dados antes de popular o KuzuDB
- DuckPGQ complementa KuzuDB para queries de grafo simples sem sair do DuckDB

---

## 9. Estimativa de Esforço

| Fase | Descrição | Dias |
|---|---|---|
| **0** | Spike: instalar `@duckdb/node-api`, testar ATTACH ao `lysis-cache.db`, verificar colisão de símbolos | 1 |
| **1** | Módulo `src/cache/analytics-db.ts`: singleton DuckDB, ATTACH ao SQLite, helpers de query | 1-2 |
| **2** | Novas rotas analíticas: `/api/analytics/tendencias`, `/api/analytics/pareto`, `/api/analytics/estatisticas`, `/api/analytics/pivot` | 2-3 |
| **3** | Refatorar rotas existentes: `graficos.ts`, `controladoria.ts`, `relatorios.ts` para usar DuckDB | 2-3 |
| **4** | Exportação de dados: endpoint para exportar relatórios em Parquet/CSV/JSON | 1 |
| **5** | MCP tools analíticas para Claude Desktop | 1 |
| **Total** | | **8-11 dias** |

---

## 10. Conclusão e Recomendação

### Viabilidade: **Alta — Recomendado**

A adoção do DuckDB no BLD é **viável e recomendada** pelos seguintes motivos:

1. **Complementaridade perfeita**: SQLite (cache OLTP) + DuckDB (analytics OLAP) + KuzuDB (grafos) formam uma tríade completa sem sobreposição significativa
2. **Zero cópia de dados**: Via `sqlite_scanner`, DuckDB lê diretamente do cache SQLite existente
3. **Ganho imediato**: As rotas de relatórios e gráficos atuais têm limitações claras (parsing JS, subqueries excessivos) que DuckDB resolve nativamente
4. **Funcionalidades novas de alto valor**: Séries temporais, Pareto, estatísticas descritivas, PIVOT, e exportação multi-formato são capacidades que o SQLite simplesmente não oferece
5. **Baixo risco**: Arquitetura read-only, degradação graciosa (se DuckDB falhar, rotas existentes em SQLite continuam funcionando), MIT license
6. **Ecossistema Node.js maduro**: `@duckdb/node-api` é o pacote oficial com Promises nativas e suporte completo a tipos

### Próximos Passos

1. Executar **Fase 0** (spike) para validar a integração com `better-sqlite3` e confirmar ausência de colisão de símbolos
2. Se validado, implementar as fases 1-5 em paralelo ou após a integração do KuzuDB
3. A ordem ideal seria: KuzuDB primeiro (resolve relações), depois DuckDB (analytics sobre dados já relacionados)

---

## Arquivos Críticos do BLD Referenciados

| Arquivo | Relevância |
|---|---|
| `src/cache/db.ts` | Singleton SQLite — padrão a seguir para DuckDB |
| `src/cache/schema.ts` | 27 tabelas — schema que DuckDB leria via ATTACH |
| `src/server/routes/graficos.ts` | Candidato a refatoração com DuckDB |
| `src/server/routes/controladoria.ts` | Candidato a refatoração com DuckDB |
| `src/server/routes/relatorios.ts` | Maior beneficiário — 50+ subqueries correlatas |
| `src/shared/config.ts` | Adicionar configuração do DuckDB |
| `docs/RELATORIO_VIABILIDADE_KUZU.md` | Referência de padrão para este relatório |

---

## Fontes

- [DuckDB — Site Oficial](https://duckdb.org/)
- [DuckDB SQLite Extension](https://duckdb.org/docs/stable/core_extensions/sqlite)
- [DuckDB Node.js Neo API](https://duckdb.org/docs/stable/clients/node_neo/overview)
- [@duckdb/node-api no npm](https://www.npmjs.com/package/@duckdb/node-api)
- [DuckDB VSS Extension](https://duckdb.org/docs/stable/core_extensions/vss)
- [DuckPGQ — SQL/PGQ para DuckDB](https://duckpgq.org/)
- [DuckDB Graph Queries Blog](https://duckdb.org/2025/10/22/duckdb-graph-queries-duckpgq)
- [KuzuDB DuckDB Extension](https://docs.kuzudb.com/extensions/attach/duckdb/)
- [The Harmony of DuckDB, Kùzu and LanceDB](https://thedataquarry.com/blog/embedded-db-1/)
- [Repositório DuckDB (analisado)](https://github.com/duckdb/duckdb)
- [Repositório duckdb-sqlite](https://github.com/duckdb/duckdb-sqlite)
