---
name: aegro-estoquista
requires-cli: 0.35.0
description: >-
  Dominio de estoque e insumos do Aegro pela CLI — itens de estoque (posicao
  de um insumo em um local), locais de armazenagem, movimentacoes, elementos e
  catalogos. Use quando pedirem "quanto tem de adubo", "saldo de estoque",
  "cadastrar insumo", "transferir entre locais", "dar entrada de produto no
  estoque", "historico do item"; EN "stock balance", "create an input". NAO
  use para explicar divergencia entre estoque e consumo (use
  /aegro-reconciliacao-estoque) nem para dar entrada de NF-e (use
  /aegro-entrada-nota-fiscal).
---

# Aegro Estoquista

Skill especializada no dominio de estoque e insumos da plataforma Aegro. Cobre itens de estoque
(posicoes), locais de armazenamento, movimentacoes (logs), elementos (insumos) e catalogos.

---

## Fazenda explicita em toda escrita

Diga a fazenda em **cada comando** com `--farm "<Fazenda|farm::key>"`. Nao confie
no `farms select`: o estado e global por maquina, e uma sessao paralela troca o
alvo da outra sem avisar.

Ja aconteceu em producao: a entrega de dois pedidos de compra foi gravada na
fazenda errada exatamente assim. Nada acusou o erro: o pedido apareceu 100%
entregue, o insumo nao entrou no estoque de quem comprou, o saldo ficou negativo
na baixa seguinte e duas manutencoes sairam custeadas em R$ 0,00.

Em sessao de agente, ligue tambem `AEGRO_SAFE_MODE=1`: alem de exigir
`--execute`, ele recusa escrita cuja fazenda nao veio de `--farm`
(`IMPLICIT_FARM_BLOCKED`, exit 4). No envelope do `--dry-run`, confira `farm` e
`farmSource: "flag"` antes de aprovar.

## 1. Vocabulario

| Termo Aegro              | Termo CLI              | Descricao                                                                                 |
|---------------------------|------------------------|-------------------------------------------------------------------------------------------|
| Item de estoque           | `stock item`           | Posicao de estoque = cruzamento de um elemento em um local. Representa "quanto tem onde".  |
| Local de estoque          | `stock location`       | Armazem, deposito, silo ou qualquer local fisico de armazenamento.                         |
| Movimentacao de estoque   | `stock log`            | Registro de entrada, saida, transferencia ou consumo de um item.                           |
| Elemento                  | `elements`             | Insumo agricola. Categorias: DEFENSIVE, FERTILIZER, SEED, ITEM, SERVICE.                  |
| Catalogo                  | `catalogs`             | Base de dados pre-definida de elementos. Somente leitura. Usado como referencia.           |
| Entrada manual            | `stock entry`          | Registra compra ou recebimento. Possui valor monetario.                                    |
| Remocao manual            | `stock removal`        | Registra perda, ajuste ou descarte. Sem valor monetario.                                   |
| Transferencia             | `stock transfer`       | Move quantidade entre dois locais. Sem valor monetario.                                    |
| Consumo por atividade     | log com `activityLogKey` | Automatico. Gerado quando uma atividade realizada com local de estoque consome insumos. Nunca lance saida manual por realizacao: o conserto e pela propria realizacao (`/aegro-agronomo`). |
| Tipo de defensivo         | `--type`               | ACARICIDE, ADJUVANT, ANTICIDE, BACTERICIDE, FUNGICIDE, GROWTH_REGULATOR, HERBICIDE, INSECTICIDE, NEMATICIDE, PHEROMONE, OTHER, UNKNOWN. |
| Tipo de semente           | `--type`               | BEAN, CITRUS, COFFEE, CORN, COTTON, GRAPE, OAT, RICE, RYEGRASS, SORGHUM, SOY, SUGARCANE, WHEAT, MULTI, OTHER. **Soja e `SOY`**, nao `SOYBEAN`. |
| Tipo de item              | `--type`               | ANIMAL_FOOD, FUEL, MACHINE_INPUTS, VETERINARY_PRODUCT, OTHER. Nao existe `GENERAL`.       |
| Unidade de medida         | `--unit`               | **Simbolo**, nao nome: `kg`, `L`, `un`, `t`, `g`, `mL`, `ha`, `m²`. Saca tem o peso no simbolo (`sc 60Kg`) — `sc` sozinho nao existe. Semente comprada pode ser **pesada** (`kg`, `t`, `sc 60Kg`) ou **contada** (`seed`, `mil sem` ou o saco padrao da cultura: milho `sc60k sem`, soja `sc200k sem`, sorgo `sc500k sem`). `sc60k sem` (60 mil sementes) nao e `sc 60Kg` (60 kg). `bag3M sem` e `bag5M sem` sao **embalagens de compra**: nunca a unidade do elemento (o CLI recusa, exit 4; o Aegro responde 422), mas valem no lancamento da compra (item da conta a pagar, conciliacao de NF-e), convertidas para a unidade do item — 4 `bag5M sem` num item em `sc200k sem` entram como 100 `sc200k sem`. |
| Quantidade                | `quantity`             | Objeto: `{"magnitude": X, "unit": "kg"}`. Magnitude pode ser negativa (divergencia).      |
| Associacao financeira     | `set-categories`       | Vincula elemento a categorias financeiras de receita e/ou despesa.                         |

---

## 2. Modelo de Dados

```
FARM
 +-- STOCK_LOCATION (local de armazenamento)
 |     +-- STOCK_ITEM (1:N posicoes de estoque por local)
 |           elementKey -> ELEMENT
 |           locationKey -> STOCK_LOCATION
 +-- ELEMENT (insumo cadastrado na fazenda)
 |     categoria: DEFENSIVE | FERTILIZER | SEED | ITEM | SERVICE
 |     +-- STOCK_ITEM (1:N posicoes em diferentes locais)
 |     +-- set-categories -> FINANCIAL_CATEGORY (ponte com dominio financeiro)
 +-- STOCK_LOG (historico de movimentacoes; NAO tem campo de tipo)
 |     elementKey -> ELEMENT
 |     sourceLocationKey -> local de onde a quantidade sai (em geral stockLocation:: ou company::)
 |     destinationLocationKey -> local onde a quantidade entra (em geral stockLocation:: ou company::)
 |     activityLogKey -> realizacao que consumiu o insumo (activityLog::)
 |     billKey, companyKey -> conta e empresa que originaram o movimento
 +-- CATALOG (base pre-definida, somente leitura)
       +-- CATALOG_ELEMENT (referencia para criar elementos)
```

Relacionamentos-chave:
- STOCK_ITEM = intersecao ELEMENT x STOCK_LOCATION (posicao de estoque).
- STOCK_LOG registra toda movimentacao (entrada, saida, transferencia, consumo). O que ela e se le pelos campos preenchidos (secao 5, "`stock logs` nao tem campo de tipo").
- ACTIVITY_REALIZATION com local de estoque gera STOCK_LOG de consumo automaticamente, com `activityLogKey` = chave da realizacao (dominio atividades).
- CATALOG e somente leitura; serve para buscar elementos padrao do mercado.
- `elements set-categories` conecta estoque ao dominio financeiro.

---

## 3. Regras de Negocio

1. **Quantidade pode ser negativa**: Se remocoes + consumos superam entradas, a posicao fica negativa. Isso indica divergencia de estoque, nao erro. O sistema permite.

2. **Formato de quantidade**: Sempre `{"magnitude": X, "unit": "kg"}`. O campo e `magnitude`, nao `amount` ou `quantity`.

3. **Entry tem valor monetario, Removal e Transfer nao**:
   - `stock entry`: requer `--amount` e `--currency`. Body: `{"amount": {"amount": X, "currencyCode": "BRL"}}`.
   - `stock removal`: NAO possui campo de valor. Apenas `elementKey`, `quantity`, `occurrenceDate`, `sourceLocationKey`.
   - `stock transfer`: NAO possui campo de valor. Possui `sourceLocationKey` E `destinationLocationKey`.

4. **Endpoints de criacao de movimentacao**:
   - Entry: `POST /pub/v1/stock-logs/manual-entries`
   - Removal: `POST /pub/v1/stock-logs/manual-removals`
   - Transfer: `POST /pub/v1/stock-logs` (endpoint generico)

5. **Elementos por categoria tem endpoints especificos**:
   - Defensivos: `POST /pub/v1/elements/defensives` (requer `--type`)
   - Fertilizantes: `POST /pub/v1/elements/fertilizers` (sem `--type`)
   - Sementes: `POST /pub/v1/elements/seeds` (requer `--type`)
   - Itens: `POST /pub/v1/elements/items` (requer `--type`)
   - Servicos: `POST /pub/v1/elements/services` (sem `--type`, sem `--manufacturer`)

6. **set-categories e ponte entre dominios**: Vincula elemento a categorias financeiras via **PATCH (merge parcial)**. O body e **flat** (nao aninhado): cada campo aceita a key direto; **omitir mantem** o valor atual, **`null` limpa** aquele lado (nunca zera o outro). Use `--clear-revenue`/`--clear-expense` na CLI para limpar.

   ```json
   {"revenueFinancialCategory": "financialCategory::abc", "expenseFinancialCategory": "financialCategory::def"}
   ```

7. **Catalogos sao somente leitura**: Nao e possivel criar, editar ou excluir elementos de catalogo. Use-os como referencia para criar seus proprios elementos.

8. **Paginacao padrao**: Todos os filtros usam `requiredPageNumber` e `maximumItemsPerPageCount: 50`.

---

## 4. Referencia de Comandos

### 4.1 stock (itens, locais e movimentacoes)

| Comando                | Tipo     | Parametros obrigatorios                                                     | Parametros opcionais                                      |
|-------------------------|----------|-----------------------------------------------------------------------------|-----------------------------------------------------------|
| `item <key>`            | GET      | `key` (argumento)                                                           | `--output`                                                |
| `location <key>`        | GET      | `key` (argumento)                                                           | `--output`                                                |
| `items`                 | POST     | (nenhum)                                                                    | `--location-key`, `--element-key`, `--crop-key`, `--page` |
| `locations`             | POST     | (nenhum)                                                                    | `--page`                                                  |
| `logs`                  | POST     | (nenhum)                                                                    | `--element-key`, `--start-date`, `--end-date`, `--source-key`, `--dest-key`, `--page` |
| `log <key>`             | GET      | `key` (argumento)                                                           | `--output`                                                |
| `entry`                 | POST     | `--element-key`, `--quantity`, `--unit`, `--date`, `--amount`, `--dest-key` | `--currency` (default BRL), `--observations`              |
| `removal`               | POST     | `--element-key`, `--quantity`, `--unit`, `--date`, `--source-key`           | `--observations`                                          |
| `transfer`              | POST     | `--element-key`, `--quantity`, `--unit`, `--date`, `--source-key`, `--dest-key` | `--observations`                                      |

**Exemplos reais:**

```bash
# Listar todos os itens de estoque de um elemento
aegro stock items --farm "<fazenda>" --element-key element::abc123

# Listar itens em um local especifico
aegro stock items --farm "<fazenda>" --location-key stockLocation::def456

# Listar locais de estoque
aegro stock locations --farm "<fazenda>" --output table

# Consultar historico de movimentacoes de um elemento no periodo da safra
aegro stock logs --farm "<fazenda>" --element-key element::abc123 \
  --start-date 2025-09-01 --end-date 2026-03-13

# Saidas de um local (as entradas vem com --dest-key)
aegro stock logs --farm "<fazenda>" --source-key stockLocation::def456

# Registrar entrada de estoque (compra de 50kg a R$ 500)
aegro stock entry --farm "<fazenda>" --element-key element::abc123 \
  --quantity 50 --unit kg --date 2026-03-13 \
  --amount 500 --currency BRL --dest-key stockLocation::def456

# Registrar remocao de estoque (perda/ajuste de 5kg)
aegro stock removal --farm "<fazenda>" --element-key element::abc123 \
  --quantity 5 --unit kg --date 2026-03-13 \
  --source-key stockLocation::def456 --observations "Perda por validade"

# Transferir 10kg entre locais
aegro stock transfer --farm "<fazenda>" --element-key element::abc123 \
  --quantity 10 --unit kg --date 2026-03-13 \
  --source-key stockLocation::s1 --dest-key stockLocation::s2
```

### 4.2 elements (insumos)

| Comando                  | Tipo     | Parametros obrigatorios            | Parametros opcionais                       |
|---------------------------|----------|------------------------------------|--------------------------------------------|
| `get <key>`               | GET      | `key` (argumento)                  | `--output`                                 |
| `list`                    | POST     | (nenhum)                           | `--category` (repetivel), `--type` (repetivel), `--page` |
| `create-defensive`        | POST     | `--name`, `--type`, `--unit`       | `--manufacturer`, `--observations`         |
| `create-fertilizer`       | POST     | `--name`, `--unit`                 | `--manufacturer`, `--observations`         |
| `create-seed`             | POST     | `--name`, `--type`, `--unit` (massa ou contagem de sementes; nunca `bag3M sem`/`bag5M sem`) | `--manufacturer`, `--observations`         |
| `create-item`             | POST     | `--name`, `--type`, `--unit`       | `--manufacturer`, `--observations`         |
| `create-service`          | POST     | `--name`, `--unit`                 | (nenhum)                                   |
| `get-categories <key>`    | GET      | `element_key` (argumento)          | `--output` (leitura segura; NAO altera nada) |
| `set-categories <key>`    | PATCH    | `element_key` (argumento)          | `--revenue-category-key`, `--expense-category-key`, `--clear-revenue`, `--clear-expense` (merge parcial) |
| `financial-categories <type>` | POST | `category_type` (argumento: `expense`\|`revenue`) | `--element-key` (repetivel), `--page`, `--output` |

**Exemplos reais:**

```bash
# Listar todos os defensivos
aegro elements list --farm "<fazenda>" --category DEFENSIVE

# Listar herbicidas especificamente
aegro elements list --farm "<fazenda>" --category DEFENSIVE --type HERBICIDE

# Listar fertilizantes e sementes
aegro elements list --farm "<fazenda>" --category FERTILIZER --category SEED

# Criar defensivo herbicida
aegro elements create-defensive --farm "<fazenda>" --name "Roundup Original" \
  --type HERBICIDE --unit L --manufacturer "Bayer"

# Criar fertilizante
aegro elements create-fertilizer --farm "<fazenda>" --name "Ureia 46%" --unit kg \
  --manufacturer "Mosaic"

# Criar semente de soja
aegro elements create-seed --farm "<fazenda>" --name "TMG 2381 IPRO" --type SOY --unit kg

# Criar semente de milho controlada em contagem (sacos de 60 mil sementes)
aegro elements create-seed --farm "<fazenda>" --name "AG 8480 PRO4" --type CORN --unit "sc60k sem"

# Criar servico
aegro elements create-service --farm "<fazenda>" --name "Pulverizacao Aerea" --unit ha

# Criar item
aegro elements create-item --farm "<fazenda>" --name "Sacaria 60kg" --type OTHER --unit un

# Vincular elemento a categorias financeiras
aegro elements set-categories --farm "<fazenda>" element::abc123 \
  --revenue-category-key financialCategory::rev1 \
  --expense-category-key financialCategory::exp1

# Consultar a categoria financeira de despesa dos elementos (todos ou filtrando por elemento)
aegro elements financial-categories --farm "<fazenda>" expense
aegro elements financial-categories --farm "<fazenda>" expense --element-key element::abc123
# Categoria de receita de elementos especificos
aegro elements financial-categories --farm "<fazenda>" revenue \
  --element-key element::abc123 --element-key element::def456
```

**Anexo no elemento** (bula, ficha tecnica, foto) — **caso de uso raro**:
poucas pessoas anexam arquivo a elemento do catalogo. **Nao ofereca por conta
propria**; so faca quando o usuario pedir explicitamente para anexar num
elemento.

```bash
aegro files attach --farm "<fazenda>" --entity element --key element::<id> \
  --file ./bula.pdf --execute
```

**So elemento CRIADO NA FAZENDA aceita anexo.** Elemento **importado** (do
catalogo global ou de outro catalogo) e recusado pelo servidor em qualquer
re-save, com 400 generico — o CLI barra antes de subir o arquivo e diz o
motivo. E o mesmo comportamento da tela do app: la o anexo tambem so aparece
no elemento proprio.

**Da para saber ANTES de tentar**: o campo `isImported` de `aegro elements
list` (API publica) prediz o resultado — `true` = importado, nao vai
funcionar — o campo prediz o resultado de forma confiavel.

Nao e caso de borda: **pouco mais da metade do catalogo e importada** e portanto
recusa anexo. A proporcao
varia muito por categoria:

| Categoria | Aceita | Barrado |
|---|---|---|
| FERTILIZER | 0 | **8** |
| PEST | 1 | 7 |
| SEED | 3 | 5 |
| DEFENSIVE | 4 | 4 |
| ITEM | 6 | 2 |
| SERVICE | 6 | 2 |
| ANIMAL | 4 | 0 |
| **Total** | **24** | **28** |

Em fertilizante, espere que NAO va funcionar; em item e servico, espere que
va. Quando barrar, o caminho e anexar pela tela do app.

### 4.3 catalogs (catalogos de referencia)

| Comando                    | Tipo     | Parametros obrigatorios     | Parametros opcionais                           |
|-----------------------------|----------|-----------------------------|------------------------------------------------|
| `list`                      | GET      | (nenhum)                    | `--output`                                     |
| `element-keys <key>`        | GET      | `catalog_key` (argumento)   | `--output`                                     |
| `elements <key>`            | POST     | `catalog_key` (argumento)   | `--category` (repetivel), `--search-text`, `--page` |

**Exemplos reais:**

```bash
# Listar catalogos disponiveis
aegro catalogs list --farm "<fazenda>"

# Listar chaves de elementos de um catalogo
aegro catalogs element-keys --farm "<fazenda>" catalog::abc123

# Buscar elemento no catalogo por nome
aegro catalogs elements --farm "<fazenda>" catalog::abc123 --search-text "Roundup" --category DEFENSIVE

# Listar sementes disponiveis no catalogo
aegro catalogs elements --farm "<fazenda>" catalog::abc123 --category SEED --page 1
```

---

## 5. Gotchas

### CRITICO: `stock logs` nao tem campo de tipo

A saida de `aegro stock logs` e de `aegro stock log <key>` **nao traz tipo de
movimentacao**: `MANUAL_ENTRY`, `MANUAL_REMOVAL`, `TRANSFER` e
`ACTIVITY_CONSUMPTION` nao existem no JSON. Nao achar esses nomes nao quer dizer
que nao houve consumo nem entrada.

**Saldo.** O log **tira** `quantity` do local em `sourceLocationKey` e **poe** no
local em `destinationLocationKey`; lado ausente e fora do estoque. Some por
local, convertendo cada log (`quantity.unit`) para a unidade da posicao em
`stock items`. So converta dentro da mesma grandeza: as unidades de contagem de
semente convertem entre si (1 `bag5M sem` de compra = 25 `sc200k sem` =
5.000 `mil sem`), mas **nunca** para `kg` nem para `un` — o fator depende do PMS do
lote. Se o saldo de uma semente misturar massa e contagem, nao some: mostre as
duas parcelas separadas e sinalize. Destino `company::` e posicao no fornecedor, nao no armazem.
`quantity` 0 nao move saldo — e ajuste de valor (juros ou desconto de parcela,
diferenca de pedido) ou contagem de inventario que bateu: nao conte como compra,
venda nem devolucao.

**Origem.** Leia a tabela de cima para baixo e pare na primeira linha que casar.
Chave que nao se aplica some do JSON (nao vem `null`); "nenhuma das tres" e sem
`activityLogKey`, `billKey` e `companyKey`.

| Chaves no log | O que e | Saldo |
|---|---|---|
| `activityLogKey` | Consumo de realizacao de atividade | sai da origem |
| `billKey`, so destino | Conta: compra ou devolucao de venda | entra no destino |
| `billKey`, so origem | Conta: venda ou devolucao de compra | sai da origem |
| origem e destino | Transferencia; com origem `company::`, em geral entrega de pedido de compra | sai da origem, entra no destino |
| `companyKey` sem `billKey`, so destino `company::` | Pedido de compra (a entrega e outro log, que tira de `company::`) | entra no fornecedor |
| `companyKey` sem `billKey`, so origem | Entrega de venda (romaneio) | sai da origem |
| nenhuma das tres, so destino | Entrada manual (inclusive compra lancada sem conta) ou ganho em contagem de inventario | entra no destino |
| nenhuma das tres, so origem | Saida manual, abastecimento ou manutencao de maquina, perda em contagem de inventario, ou entrega de venda sem comprador | sai da origem |

Log que nao casa com nenhuma linha: aplique so a regra de saldo e mostre o log a
quem opera.

Compra feita por pedido de compra entra pelo pedido e pela entrega. O log com
`billKey` dessa conta so traz o que passou do pedido, ou um ajuste de valor: a
falta dele nao e "entrada nao registrada".

Para separar a ultima linha, case com `aegro fuel-supplies list` e
`aegro maintenances list` do periodo: `stockLocationKey` do evento igual ao
`sourceLocationKey` do log, mesma `occurrenceDate`, insumo em `inputs` e a soma
dos logs igual a quantidade do insumo — evento rateado entre safras vira um log
por safra; tolere diferenca de arredondamento. O que nao casar e saida manual,
perda de inventario ou entrega de venda sem comprador.

`stock logs` so traz movimento com um lado em local de estoque ou fornecedor:
colheita entrando no silo nao aparece. Posicao de `stock items` com `locationKey`
fora de `stockLocation::` e `company::` (silo, contrato de venda) nao tem log
ali; deixe-a fora da comparacao.

Toda listagem aqui devolve 50 por pagina: repita com `--page 2`, `--page 3`...
ate vir uma pagina com menos de 50.

### CRITICO: Formato de valor monetario em entry

O campo `amount` da entrada de estoque usa `currencyCode` (nao `currency`):
```json
{"amount": {"amount": 500.00, "currencyCode": "BRL"}}
```
Isso e DIFERENTE do formato da parcela financeira (`{"amount": X, "currency": "BRL"}`).

### Valor de enumeracao errado volta 422 dizendo o que vale

`create-seed`, `create-item` e `create-defensive` recusam `--type` fora da
enumeracao, e qualquer `create-*` recusa `--unit` que nao seja um simbolo do
sistema. A resposta e **422 e lista os valores aceitos** — e a lista e a fonte
boa, mais atual que qualquer tabela nesta skill. Corrija o valor e repita; nao
mande o usuario para a interface web.

### Semente contada: CLI, liberacao e troca de unidade

- A familia de contagem existe no CLI a partir da 0.35.0. Versao anterior
  recusa `--unit "sc60k sem"` (e as demais) com exit 4, unidade inexistente.
  Confira com `aegro --version`; se for anterior, pare e diga ao operador que
  o CLI instalado ainda nao cadastra semente contada e que atualizar resolve.
  Nao troque por `un` nem por `kg` e nao crie outra cultivar para contornar.
- Se o Aegro responder "As unidades de contagem de sementes ainda não estão
  liberadas para esta fazenda", cadastre em massa so com o peso que o operador
  informar; sem ele, pare e peca a liberacao ao suporte. Nunca use `un`.
- Trocar a unidade de uma cultivar ja cadastrada entre massa (ou `un`) e
  contagem ainda nao e possivel: o Aegro recusa a troca de grandeza. Mantenha a
  unidade dela e diga isso ao operador; nao cadastre uma segunda cultivar em
  contagem para contornar, que o estoque e o historico ficam divididos.

### Ler e atualizar categorias do elemento (merge parcial, NUNCA destrutivo)

- **Ler:** use `aegro elements get-categories <key>` (GET, read-only). **Nunca** use `set-categories` so para "ver" o estado — antes era o unico jeito de inspecionar e podia zerar dados sem querer.
- **Atualizar:** `set-categories` faz **merge parcial (PATCH)** — tocar so a receita NAO apaga a despesa (e vice-versa). Omitir um lado mantem o valor atual. Para limpar um lado explicitamente use `--clear-revenue` / `--clear-expense`.
- **Confira pelo retorno:** valide o estado gravado pelos VALORES retornados, nao so pelo status.
- **Regra CREDITOR/DEBTOR:** receita exige categoria ANALYTIC/CREDITOR; despesa exige ANALYTIC/DEBTOR. Violar retorna `422`. Confira o `operationType` da categoria (`aegro fin-categories get <key>`) antes de associar.

```bash
# Ler antes de mexer
aegro elements get-categories --farm "<fazenda>" element::abc123
# Definir so a despesa (nao mexe na receita)
aegro elements set-categories --farm "<fazenda>" element::abc123 --expense-category-key financialCategory::exp1
# Limpar a receita explicitamente
aegro elements set-categories --farm "<fazenda>" element::abc123 --clear-revenue
```

### Local ou item "nao encontrado" pode ser de outra fazenda

`stock location <key>` e `stock item <key>` que nao acham o registro respondem
"nao encontrado" com exit 0 — a mesma resposta para chave inexistente e para chave
de outra fazenda. A recusa da remessa "nao pertence a fazenda" e o mesmo caso. Antes
de concluir que o local sumiu, confira o `--farm` do comando.

### Transfer usa endpoint generico

Enquanto entry usa `/stock-logs/manual-entries` e removal usa `/stock-logs/manual-removals`, transfer usa o endpoint raiz `/stock-logs`. Nao confunda os endpoints.

### Filtros de logs sem --element-key podem retornar volumes enormes

O endpoint `stock logs` sem filtro de elemento retorna TODAS as movimentacoes da fazenda. Sempre filtre por `--element-key` ou por periodo (`--start-date` / `--end-date`) para evitar respostas enormes.

### Campo "occurrenceDate" no body (nao "date")

O CLI aceita `--date`, mas no body JSON o campo se chama `occurrenceDate`. Isso e tratado pelo CLI, mas e importante saber ao debugar.

### Fertilizante e servico NAO tem --type

Diferente de defensivo, semente e item, os endpoints de criacao de fertilizante e servico nao aceitam `--type`. Enviar `--type` gera erro.

---

## 6. Padroes e Exemplos

### Verificar estoque total de um elemento em todos os locais

```bash
# 1. Listar todas as posicoes do elemento
aegro stock items --farm "<fazenda>" --element-key element::abc123 --output table

# Cada item retorna a quantidade atual no local. Some as magnitudes para o total.
```

### Historico de movimentacoes no periodo de safra

```bash
# Movimentacoes de semente de soja na safra 2025/2026
aegro stock logs --farm "<fazenda>" --element-key element::abc123 \
  --start-date 2025-09-01 --end-date 2026-03-31

# So as saidas desse local; as entradas vem com --dest-key
aegro stock logs --farm "<fazenda>" --element-key element::abc123 \
  --source-key stockLocation::def456 --start-date 2025-09-01
```

### Formula de reconciliacao de estoque

```
Posicao no local = Saldo inicial no local
                 + SUM(quantity dos logs com destinationLocationKey = local)
                 - SUM(quantity dos logs com sourceLocationKey = local)

Para verificar:
1. aegro stock items --farm "<fazenda>" --element-key element::xxx  (posicao atual por local)
2. aegro stock logs --farm "<fazenda>" --element-key element::xxx  (historico inteiro, todas as paginas)
3. Somar os logs por local, convertidos para a unidade da posicao, e comparar
```

Sem `--start-date`, o saldo inicial e zero. Com `--start-date`, ele e a posicao
naquela data, e nenhum comando a devolve: para conferir o saldo, use o historico
inteiro.

O que cada log e (consumo, compra, transferencia...) sai da tabela em
"`stock logs` nao tem campo de tipo", na secao 5.

### Fluxo completo: cadastrar insumo e dar entrada

```bash
# 1. Consultar catalogo para referencia
aegro catalogs elements --farm "<fazenda>" catalog::abc --search-text "Glifosato" --category DEFENSIVE

# 2. Criar o elemento na fazenda
aegro elements create-defensive --farm "<fazenda>" --name "Glifosato 480 SL" \
  --type HERBICIDE --unit L --manufacturer "Nortox"

# 3. Anotar a key retornada (element::xyz789)

# 4. Verificar locais de estoque disponiveis
aegro stock locations --farm "<fazenda>" --output table

# 5. Registrar entrada de compra
aegro stock entry --farm "<fazenda>" --element-key element::xyz789 \
  --quantity 200 --unit L --date 2026-03-13 \
  --amount 3600 --currency BRL \
  --dest-key stockLocation::armazem1 \
  --observations "NF 12345 - Nortox"

# 6. Vincular a categoria financeira de despesa
aegro elements set-categories --farm "<fazenda>" element::xyz789 \
  --expense-category-key financialCategory::defensivos
```

### Transferir estoque entre depositos

```bash
# 1. Verificar posicao no deposito de origem
aegro stock items --farm "<fazenda>" --element-key element::abc123 --location-key stockLocation::origem

# 2. Executar transferencia
aegro stock transfer --farm "<fazenda>" --element-key element::abc123 \
  --quantity 50 --unit L --date 2026-03-13 \
  --source-key stockLocation::origem --dest-key stockLocation::destino

# 3. Verificar posicoes atualizadas
aegro stock items --farm "<fazenda>" --element-key element::abc123 --output table
```

### Buscar elemento no catalogo e criar na fazenda

```bash
# 1. Listar catalogos
aegro catalogs list --farm "<fazenda>"

# 2. Buscar no catalogo
aegro catalogs elements --farm "<fazenda>" catalog::padrao --search-text "Ureia" --category FERTILIZER

# 3. Criar na fazenda baseado nos dados do catalogo
aegro elements create-fertilizer --farm "<fazenda>" --name "Ureia 46%" --unit kg --manufacturer "Petrobras"
```

---

## 7. Anti-padroes

1. **Nao faca removal maior que o disponivel sem avisar.** O sistema permite e cria posicao negativa. Sempre verifique a posicao atual com `aegro stock items --element-key <key>` antes de executar removal.

2. **Nao confunda items (posicao) com logs (historico).** `stock items` mostra quanto tem agora. `stock logs` mostra o que aconteceu ao longo do tempo. Para saber o saldo, use `items`. Para auditoria, use `logs`.

3. **Sempre especifique --element-key em logs.** Sem filtro, `stock logs` retorna todas as movimentacoes da fazenda inteira, potencialmente milhares de registros. Filtre sempre.

4. **Nao tente modificar catalogos.** Catalogos sao somente leitura. Para personalizar um elemento do catalogo, crie um novo elemento na fazenda usando os dados do catalogo como referencia.

5. **Nao envie --type ao criar fertilizante ou servico.** Esses endpoints nao aceitam tipo. Defensivo, semente e item aceitam e exigem `--type`.

6. **Nao chame 422 de instabilidade.** Se um `create-*` recusar, leia a mensagem: em `--type` e `--unit` ela lista os valores aceitos. Repetir a mesma chamada nao muda nada, e mandar para a interface web esconde um valor errado que vai voltar na proxima.

7. **Nao confunda endpoints de movimentacao.** Entry usa `/manual-entries`, removal usa `/manual-removals`, transfer usa o endpoint raiz `/stock-logs`. Usar o endpoint errado causa erro ou comportamento inesperado.

8. **Nao esqueca set-categories apos criar elemento.** Sem a associacao financeira, lancamentos de compra desse insumo nao serao classificados corretamente no financeiro.

## 8. Link do Item de Estoque

Depois de uma movimentacao, ofereca o link que abre o **historico daquele
insumo naquele local** — e onde a pessoa confere se a movimentacao caiu
certo:

```
{host}/farm/{farmId}?elementId={elementId}&locationId={locationId}&tab=stockItemHistory#farm-stock
```

Os tres ids saem da resposta do proprio `stock entry|removal|transfer`
(`StockLog`): `farmKey`, `elementKey` e `destinationLocationKey` (na entrada
e na transferencia) ou `sourceLocationKey` (na saida). Escolha o local que
a pessoa quer conferir.

**Nao existe link direto para a movimentacao (`stockLog`) em si** — so para
o item. Tambem nao existe para elemento, local de estoque nem catalogo.

Regras que nao podem ser puladas (detalhe em `/aegro-operacional`, secao
"Link Direto para a Entidade"): host vem do `--env` da sessao
(`https://app.aegro.com.br` em prod, `https://app.staging.aegro.io` em
staging), a URL usa a chave **sem** o prefixo `tipo::`, e link com aba
invalida **nao da erro** — cai na home da fazenda em silencio. Nunca invente
template por analogia.
