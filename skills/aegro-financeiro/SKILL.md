---
name: aegro-financeiro
requires-cli: 0.37.0
description: >-
  Referencia do dominio financeiro do Aegro pela CLI — lancamentos (bills),
  parcelas, categorias, contas bancarias, empresas, pedidos de compra e
  contratos de venda: vocabulario, contrato de cada comando, regras de negocio
  e armadilhas. Use quando precisar da sintaxe ou da regra exata de um comando
  financeiro, "como funciona parcela no Aegro", "quais campos o create-bill
  aceita", "listar contas", "baixar parcela", "criar contrato de venda",
  "rateio por item"; EN "financial commands reference", "how do installments
  work", "sale contracts". NAO use como guia passo a passo de lancamento (use
  /aegro-lancamento-financeiro), para conciliacao bancaria (use
  /aegro-conciliacao-bancaria) nem para migracao de categoria em massa (use
  /aegro-migracao-categorias).
---

# Aegro Financeiro

Skill especializada no dominio financeiro da plataforma Aegro. Cobre lancamentos (bills),
parcelas (installments), categorias financeiras, contas bancarias, empresas e ordens de compra.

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

| Termo Aegro             | Termo CLI              | Descricao                                                                                  |
|--------------------------|------------------------|--------------------------------------------------------------------------------------------|
| Lancamento financeiro    | `bill`                 | Registro contabil pai. Agrupa uma ou mais parcelas.                                        |
| Parcela                  | `installment`          | Fracao de pagamento de um lancamento. Possui valor, vencimento e status.                   |
| Categoria financeira     | `fin-categories`       | Classificacao contabil hierarquica, UMA por lancamento no nivel da bill; em bills com `inputs`, cada item pode ter a sua PROPRIA (ver regra 12). SYNTHETIC (nao recebe lancamento) ou ANALYTIC (recebe). **NAO e "agrupador financeiro"** - ver linha abaixo. |
| Agrupador financeiro     | `tags` (`relationType=BILL`) | Rotulo transversal do lancamento; um lancamento pode ter VARIOS. E a aba "Financeiro" da tela Cadastros > Agrupadores. **NAO e categoria financeira** e nao tem hierarquia nem codigo contabil. Comando: `aegro tags create --farm "<fazenda>" --relation-type BILL`. |
| Tipo de operacao (bill)  | `--operation-type`     | REVENUE (receita) ou EXPENSE (despesa). Usado no filtro de installments.                   |
| Tipo de operacao (cat)   | `--operation-type`     | CREDITOR (credora) ou DEBTOR (devedora). Usado em categorias financeiras.                  |
| Status da parcela        | `--status`             | PAID (paga) ou NOT_PAID (pendente).                                                       |
| Conta bancaria           | `bank-accounts`        | Conta onde parcelas sao vinculadas. Possui saldo e saldo inicial.                          |
| Empresa                  | `companies`            | Fornecedor, cliente ou transportadora vinculado a fazenda.                                 |
| Ordem de compra          | `purchase-orders`      | Pedido de compra vinculado a uma empresa, com itens e valores.                             |
| Realizar                 | `realize`              | Ato de marcar parcelas como pagas em lote, na data e na conta AGENDADAS. Pago em outra data ou conta, ou com desconto/juros: `settle-installments`. |
| Baixa ajustada em lote   | `settle-installments`  | Baixa uma ou varias parcelas com data do pagamento, desconto, juros e conta. Atomico, com `/preview` do servidor. |
| Vencimento em lote       | `update-installments`  | Altera o vencimento de parcelas JA lancadas. Atomico, com `/preview` do servidor no dry-run. |
| Reabrir baixa            | `reopen-installments`  | Desfaz pagamento feito por engano. APAGA desconto e juros junto; `--confirm-undo` em toda escrita (so o `--dry-run` dispensa). |
| Tipo de categoria        | `--type`               | SYNTHETIC (nao recebe lancamentos, agrupa) ou ANALYTIC (recebe lancamentos diretamente).   |
| Tipo de conta (bill)     | `--bill-type`          | PAYABLE (a pagar) ou RECEIVABLE (a receber).                                               |
| Status da categoria      | `--status`             | ACTIVE ou INACTIVE.                                                                       |
| Documento fiscal         | `fiscalNumber`         | Objeto aninhado com `code`, `fiscalNumberType` (CPF/CNPJ) e `countryCode`.                |
| Item do lancamento       | `inputs`               | Insumo/produto dentro da bill. Cada item pode ter categoria financeira PROPRIA.            |
| Metodo de pagamento      | `--payment-method`     | PROMPT (rotulo "A Vista" da UI: parcela unica JA PAGA - **nao** e sinonimo de "a vista" dito pelo usuario, ver regra 11), INSTALLMENT (parcelado), NO_PAYMENT (sem pagamento), UNKNOWN. |
| Produtor                 | `producerKey`          | Empresa "produtor" que organiza lancamentos no produto. Aceito no create e no patch; pelo CLI, so via `update-bill --body`. **NAO atribui nada ao Livro Caixa** — ver a linha abaixo.                                   |
| Livro Caixa (LCDPR)      | `--rural-property`     | Imovel rural a que a conta pertence para o Livro Caixa Digital do Produtor Rural. Campo DIFERENTE do Produtor. So na API interna (OAuth).                                            |
| Imovel rural             | `ruralProperty::`      | Destino da atribuicao no Livro Caixa, identificado pela **inscricao estadual**. `aegro rural-properties list --all-farms`.        |

---

## 2. Modelo de Dados

```
FARM
 +-- FINANCIAL_CATEGORY (hierarquia: SYNTHETIC pai -> ANALYTIC filhas)
 |     parentCode vincula filha a mae
 +-- BILL (lancamento financeiro)
 |     +-- INSTALLMENT (0:N parcelas; PROMPT gera 1 ja paga, NO_PAYMENT gera 0)
 |     |     bankAccountKey -> BANK_ACCOUNT
 |     +-- INPUT (0:N itens/insumos da nota)
 |           elementKey -> ELEMENT
 |           financialCategory -> FINANCIAL_CATEGORY (categoria POR ITEM)
 +-- BANK_ACCOUNT (conta bancaria)
 +-- COMPANY (fornecedor/cliente/transportadora)
 +-- PURCHASE_ORDER
 |     companyKey -> COMPANY
 |     items[] -> lista de produtos com quantidade e valor
 +-- ELEMENT
       set-categories vincula ELEMENT a FINANCIAL_CATEGORY (ponte entre dominios estoque e financeiro)
```

Relacionamentos-chave:
- Uma BILL pode ter N INSTALLMENTs (parcelas).
- Cada INSTALLMENT aponta para exatamente uma BANK_ACCOUNT.
- FINANCIAL_CATEGORY forma arvore: SYNTHETIC agrupa, ANALYTIC recebe lancamentos.
- `elements set-categories` conecta insumos (dominio estoque) a categorias financeiras.

---

## 3. Regras de Negocio

1. **SYNTHETIC vs ANALYTIC**: Categorias SYNTHETIC servem apenas para agrupar. Somente categorias ANALYTIC podem receber lancamentos financeiros. Nao tente associar lancamentos a categorias SYNTHETIC.

2. **NAO existe CRUD avulso de parcela na API publica**: os unicos endpoints
   de installments sao `filter`, `realizeList`
   e GET individual. Parcelas **nascem no create-bill** (campo `installments`) e
   sao pagas via `realize`. **Nunca pelo `update-bill`**: `installments` so
   existe no schema de CRIACAO (`BillSaveRequestPublicResource`), nunca no de
   patch. A API **ignora campo que nao declara, e isso e por desenho** — quem
   chama e que precisa ler o contrato antes. A partir da v0.22.0 o CLI recusa o
   campo antes de enviar (exit 4); ate a v0.21.0 ele aceita e o 200 mudo passa.
   **O VENCIMENTO de parcela ja lancada tem caminho proprio**:
   `financial update-installments`, um lote por fazenda pela API interna (secao
   5, "Parcelas: sem CRUD avulso, mas o VENCIMENTO muda em lote"). O **VALOR** e
   que segue so pela tela do Aegro — o endpoint de lote nao tem esse campo.

3. **Formato de valor monetario**: a spec atual unificou em
   `MoneyPublicResource = {"currencyCode": "BRL", "amount": X}` para bills,
   parcelas e contas bancarias. Historicamente parcela aceitava
   `{"amount": X, "currency": "BRL"}` (legado) — em caso de erro 400, use o
   formato com `currencyCode`.

4. **update-bill e PATCH (JSON Merge Patch)**: envie apenas os campos a alterar.
   O patch aceita `apportionMode`, `bankAccountKey`, `companyKey`,
   `description`, `discountAmount`, `entryDate`, `financialApportion`,
   `financialApportionGroups`, `financialCategoryKey`, `inputs`,
   `paymentMethod`, `producerKey`, `receipt`, `tags` e `totalAmount` — **e nada
   mais**. Chave de topo fora dessa lista e RECUSADA pelo CLI antes de sair
   (exit 4), porque a API a aceitaria, descartaria em silencio e responderia
   200. `financialApportion` e `financialApportionGroups` na MESMA requisicao
   tambem sao recusados localmente (os dois descrevem a apropriacao; `null` em
   qualquer um deles, sozinho, apaga). Parcela nao se altera por aqui (ver
   regra 2).

5. **realize e operacao em lote**: O comando `realize` recebe multiplas chaves
   de parcela e marca todas como PAID de uma vez. Body:
   `{"list": ["key1", "key2"]}`. Nao ha "unrealize" na API **publica** — mas a
   baixa feita por engano TEM volta pelo CLI: `financial reopen-installments`,
   pela API interna (secao 5, "Baixa feita por engano"). Nao e um desfazer de
   graca: reabrir **apaga desconto e juros** junto com o pagamento, e desconto
   digitado a mao nao se recupera. Continue confirmando ANTES do realize.
   O `realize` baixa pelo valor e data AGENDADOS e na conta que a parcela ja
   tem. Pagamento em outra data, com desconto ou juros, ou saindo de outra
   conta e `settle-installments` (secao 5). Se o `realize` sair com
   `NOT_APPLIED`, o servidor deixou parcela de fora (de outra fazenda,
   inexistente, excluida, ou com conciliacao confirmada). So diga que as
   demais foram pagas se a mensagem disser "As outras N parcela(s) FORAM
   pagas"; se ela mandar conferir, ou disser que nenhuma ficou paga, confira em
   `financial installments` antes de qualquer coisa. Corrija so as nomeadas,
   nunca repita o lote inteiro. Parcela que segue em aberto "sem motivo
   aparente" tambem e nomeada: confira o status dela antes de repetir.

6. **Apropriacao de custo**: ha DOIS eixos no produto, e os dois sao
   **GRAVAVEIS** pela API publica (CLI 0.23.0).

   **Forma** (`apportionMode`): `WHOLE_BILL` (lancamento inteiro num destino,
   descrito por `financialApportion` OU por `financialApportionGroups` com 1
   grupo) ou `PER_ITEM` (item a item: `financialApportionGroups` com um grupo
   por destino; cada grupo declara em `inputs[]` quais itens cobre —
   `{order, quantity}` — e TODA a quantidade de cada item precisa estar em
   algum grupo, uma vez so; divisao incompleta = 422; o mesmo item pode se
   dividir entre grupos; `share` e read-only, calculado pelo servidor). No CLI:
   `create-bill --apportion-mode PER_ITEM --apportion-groups '<JSON>'`. No
   PATCH, lancamento apropriado a mais de um destino recusa `inputs` SOZINHO
   (422): reenvie `financialApportionGroups` na mesma requisicao — os vinculos
   sao conferidos contra os itens novos.

   **Origem das safras** (dentro de `financialApportion` ou de cada grupo):
   direta (`cropKeys`, divisao automatica proporcional a area — sem percentuais
   manuais) ou **salva** (`cropProrateGroupKey`, rateio pre-definido com
   percentuais, ex.: "Administrativo" 50% milho / 50% soja). Os dois campos sao
   **mutuamente exclusivos**. Vincular ao rateio salvo faz editar o rateio
   atualizar a conta. No CLI: `create-bill --crop-prorate-group
   cropProrateGroup::<id>` (chaves em `aegro crops prorates`). ARMADILHA de
   leitura: lancamento vinculado a rateio salvo vem com `cropKeys: []` e o
   vinculo em `cropProrateGroupKey` — quem le so `cropKeys` ve vazio; o
   agregado com percentuais esta em `costApportionSummary.cropEntries`.
   (Criar/editar o GRUPO salvo segue sendo pela tela; o que a API ganhou foi
   gravar o VINCULO. Ate a 0.22.0, `cropProrateGroupKey` era ignorado em
   silencio na escrita.)

7. **Tipos de empresa sao repetiveis**: Uma empresa pode ser simultaneamente PROVIDER, CLIENT e TRANSPORTER. Use `--type PROVIDER --type CLIENT`.

8. **fiscalNumber e objeto aninhado**: No body da API, o documento fiscal e estruturado como:
   ```json
   {"fiscalNumber": {"code": "12345678000199", "fiscalNumberType": "CNPJ", "countryCode": "BR"}}
   ```

9. **fin-categories create exige 6 campos obrigatorios**: `--description`, `--type`, `--operation-type`, `--status`, `--bill-type`, `--code`. Todos sao required. Omitir qualquer um gera erro.

10. **Paginacao padrao**: Todos os endpoints de listagem usam `requiredPageNumber` e `maximumItemsPerPageCount: 50`. Use `--page` para navegar.

11. **Semantica do paymentMethod**:
    - `PROMPT` ("A Vista" da UI; baixa confirmada): se `installments` nao for enviado, a API **gera
      automaticamente 1 parcela JA REALIZADA (paga)**; se enviar 1 parcela, ela
      e marcada como paga na criacao. A baixa tem volta
      (`reopen-installments`), mas a volta **apaga desconto e juros**: **so use
      PROMPT quando o pagamento de fato ja ocorreu e a baixa imediata e
      desejada**.
    - `INSTALLMENT` (parcelado): **exige `installments` nao-vazio** — sem elas a
      API retorna erro de validacao. Parcelas nascem NOT_PAID. Para conta a
      vencer com parcela unica ("a vista a vencer"), use INSTALLMENT com 1
      parcela, NAO use PROMPT.
    - **Traducao de "a vista"** (ENTRADA-135): na fala do usuario, "a vista" e
      a **condicao de pagamento** (vencimento imediato/na data da nota), nao
      uma ordem de baixa. Pergunte se o pagamento ja aconteceu quando
      possivel; sem confirmacao explicita, traduza para INSTALLMENT com 1
      parcela vencendo na data da nota (ou do lancamento, quando nao ha nota)
      - padrao do time de Servicos, que lanca nota com data a vista como
      "A Prazo" de 1 parcela na mesma data para o sistema nao marcar "pago"
      sozinho.
    - `NO_PAYMENT`/`UNKNOWN` (sem pagamento): nenhuma parcela e criada e a
      conta bancaria do lancamento e **descartada** — o lancamento existe para
      custo/relatorios, sem efeito no fluxo de caixa.

12. **Itens do lancamento (inputs) com categoria POR ITEM**: a bill aceita
    `inputs` (lista de insumos/produtos da nota). Cada item tem `elementKey`,
    `quantity`, `unitAmount`, `amount` e `financialCategory` **propria** (na
    escrita, so a `key` da categoria e considerada:
    `{"financialCategory": {"key": "financialCategory::..."}}`). Quando a conta
    tem itens, **categorize por item** — puxe a categoria ja cadastrada de cada
    elemento quando existir (ver 4.1.1). CRITICO: com `inputs`, o `totalAmount`
    enviado e **IGNORADO** e recalculado como a SOMA dos `amount` dos itens.

13. **Campo "Produtor" existe na API publica**: no produto, bill e parcelas tem
    um produtor (empresa) que organiza os dados — as parcelas herdam o produtor
    da bill. `producerKey` e aceito na criacao e no PATCH, e a leitura devolve
    `producer` inteiro. **Pelo CLI so da para definir depois**: `create-bill` nao
    tem `--producer` nem `--body`, entao o caminho e criar e em seguida
    `update-bill --body '{"producerKey": "company::<id>"}'` — duas chamadas por
    lancamento; avise antes de lancar em massa.

14. **"Produtor" NAO e o Livro Caixa, e a diferenca ja custou caro**: quem
    entrega o LCDPR precisa dizer a qual **imovel rural** cada conta pertence, e
    isso e outro campo, em outro bloco da tela. O Produtor apenas FILTRA a lista
    de imoveis oferecida ali. Preencher o Produtor e deixar o lancamento
    "organizado por produtor rural" NAO atribui coisa alguma: a parcela paga cai
    no LCDPR como **nao-atribuida**, e alguem atribui a mao depois. Se o cliente
    tem Livro Caixa, use `--rural-property` (ver 4.1.2) — nunca ofereca o
    Produtor como se resolvesse.

---

## 4. Referencia de Comandos

### 4.1 financial (lancamentos e parcelas)

> **`--farm "<Fazenda|farm::key>"` e obrigatorio em todo comando de escrita das
> tabelas da secao 4**, e nao esta repetido linha a linha. Ver "Fazenda explicita
> em toda escrita" no topo.

| Comando               | Tipo     | Parametros obrigatorios                                    | Parametros opcionais                                                                 |
|------------------------|----------|------------------------------------------------------------|--------------------------------------------------------------------------------------|
| `bill <key>`           | GET      | `bill_key` (argumento)                                     | `--output`                                                                           |
| `bills`                | POST     | (nenhum)                                                   | `--operation-type`, `--start-date`, `--end-date`, `--company-key` (repetivel), `--crop-key` (repetivel), `--financial-category-key` (repetivel), `--bank-account-key` (repetivel), `--payment-method` (repetivel), `--receipt`, `--page` |
| `installment <key>`    | GET      | `installment_key` (argumento)                              | `--output`                                                                           |
| `installments`         | POST     | (nenhum)                                                   | `--operation-type`, `--status` (repetivel), `--due-date-start`, `--due-date-end`, `--bill-key` (repetivel), `--page` |
| `realize`              | POST     | `--key` (repetivel, obrigatorio)                           | `--skip-verify`, `--dry-run`, `--execute`                                            |
| `settle-installments` (exige OAuth, inclusive no `--dry-run`; com API key sai com exit 2) | POST     | `--key` (repetivel) e/ou `--map <csv\|json>`; data por `--date` ou coluna `realizedDate` | `--bank-account` (nome ou key), `--discount`/`--interest` (so 1 parcela), `--skip-verify`, `--dry-run`, `--execute` |
| `update-bill`          | PATCH    | `<key>` (arg), `--body` (JSON Merge Patch)                 | `--attach` (anexo, repetivel; exige OAuth), `--dry-run`, `--execute`                 |
| `create-bill`          | POST     | inteligente (ver 4.1.1)                                    | `--description`, `--total-amount`, `--cash-flow`, `--payment-method`, `--category`/`--financial-category-key`, `--company`/`--company-key`, `--bank-account`/`--bank-account-key` (**obrigatoria** quando ha `--installments`), `--installments` (JSON), `--inputs` (JSON), `--apportion-crop` (repetivel), `--apportion-asset` (patrimonio; 1 por lancamento), `--crop-prorate-group` (rateio salvo; exclusivo com `--apportion-crop`), `--apportion-groups` (JSON; rateio por item, exclusivo com as 3 flags anteriores), `--apportion-mode` (WHOLE_BILL/PER_ITEM), `--farm-key`, `--entry-date`, `--currency`, `--attach` (anexo, repetivel; exige OAuth), `--env`, `--complete`, `--dry-run` |
| `create-bills`         | POST     | `--batch <arquivo.json>`                                   | `--env`, `--complete`, `--dry-run`, `--execute`                                     |
| `delete-bill <key>`    | DELETE   | `<key>` (arg), `--confirm-delete` para escrever            | `--include-paid`, `--recurrence one\|one-and-future\|all`, `--dry-run`, `--execute`, `--skip-verify` — ver 4.1.3 (CLI >= 0.28.0; `--recurrence` requer CLI >= 0.29.0) |

> NAO existem `create-installment`/`update-installment`/`delete-installment` —
> nem no CLI nem na API publica. Parcelas nascem no `create-bill` (campo
> `installments`) e sao pagas via `realize`.

**Apropriacao direta por patrimonio:** `--apportion-asset "<nome|asset::key>"`
joga o custo do lancamento para uma maquina ou benfeitoria, em vez de (ou junto
com) a safra. Combine com `--apportion-crop` quando o custo for de uma maquina
dentro de uma safra: a safra vira o reflexo do custo do patrimonio, rateado por
area.

Dois limites da API publica que mudam o resultado:

- **1 patrimonio por lancamento**, e **somente despesa** (`EXPENSE`). Em receita
  o write e recusado.
- Com `--inputs`, os insumos entram como **custo da maquina e NAO dao entrada no
  estoque** — o grupo de apropriacao e unico: ou patrimonio, ou estoque. Se o que
  voce quer e estoque, nao passe `--apportion-asset`.

```bash
aegro financial create-bill --farm "<fazenda>" \
  --description "Pneu do trator CT07" --total-amount 4800 \
  --cash-flow EXPENSE --payment-method INSTALLMENT \
  --category "Manutencao" --bank-account "<conta>" \
  --apportion-asset "CT07" --apportion-crop "Soja 26/27" --dry-run
```

**Anexos (nota fiscal, comprovante, boleto):**
- `create-bill --attach ./nota.pdf` (repetivel) cria a conta e anexa o arquivo
  na mesma invocacao. `--attach` **exige login OAuth** (o upload usa a API
  interna); com API key o comando falha ANTES de criar qualquer coisa.
- Em conta existente, prefira `aegro files attach --entity bill --key bill::<id>
  --file ./nota.pdf --execute` (append com releitura de conferencia) a um
  `update-bill --attach` (que tambem funciona, mas mistura duas mutacoes).
- Consultar: `aegro files list-attachments --entity bill --key bill::<id>`.
- Salvar o arquivo no disco: `aegro files download --farm "<fazenda>" --entity bill --key bill::<id> --output-dir <pasta>`
  (CLI v0.37.0+; a pasta precisa existir). Anexo da parcela e outra lista:
  `--entity installment`. Regras de lote, pasta e versao do CLI em
  /aegro-operacional (secao `files`).
- **"Baixar" tem dois sentidos.** Boleto, PDF ou anexo: salve o arquivo
  (`files download`, so leitura) e diga que o pagamento nao foi baixado. Parcela
  ou conta ("baixa as parcelas de ontem"): e baixa de pagamento, uma escrita;
  confirme com o usuario antes. Nunca de baixa por suposicao.
- **Conta vinda de NF-e ja chega com a DANFE.** A partir da **v0.24.0** o
  `received-fiscal-documents launch-bill` anexa no proprio create; anexar de
  novo deixa a mesma DANFE duas vezes. Ate a **v0.23.0** ela nasce sem anexo —
  e ai sim o anexo e um passo a parte. Confira com `files list-attachments`
  antes de anexar em conta que voce nao criou nesta sessao.
- **Falha parcial** (conta criada, anexo nao): o stderr traz `attachRetry`
  com `--url` — rode ELE; repetir o create duplicaria a conta.
- **5xx ou timeout no `create-bill`/`create-bills`**: nao repita. Leia o
  `error.conferencia` e siga a "Logica de Retry" de /aegro-operacional — o erro
  pode ter vindo depois de a conta ser gravada.
- Transferencia bancaria tambem aceita anexo:
  `aegro files attach --farm "<fazenda>" --entity bank-transfer --key bankTransfer::<id> ...`
  (re-save dentro de periodo financeiro FECHADO falha com erro de validacao,
  por design).

**Exemplos reais:**

```bash
# Listar despesas pendentes no mes de marco/2026
aegro financial installments --farm "<fazenda>" --operation-type EXPENSE --status NOT_PAID \
  --due-date-start 2026-03-01 --due-date-end 2026-04-01

# Criar lancamento JA parcelado (parcelas nascem no create-bill).
# Preview com --dry-run, apresente o plano e so grave apos confirmacao do usuario.
aegro financial create-bill --farm "<fazenda>" --description "Adubo" --total-amount 3000 \
  --cash-flow EXPENSE --payment-method INSTALLMENT --category "Insumos" \
  --installments '[{"number":1,"dueDate":"2026-04-15","amount":{"currencyCode":"BRL","amount":1500}},{"number":2,"dueDate":"2026-05-15","amount":{"currencyCode":"BRL","amount":1500}}]' \
  --dry-run
# aprovado? repita o MESMO comando sem --dry-run para gravar

# Corrigir um lancamento existente (PATCH: so os campos a alterar).
# --dry-run mostra o resultado; --execute so apos o usuario conferir.
aegro financial update-bill --farm "<fazenda>" bill::abc123 --body '{"description":"Texto novo"}' --dry-run
aegro financial update-bill --farm "<fazenda>" bill::abc123 --body '{"description":"Texto novo"}' --execute

# Realizar (pagar) multiplas parcelas em lote, na data e na conta AGENDADAS.
# O --dry-run daqui so mostra o corpo que sairia (nao consulta o servidor): liste
# as parcelas antes (installments), apresente ao usuario e rode o --execute so
# apos confirmacao explicita. Baixa errada se desfaz com `reopen-installments`,
# mas reabrir apaga desconto e juros junto.
# Pago em outra data, com desconto/juros ou de outra conta: settle-installments.
aegro financial realize --farm "<fazenda>" --key installment::aaa --key installment::bbb --dry-run
aegro financial realize --farm "<fazenda>" --key installment::aaa --key installment::bbb --execute
```

### 4.1.1 Insercao inteligente de contas (create-bill / create-bills)

`create-bill` resolve **nomes em chaves**, infere contexto e diz o que falta de
forma estruturada -- em vez de exigir que voce conheca `company::`,
`financialCategory::` e `farmKey`. Use nomes; deixe o CLI resolver.

O que o comando faz por voce:
- **Resolve por nome**: `--company "Fornecedor X"`, `--category "Insumos"`,
  `--bank-account "Conta BB"` viram chaves. As variantes exatas
  (`--company-key`, `--financial-category-key`, `--bank-account-key`) seguem
  validas para scripts.
- **Infere contexto**: `--entry-date` vira hoje em America/Sao_Paulo se omitida.
  **A fazenda NAO entra nessa lista** — diga `--farm` em todo comando de escrita.
  `--farm-key` nao substitui: ele alimenta o corpo da requisicao de endpoints
  internos, enquanto `--farm` escolhe a credencial. Deixar a fazenda ser inferida
  da sessao e o que ja gravou lancamento na fazenda errada.
- **Pergunta so o que falta**: sem TTY, campos faltantes/ambiguos saem como um
  envelope `needs_input` (status, resolved, inferred, missing, ambiguous, preview)
  e **nada e executado**. Resolva os pontos e reinvoque. Use `--complete` para
  forcar esse modo (resolve+infere+reporta, sem executar).
- **Preview com nomes**: `--dry-run` mostra o payload resolvido com nomes (nao
  chaves) para conferencia antes de executar.

Campos do lancamento: `--cash-flow` e `REVENUE|EXPENSE`; `--category` deve ser
uma categoria ANALYTIC (ver regra 1).

**Escolha do `--payment-method`** (semantica completa na regra 11):

| Situacao                             | payment-method | installments               |
|--------------------------------------|----------------|------------------------------|
| Ja foi pago a vista (baixa desejada) | `PROMPT`       | omitir (gera 1 parcela PAGA) |
| Diz "a vista", baixa NAO confirmada  | `INSTALLMENT`  | 1 parcela vencendo na data (regra 11) |
| A vencer (1 ou N parcelas)           | `INSTALLMENT`  | obrigatorio (JSON, NOT_PAID) |
| Sem movimentacao (so custo/DRE)      | `NO_PAYMENT`   | nao gera parcela             |

**Itens com categoria propria (`--inputs`)**: quando a conta tem itens
(produtos da nota), categorize **por item** em vez de usar so a categoria da
bill. Cada item leva `elementKey` (exato — o CLI nao resolve nome de item aqui),
quantidade, valores e `financialCategory` propria:

```bash
aegro financial create-bill --farm "<fazenda>" --description "NF 1234 - insumos" \
  --cash-flow EXPENSE --payment-method INSTALLMENT --company "AgroSul" \
  --total-amount 8000 \
  --inputs '[{"elementKey":"element::aaa","quantity":{"magnitude":100,"unit":"L"},"unitAmount":{"currencyCode":"BRL","amount":50},"amount":{"currencyCode":"BRL","amount":5000},"financialCategory":{"key":"financialCategory::defensivos"}},{"elementKey":"element::bbb","quantity":{"magnitude":10,"unit":"t"},"unitAmount":{"currencyCode":"BRL","amount":300},"amount":{"currencyCode":"BRL","amount":3000},"financialCategory":{"key":"financialCategory::fertilizantes"}}]' \
  --installments '[{"number":1,"dueDate":"2026-08-15","amount":{"currencyCode":"BRL","amount":8000}}]'
```

CRITICO: com `--inputs`, o total da bill e a **soma dos `amount` dos itens** —
o `--total-amount` enviado e ignorado. Confira que a soma bate com a nota.

**Puxe a categoria ja cadastrada do item quando existir.** A API publica le a
categoria **direto pelo elemento** (CLI >= 0.11.0) — nao precisa varrer
categorias nem inferir de lancamentos antigos:
- **Varios itens de uma vez (preferido numa nota com N itens):**
  `aegro elements financial-categories expense --element-key <K1> --element-key <K2> ...`
  (ou `revenue`) retorna, por elemento, a categoria daquele tipo numa **unica
  consulta**. Sem `--element-key`, lista todos os elementos da fazenda.
- **Um item so:** `aegro elements get-categories <elementKey>` (GET read-only)
  traz as categorias de receita e de despesa daquele elemento.
- A categoria vem **nula** quando o item nao tem categoria definida para o tipo
  (ou a definida esta arquivada): so entao caia na categoria unica da bill — e
  confirme a escolha com o usuario.

> A busca reversa `aegro fin-categories subcategories <categoryKey>` (4.2)
> responde a pergunta oposta — quais elementos estao numa categoria — e nao e
> mais necessaria so para descobrir a categoria de um item.

```bash
# Modo headless: so resolve/infere e diz o que falta (nao executa)
aegro financial create-bill --farm "<fazenda>" --description "Adubo" --total-amount 1500 \
  --cash-flow EXPENSE --payment-method PROMPT --complete

# Compra JA PAGA a vista (PROMPT gera parcela unica JA PAGA; desfazer a baixa
# depois apaga desconto e juros);
# nomes resolvidos, fazenda e data inferidas. Preview primeiro, apresente o plano
# e so grave (sem --dry-run) apos confirmacao explicita do usuario.
aegro financial create-bill --farm "<fazenda>" --description "Adubo NPK" --total-amount 1500 \
  --cash-flow EXPENSE --payment-method PROMPT \
  --category "Insumos" --company "Fornecedor X" --dry-run
```

**Lancamento em massa (`create-bills`)** -- a tabela de conferencia. Recebe um
arquivo JSON com uma lista de lancamentos *name-based* (mesmos campos) e devolve
uma tabela por linha com `status` (ok/needs_input) e nomes resolvidos:

```bash
# 1o passo - PREVIA: `--complete` monta a tabela de conferencia e NAO grava
# nada. Apresente-a ao usuario e espere a aprovacao linha a linha.
aegro financial create-bills --farm "<fazenda>" --batch contas.json --env prod --complete

# 2o passo - ESCRITA (so o --execute grava), no ambiente do trabalho.
# A rede de seguranca e o lote pequeno primeiro + releitura do que gravou; um
# ensaio em staging nao prova nada (ver secao 5, multi-env).
aegro financial create-bills --farm "<fazenda>" --batch contas.json --env prod --dry-run
aegro financial create-bills --farm "<fazenda>" --batch contas.json --env prod --execute
```

Exemplo de `contas.json`:

```json
[
  {"description": "Adubo NPK (pago a vista)", "totalAmount": 1500, "cashFlow": "EXPENSE",
   "paymentMethod": "PROMPT", "category": "Insumos", "company": "Fornecedor X"},
  {"description": "Venda soja", "totalAmount": 90000, "cashFlow": "REVENUE",
   "paymentMethod": "INSTALLMENT", "category": "Venda de Graos", "company": "Cerealista Y",
   "installments": [{"number": 1, "dueDate": "2026-08-15",
                     "amount": {"currencyCode": "BRL", "amount": 90000}}]}
]
```

### 4.2 fin-categories (categorias financeiras)

| Comando                  | Tipo     | Parametros obrigatorios                                                              | Parametros opcionais                                      |
|---------------------------|----------|--------------------------------------------------------------------------------------|-----------------------------------------------------------|
| `get <key>`               | GET      | `key` (argumento)                                                                    | `--output`                                                |
| `list`                    | POST     | (nenhum)                                                                             | `--type` (repetivel), `--operation-type` (repetivel), `--status` (repetivel), `--search-text`, `--page` |
| `create`                  | POST     | `--description`, `--type`, `--operation-type`, `--status`, `--bill-type`, `--code`   | `--observations`, `--parent-code`                         |
| `subcategories <key>`     | POST     | `key` (argumento)                                                                    | `--element-category` (repetivel), `--page`                |

> ATENCAO: apesar do nome, `subcategories` chama
> `/financial-categories/{key}/filter`, que lista os **ELEMENTOS (itens)
> vinculados** a categoria — nao subcategorias (direcao categoria->elementos).
> Para a direcao oposta (a categoria de um elemento), use
> `aegro elements financial-categories <expense|revenue>` ou
> `aegro elements get-categories <elementKey>` (ver a subsecao "Categoria
> financeira dos elementos" abaixo). Para navegar a hierarquia de categorias,
> use `list` e o `parentKey`/`code` de cada uma.

**Exemplos reais:**

```bash
# Listar categorias analiticas de despesa ativas
aegro fin-categories list --farm "<fazenda>" --type ANALYTIC --operation-type DEBTOR --status ACTIVE

# Criar categoria pai (sintetica)
aegro fin-categories create --farm "<fazenda>" --description "Custos Operacionais" --type SYNTHETIC \
  --operation-type DEBTOR --status ACTIVE --bill-type PAYABLE --code "2"

# Criar subcategoria (analitica, vinculada ao pai pelo parent-code)
aegro fin-categories create --farm "<fazenda>" --description "Defensivos Agricolas" --type ANALYTIC \
  --operation-type DEBTOR --status ACTIVE --bill-type PAYABLE --code "2.1" --parent-code "2"

# Listar os ELEMENTOS (itens) vinculados a uma categoria (nome do comando engana)
aegro fin-categories subcategories --farm "<fazenda>" financialCategory::xyz
```

**Categoria financeira dos elementos (define a classificacao de custo nos lancamentos):**

A categoria financeira associada a cada elemento e o que determina a **classificacao de custo**
dos produtos/insumos nos lancamentos financeiros (bills) — ou seja, em qual categoria o custo
daquele insumo cai. (Nao confundir com rateio/apropriacao, que e a distribuicao do custo entre
safras/talhoes — CROP_PRORATE.) Para consultar essa associacao por elemento, use
`elements financial-categories <type>` (dominio estoque, mas essencial no financeiro para
conferir/auditar como cada insumo sera classificado no lancamento):

| Comando                       | Tipo | Parametros obrigatorios                    | Parametros opcionais                          |
|-------------------------------|------|--------------------------------------------|-----------------------------------------------|
| `elements financial-categories <type>` | POST | `type` (argumento: `expense`\|`revenue`) | `--element-key` (repetivel), `--page`, `--output` — lista em massa |
| `elements get-categories <key>` | GET | `element_key` (argumento) | `--output` — leitura segura de UM elemento |
| `elements set-categories <key>` | PATCH | `element_key` (argumento) | `--revenue-category-key`, `--expense-category-key`, `--clear-revenue`, `--clear-expense` — merge parcial |

```bash
# Lista em massa: categoria de despesa de cada elemento (classificacao nos lancamentos de despesa)
aegro elements financial-categories --farm "<fazenda>" expense

# Conferir a categoria de despesa de insumos especificos antes de lancar
aegro elements financial-categories --farm "<fazenda>" expense --element-key element::abc123 --element-key element::def456

# Ler (read-only) a associacao de UM elemento
aegro elements get-categories --farm "<fazenda>" element::abc123

# Definir a categoria de despesa de um elemento (merge: nao mexe na receita)
aegro elements set-categories --farm "<fazenda>" element::abc123 --expense-category-key financialCategory::exp1
```

**Regras/armadilhas ao definir a classificacao:**
- Receita exige categoria **ANALYTIC/CREDITOR**; despesa exige **ANALYTIC/DEBTOR** (violar = `422`). Confira com `aegro fin-categories get <key>` antes.
- `set-categories` faz **merge parcial** (PATCH): tocar so um lado nao apaga o outro; para limpar use `--clear-revenue`/`--clear-expense`. **Nunca** use `set-categories` para "ler" — para inspecionar use `get-categories`.
- Confira o estado gravado pelos **valores retornados**, nao so pelo status HTTP.

### 4.3 bank-accounts (contas bancarias)

| Comando           | Tipo     | Parametros obrigatorios | Parametros opcionais                                                                                                   |
|--------------------|----------|--------------------------|------------------------------------------------------------------------------------------------------------------------|
| `get <key>`        | GET      | `key` (argumento)        | `--output`                                                                                                             |
| `list`             | POST     | (nenhum)                 | `--search-text`, `--bank-name`, `--page`                                                                               |
| `create`           | POST     | `--name`                 | `--balance`, `--balance-currency`, `--initial-balance`, `--initial-balance-currency`, `--initial-balance-date`, `--is-default`, `--code`, `--bank`, `--bank-code`, `--bank-name`, `--branch-code` |

**Exemplos reais:**

```bash
# Listar contas bancarias
aegro bank-accounts list --farm "<fazenda>"
aegro bank-accounts list --farm "<fazenda>" --search-text "Itau" --bank-name "Itau"

# Criar conta bancaria com saldo inicial
aegro bank-accounts create --farm "<fazenda>" --name "Conta Itau" \
  --balance 10000 --balance-currency BRL \
  --initial-balance 10000 --initial-balance-currency BRL \
  --initial-balance-date 2025-01-01

# Criar conta padrao
aegro bank-accounts create --farm "<fazenda>" --name "Conta Principal BB" --is-default \
  --bank-name "Banco do Brasil" --bank-code "001" --branch-code "1234"
```

### 4.4 companies (empresas)

| Comando           | Tipo     | Parametros obrigatorios | Parametros opcionais                                                                              |
|--------------------|----------|--------------------------|---------------------------------------------------------------------------------------------------|
| `get <key>`        | GET      | `key` (argumento)        | `--output`                                                                                        |
| `list`             | POST     | (nenhum)                 | `--search-text`, `--fiscal-number-type`, `--page`                                                 |
| `create`           | POST     | `--name`                 | `--type` (repetivel), `--fiscal-code`, `--fiscal-type`, `--fiscal-country`, `--trade-name`, `--legal-name`, `--observations` |

**Exemplos reais:**

```bash
# Listar fornecedores com CNPJ
aegro companies list --farm "<fazenda>" --fiscal-number-type CNPJ

# Criar fornecedor com CNPJ
aegro companies create --farm "<fazenda>" --name "AgroSul Ltda" --type PROVIDER \
  --fiscal-code 12345678000199 --fiscal-type CNPJ

# Criar empresa que e fornecedor E cliente
aegro companies create --farm "<fazenda>" --name "CoopAgri" --type PROVIDER --type CLIENT \
  --trade-name "Cooperativa Agricola" --legal-name "CoopAgri Ltda"
```

### 4.5 purchase-orders (ordens de compra)

| Comando           | Tipo     | Parametros obrigatorios                                    | Parametros opcionais                                                              |
|--------------------|----------|------------------------------------------------------------|-----------------------------------------------------------------------------------|
| `get <key>`        | GET      | `key` (argumento)                                          | `--output`                                                                        |
| `list`             | POST     | (nenhum)                                                   | `--company-key`, `--search-text`, `--start-date`, `--end-date`, `--delivery-status`, `--page` |
| `create`           | POST     | `--company` (nome) ou `--company-key`, `--order-date`, `--gross-amount`, `--items` | `--currency` (default BRL), `--currency-exchange-rate`, `--tag` (repetivel), `--category`, `--expected-delivery-date`, `--description`, `--discount-amount`, `--company-order-code`, `--requisition-key` (repetivel), `--cost-destination STOCK\|CROP`, `--apportion-crop` (repetivel), `--crop-prorate-group`, `--apportion-asset`, `--stock-location-key`, `--skip-verify`, `--env`, `--complete` |
| `create-batch`     | POST     | `--from-file <arquivo.json>`                               | `--throttle`, `--skip-verify`, `--env`, `--complete`                              |
| `create-bill`      | POST (interna) | `--purchase-order-key`, `--financial-category-key` e/ou `--item-category "<produto>=<categoria>"` | `--payment-method NO_PAYMENT\|PROMPT\|INSTALLMENT`, `--due-date` (repetivel, uma por parcela), `--bank-account` (obrig. em PROMPT/INSTALLMENT), `--forecast`, `--entry-date`, `--description`, `--skip-verify` |

O item de `--items` usa **`elementKey`** (exato) ou **`product`** (nome, o CLI
resolve) — `productKey` NAO existe e e rejeitado. Campos obrigatorios do item:
`quantity`, `quantityDelivered`, `measuringUnit`, `unitAmount`, `totalAmount`.

**Pagamento do pedido.** O pedido criado pela CLI nasce **"Sem pagamento"**: a
API publica do pedido nao tem forma de pagamento, conta nem parcelas. O
pagamento vai no **lancamento vinculado** (`purchase-orders create-bill`), que
fica ligado ao pedido — `financial create-bill` criaria uma conta solta. No
`create-bill`, `NO_PAYMENT` (padrao) e so custo/DRE, sem vencimento e fora do
fluxo de caixa; `INSTALLMENT` gera uma parcela por `--due-date` (valores iguais,
centavos na ultima) e exige `--bank-account`; `PROMPT` gera a parcela **ja paga**
na data do lancamento. A conta nasce **oficial** (`--forecast` cria previsao; nao
vale com `PROMPT`), e em pedido `CROP` leva o rateio do pedido. Pedido fora de BRL
e recusado. A categoria pode ser por produto
(`--item-category "Fox Xpro=Fungicida"`), que vence a `--financial-category-key`:
pedido com subtipos de defensivo diferentes precisa de uma por produto. A conta
e relida (vinculo, pagamento, parcelas e vencimentos, categoria por item) e
divergencia e `NOT_PERSISTED`. Disponivel a partir da CLI **0.36.0**; ate a
0.35.0 o `create-bill` so faz `NO_PAYMENT` com uma categoria.

**Rateio por safra no pedido.** `--cost-destination CROP` com `--apportion-crop`
ou `--crop-prorate-group` (mais `--apportion-asset` opcional) rateia o custo do
pedido entre safras, e as contas vinculadas herdam esse rateio; `STOCK` (padrao)
entra no estoque por remessas, com `--stock-location-key`. `--requisition-key`
liga o pedido a solicitacao de origem. Combinacao que a API recusa sai com exit
4 antes do POST (CLI 0.36.0 em diante).

**CRITICO — moeda estrangeira (USD):** a API armazena os valores como recebidos
e o app **divide pela cotacao** na exibicao. Envie
`grossAmount`/`unitAmount`/`totalAmount` **JA CONVERTIDOS para BRL**
(`valor USD x cotacao`), com `--currency USD` + `--currency-exchange-rate
<cotacao>`. Enviar USD bruto corrompe a exibicao (US$ 4,85 vira US$ 0,94).

**Exemplos reais:**

```bash
# Listar ordens de compra de um fornecedor
aegro purchase-orders list --farm "<fazenda>" --company-key company::abc123

# Criar ordem em BRL, resolvendo empresa e produto por nome
aegro purchase-orders create --farm "<fazenda>" --company "AgroSul" \
  --order-date 2026-03-15 --gross-amount 15000 \
  --items '[{"product":"Glifosato","quantity":500,"quantityDelivered":0,"measuringUnit":"L","unitAmount":30,"totalAmount":15000}]' \
  --description "Compra de defensivos safra 25/26"

# Criar ordem em USD (valores convertidos: US$ 4,85 x 5,1395 = 24.9266 BRL)
aegro purchase-orders create --farm "<fazenda>" --company "Corteva" --order-date 2026-06-23 \
  --gross-amount 9472.10 --currency USD --currency-exchange-rate 5.1395 \
  --items '[{"product":"Joint Oil","quantity":380,"quantityDelivered":0,"measuringUnit":"L","unitAmount":24.9266,"totalAmount":9472.10}]'

# Lote com tabela de conferencia: aprove a tabela linha a linha e so entao
# escreva, no ambiente do trabalho (--complete nao escreve nada)
aegro purchase-orders create-batch --farm "<fazenda>" --from-file pedidos.json --env prod --complete
```

### 4.6 sale-contracts (contratos de venda) — CLI >= 0.23.0

Contrato de venda da producao (planos Avancado/Premium; tela Contratos).
Escrita **e leitura** pela API publica: `get`, `list` e `deliveries` tem rota
publica e bastam a API key. O CLI cai na API interna (OAuth) so contra servidor
que ainda nao tem essas rotas — se `get`/`list` pedirem login, o servidor e
antigo, nao e o contrato.

| Comando            | Tipo   | Parametros obrigatorios                      | Parametros opcionais |
|--------------------|--------|----------------------------------------------|----------------------|
| `create`           | POST   | `--company` (nome ou chave), itens (`--product`+`--quantity`+`--unit-amount` ou `--total-amount`; OU `--items` JSON) | `--crop`, `--date` (hoje se omitida), `--expected-delivery-date`, `--contract-code`, `--description`, `--producer`, `--gross-amount`, `--discount-amount`, `--unit` (default kg), `--tag` (repetivel), `--dry-run` |
| `update <key>`     | PATCH  | `--body` (JSON Merge Patch)                  | `--dry-run` |
| `delete <key>`     | DELETE | (nenhum)                                     | `--dry-run` |
| `get <key>`        | GET    | (nenhum)                                     | `--output` |
| `deliveries <key>` | GET    | (nenhum)                                     | `--output` |
| `list`             | POST   | (nenhum)                                     | `--company`, `--crop`, `--tag` (repetivel), `--search`, `--contract-code`, `--start-date`/`--end-date` (data do CONTRATO), `--delivery-start`/`--delivery-end` (previsao de entrega), `--page`, `--page-size`, `--sort-descending` |

Regras que mudam o resultado (comportamento da API publica em staging):

- **Sempre BRL** (moeda != BRL = 422 `must-be-brl`) e **item em unidade de
  MASSA** (kg, t, ...; `un`/`L` = 422 `must-be-mass`) — contrato de venda e de
  grao/producao.
- **O total NAO e recalculado da soma dos itens** (diferente do bill!): o
  servidor grava o `grossAmount` que voce mandar, mesmo divergente. O CLI usa
  a soma dos itens quando `--gross-amount` e omitido e avisa no stderr quando
  diverge. `netAmount` = gross − desconto, calculado pelo servidor.
- **Read-only**: `number`, `netAmount`, `lastModified` e os 4 eixos de
  progresso (`billProgress`, `shippingProgress`, `harvestProgress`,
  `nfeProgress` — projecao dos registros vinculados, omitidos quando zerados).
  O `update` recusa esses campos ANTES de enviar (exit 4).
- **DELETE e exclusao logica SEM restauracao pela API**, e contrato com
  progresso nao exclui (422). `get` de contrato excluido devolve "nao
  encontrado" com **exit 3**, igual ao de chave inexistente — os dois casos sao
  indistinguiveis pela API, entao nao leia exit 3 como "essa chave nunca
  existiu".
- **`--search` nao cobre o codigo do contrato do comprador** — para ele use
  `--contract-code` (match exato).
- **Vincular** lancamento/colheita/remessa/NF-e ao contrato e fluxo de TELA
  (paineis Conferencia / Movimentacoes fisicas / Financeiro); `deliveries`
  mostra o estado dos pares (saidas sem NF-e, NF-es sem saida, pareados).

```bash
# Contrato de 60 t de soja para a ADM, entrega em dezembro
aegro sale-contracts create --farm "<fazenda>" \
  --company "ADM DO BRASIL" --crop "Soja 25/26" \
  --product "SOJA" --quantity 60000 --unit-amount 2.00 \
  --expected-delivery-date 2026-12-15 --contract-code CTR-2026-0099 --execute

# Acompanhar: eixos de progresso e movimentacoes fisicas
aegro sale-contracts get saleContract::<id>
aegro sale-contracts deliveries saleContract::<id>

# Adiar a entrega sem tocar no resto
aegro sale-contracts update saleContract::<id> \
  --farm "<fazenda>" \
  --body '{"expectedDeliveryDate":"2027-01-31"}' --execute
```

---

## 5. Gotchas de API

### Formato de valor monetario: use {"currencyCode", "amount"}

A spec atual da API publica unificou o objeto monetario em
`MoneyPublicResource = {"currencyCode": "BRL", "amount": X}` — bills, parcelas,
contas bancarias e entradas de estoque. Historicamente a parcela aceitava
`{"amount": X, "currency": "BRL"}` (legado, ainda pode funcionar). Regra
pratica: **envie sempre `currencyCode`**; se receber 400, confira o formato.
Ordem de compra e diferente: `currencyCode` e `grossAmount` sao campos na RAIZ
do body (numeros simples nos itens), nao objetos aninhados.

### CRITICO: bill em moeda estrangeira NAO e suportado via API

Em `POST /bills`, `currencyCode: USD` e
**coagido silenciosamente para BRL**, e `currencyConversion`/
`currencyConversionQuoteType` sao **aceitos e ignorados** na escrita — o
lancamento sai errado sem nenhum erro. O CLI **bloqueia** `--currency != BRL`
em create-bill/create-bills com orientacao. Alternativas: lancar o valor JA
CONVERTIDO em BRL (registrando moeda/cotacao na descricao) ou lancar pelo app.
**Pedidos de compra em moeda estrangeira SAO suportados**: valores convertidos
para BRL + `--currency USD --currency-exchange-rate <cotacao>` (ver 4.5).

### PROMPT cria parcela JA PAGA (e desfazer a baixa custa desconto e juros)

`paymentMethod: PROMPT` gera (ou marca) a parcela unica como **realizada** na
propria criacao — equivale a dizer que o dinheiro ja saiu/entrou. Nao ha
unrealize na API publica; pelo CLI existe `reopen-installments` (API interna),
que devolve a parcela para em aberto mas **apaga desconto e juros** daquela
realizacao. Conta a vencer com parcela unica = `INSTALLMENT` com 1
parcela. `INSTALLMENT` sem `installments` retorna erro de validacao;
`NO_PAYMENT` descarta a conta bancaria e nao gera parcela.

### Com inputs, totalAmount e recalculado (soma dos itens)

Se a bill tem `inputs`, a API **ignora o `totalAmount` enviado** e grava o
total como a soma dos `amount` dos itens. Divergencia entre soma dos itens e
total da nota (frete, desconto, arredondamento) muda o valor do lancamento em
silencio — confira a soma antes de criar.

### Campo "Produtor": existe na API, so nao no `create-bill` do CLI

`producerKey` e aceito na **criacao** e no **PATCH** do lancamento, e a leitura
devolve `producer` com a empresa inteira. O `create-bill` do CLI nao tem flag
nem `--body`, entao pelo CLI o produtor entra num segundo passo:

```bash
aegro financial update-bill bill::<id> --farm "<fazenda>"   --body '{"producerKey": "company::<id>"}' --dry-run
```

A chave vem de `companies list`.

**Isto organiza o financeiro por produtor. Nao atribui nada ao Livro Caixa** —
ver a secao seguinte antes de prometer qualquer coisa a cliente que entrega o
LCDPR.

### 4.1.2 Livro Caixa do Produtor Rural (LCDPR)

Sao **dois campos irmaos e independentes** na mesma tela, e confundi-los ja fez
uma sessao de campo acreditar que a apropriacao estava automatizada quando so o
Produtor era preenchido:

| | "Produtor" | "Livro Caixa" |
|---|---|---|
| Campo | `producerCompanyId` / `producerKey` | `statementResultInformation` |
| O que faz | organiza a conta; **filtra** a lista de imoveis | **atribui** a conta a um imovel rural |
| API publica | existe | **nao existe** — so a interna, com `aegro auth login` |

Sem atribuicao, a parcela paga entra no LCDPR como **nao-atribuida** e alguem
atribui a mao, uma a uma. Com ela, o lancamento ja nasce no imovel certo.

```bash
# os destinos possiveis, com a INSCRICAO ESTADUAL, que e por onde o cliente
# reconhece o imovel. --all-farms porque o livro e compartilhado entre fazendas:
# o imovel certo pode estar cadastrado em OUTRA
aegro rural-properties list --all-farms --farm "<fazenda>" --output table

# lancando NF-e: o automatico casa a inscricao estadual do DESTINATARIO da nota
# com a do imovel (normaliza pontuacao e zeros a esquerda)
aegro received-fiscal-documents launch-bill <doc> --farm "<fazenda>" \
  --category "<categoria>" --bank-account "<conta>" --auto-rural-property --execute

# quando voce ja sabe o imovel (nome, inscricao estadual ou ruralProperty::<id>)
aegro received-fiscal-documents launch-bill <doc> --farm "<fazenda>" ... \n  --rural-property "0031021638" --execute

# conserto de conta JA lancada — uma por chamada
aegro financial assign-cashbook bill::<id> --farm "<fazenda>" \
  --rural-property "<nome|IE|key>" --execute
```

**O que fazer quando o automatico para.** `--auto-rural-property` recusa (sem
criar a conta) em tres casos, e todos pedem a mesma coisa: **pergunte ao
operador qual imovel**, nao escolha.

| Recusa | O que aconteceu | O que pedir |
|---|---|---|
| `RURAL_PROPERTY_NOT_FOUND` (nota sem IE) | a NF-e nao traz inscricao do destinatario | o imovel, por nome ou IE |
| `RURAL_PROPERTY_NOT_FOUND` (IE sem imovel) | a IE da nota nao esta cadastrada em nenhum imovel | confirmar se falta cadastro, ou qual imovel usar |
| `AMBIGUOUS_RURAL_PROPERTY` | dois imoveis com a mesma IE | qual dos dois, pelo nome exato ou pela key |

Nunca "resolva" escolhendo o primeiro: a atribuicao vai para a Receita, e uma
atribuicao **errada e pior que ausente** — a ausente aparece na lista de
pendencias do LCDPR, a errada nao.

**Outras recusas:**

- `CASHBOOK_NOT_ENABLED` — a fazenda nao tem o modulo Livro Caixa. Lance sem a
  flag e diga ao cliente que o modulo e um adicional do plano.
- `--no-payment` + atribuicao — conta sem parcela nunca gera linha no livro.
- `NOT_PERSISTED` — o servidor aceitou e **descartou** a atribuicao. A causa
  conhecida e falta da permissao de atribuir ao Livro Caixa no perfil do
  usuario; a conta foi criada, so a atribuicao faltou. Nao repita o lancamento:
  conserte com `financial assign-cashbook`.

**Nao existe pelo CLI:** atribuir no `financial create-bill` (lancamento manual,
sem NF-e) — aquele comando usa a API publica, que nao tem o campo. E pedido de
compra nao tem Livro Caixa nenhum.

### 4.1.3 Excluir lancamento (`delete-bill`) — CLI >= 0.28.0

Uma conta por chamada, pela API interna (exige `aegro auth login`; a API publica
nao exclui conta). **Sempre dry-run primeiro**, e so exclua com o usuario de
acordo com o que o dry-run mostrou.

```bash
aegro financial delete-bill bill::<id> --farm "<fazenda>" --dry-run
aegro financial delete-bill bill::<id> --farm "<fazenda>" --execute --confirm-delete
```

**A exclusao leva junto mais do que a conta, e o Aegro nao avisa nem recusa** —
nem na tela. Foi medido:

| O que a conta tinha | O que a exclusao faz |
|---|---|
| parcela PAGA | o pagamento sai do caixa e do saldo da conta bancaria |
| conciliacao bancaria CONFIRMADA | e **desfeita em silencio**; a linha do extrato volta para pendentes |
| entrada de estoque | a movimentacao e apagada |
| NF-e recebida | a nota volta para a fila de **nao lancadas** |
| pedido de compra / contrato de venda | o progresso e recalculado sem a conta |
| Livro Caixa | a linha da parcela paga fica orfa ate a proxima sincronizacao |

O `--dry-run` le a conta e lista cada um desses efeitos em `seraAfetado`. Leia
para o usuario — sobretudo a conciliacao, que ninguem espera perder.

**O CLI recusa (exit 4) antes de escrever:**

- sem `--confirm-delete`;
- conta de OUTRA fazenda (o servidor apagaria do mesmo jeito): rode com o
  `--farm` da fazenda dela;
- conta com parcela paga sem `--include-paid`. Antes de passar a flag, pergunte:
  **o erro e a conta ou so a baixa?** Se for so a baixa, desfaca ela com
  `financial reopen-installments` e nao exclua nada. O dry-run mostra as parcelas
  pagas mesmo sem a flag (e sai com 4);
- parcela paga dentro de periodo com fechamento financeiro: reabrir o periodo e
  decisao de quem administra a fazenda;
- conta recorrente sem `--recurrence` (ver abaixo).

Conta ja excluida: nada e enviado e o comando sai com 0 (`jaExcluida`).

**Nao ha desfazer pelo CLI.** A conta lida antes sai inteira em `antes` no
stdout: **guarde esse JSON** — e dele que se relanca a conta ou se refaz a
conciliacao a mao.

**Se sair `NOT_PERSISTED`**, a conta ficou pela metade (por exemplo: viva, sem as
parcelas). **Nao repita o `delete-bill`** — repetir reexecuta os efeitos no
servidor. Corrija pela tela e leve o `antes` junto.

#### Conta recorrente (`--recurrence`) — CLI >= 0.29.0

| `--recurrence` | Exclui | Deixa, **sem avisar** |
|---|---|---|
| `one` | so esta ocorrencia, **mesmo paga**; a serie e renumerada | — |
| `one-and-future` | esta (**mesmo paga**) e as futuras sem parcela paga | as futuras pagas |
| `all` | todas as ocorrencias sem parcela paga | as pagas — **inclusive esta** |

```bash
aegro financial delete-bill bill::<id> --farm "<fazenda>" --recurrence one-and-future --dry-run
```

O dry-run lista, ocorrencia por ocorrencia, o que sai (`excluir`), o que o
servidor vai pular por estar pago (`puladasPorEstarPagas`) e o que fica
(`mantidas`). Mostre as tres listas ao usuario — as puladas sao justamente o que
a tela nao diz. Se o comando recusar dizendo que nao conseguiu enumerar a serie,
exclua pela tela: sem a serie inteira o plano seria palpite.

### Parcelas: sem CRUD avulso, mas o VENCIMENTO muda em lote

Nao existem endpoints de criar/atualizar/excluir parcela individual (so
`filter`, `realizeList` e GET). Parcelas nascem no `create-bill`
(campo `installments`). Baixa errada se desfaz com `reopen-installments` (ver
abaixo).

**`update-bill` NAO altera parcela.** `installments` so existe no schema de
criacao; no PATCH o servidor **descarta o campo em silencio e responde 200**
com a conta inteira — indistinguivel de sucesso. Nunca tente mudar parcela por
aqui, em nenhuma versao.

**O vencimento, esse tem caminho:** `financial update-installments`, que usa o
lote de parcelas por fazenda.

```bash
# uma parcela
aegro financial update-installments --farm "<fazenda>" \
  --key installment::<id> --due-date 2026-11-20 --dry-run
aegro financial update-installments --farm "<fazenda>" \
  --key installment::<id> --due-date 2026-11-20 --execute

# um lote (a planilha vira CSV com as colunas key,dueDate): previa do servidor
# primeiro, e o MESMO comando com --execute so depois de o usuario conferir
aegro financial update-installments --farm "<fazenda>" --map vencimentos.csv --dry-run
aegro financial update-installments --farm "<fazenda>" --map vencimentos.csv --execute
```

Cinco coisas que mudam como voce conduz a conversa:

1. **E tudo-ou-nada.** Uma parcela inelegivel recusa o lote INTEIRO e nada e
   gravado. Nao existe "gravou metade" — entao nao ofereca conferir conta a
   conta depois de uma recusa.

   **A recusa aponta a linha culpada, e voce deve repetir esse nome ao
   usuario.** O servidor diz so o PROBLEMA (`not-found`, `other-farm`), nunca
   qual parcela — num lote de 102 isso mandaria conferir 102 chaves a mao. O CLI
   acrescenta "nao encontrou nesta fazenda: <chaves>", que sao as candidatas das
   tres recusas de identidade (inexistente, de outra fazenda, excluida — a
   leitura responde no escopo da fazenda do comando, entao as tres tem o mesmo
   sintoma). Conduza pela lista: tire essas linhas e repita o lote.

   Nas outras recusas do servidor (`already-paid`, conciliacao confirmada,
   fechamento financeiro) ele para na PRIMEIRA parcela inelegivel e o CLI nao
   lista as demais. Ai o caminho e o `--dry-run` do lote de novo depois de tirar
   a nomeada — ou, antes de montar o lote, filtrar em `financial installments
   --status NOT_PAID` para so entrar parcela em aberto. O teto de 500 e outra
   coisa: o proprio CLI recusa pela contagem, antes de chamar o servidor.
2. **O `--dry-run` e o veredito do SERVIDOR**, nao uma simulacao: ele chama o
   `/preview`, que calcula a operacao inteira sem gravar e recusa exatamente o
   que a escrita recusaria. Rode-o sempre antes do lote, e mostre o resumo
   (quantas parcelas, quantas contas, quanto soma).
3. **Mostre o `de -> para`, nao so o alvo.** O preview traz cada linha como
   `{parcela, de, para, mudou, lido}`. Duas coisas so aparecem ali: `mudou:
   false` denuncia a parcela que JA esta na data pedida (lote mirando a chave
   errada tem essa cara), e `lido: false` diz que a leitura nao trouxe aquela
   parcela — nao que ela nao muda.

   **Este e o unico registro do vencimento anterior que vai existir.** A resposta
   da escrita devolve so `key` e valor realizado, e o corpo enviado so tem o
   alvo: sem o `de`, um lote aplicado errado nao tem para onde voltar. No
   `--execute` ele segue em `vencimentoAnterior` — guarde a saida do comando
   antes de fechar o terminal. `--skip-verify` desliga a conferencia posterior,
   nunca esse registro.

   Numa RECUSA este bloco nao sai: o servidor recusa antes de o preview ser
   impresso, e quem nomeia as parcelas ali e a mensagem de erro (item 1). Nao
   prometa ao usuario um `lido: false` que ele nao vai ver.
4. **Parcela PAGA nao muda de vencimento.** A recusa diz isso com todas as
   letras. Reabra com `reopen-installments` (abaixo) e repita o lote depois — e
   a sequencia que a propria recusa do servidor manda fazer.
5. **O VALOR da parcela nao muda** por este caminho — o endpoint nao tem o
   campo. Se o pedido for valor, a resposta honesta e "pela tela".

Como montar o lote: pegue as chaves em `aegro financial installments` (filtre
por conta, fornecedor, status ou janela de vencimento). A chave e
`installment::<id>` — nao a da conta.

Recusas nomeadas e o que fazer: parcela de **outra fazenda** (quem autoriza e o
`--farm` do comando), **conciliacao confirmada** (desfaca antes com
`bank-reconciliation undo`), **lote misto** de receita e despesa (separe em
dois), **fechamento financeiro** ativo na data (exit 4; confira em `aegro
financial closes` e reabra o periodo pela tela, ou use outra data), **teto de
500** por operacao (recusa local do CLI; divida — cada lote e atomico por si).

### Baixa com data, desconto, juros ou conta: `settle-installments`

O caminho para registrar pagamentos como eles aconteceram no banco — varias
parcelas de uma vez, cada uma com a sua data, desconto, juros e conta. Exige
`aegro auth login` (API interna) no comando inteiro, `--dry-run` incluido: com
API key ele sai com exit 2 antes de ler qualquer coisa.

```bash
# varias contas pagas num pagamento so, da mesma conta: data e conta pelas flags
aegro financial settle-installments --farm "<fazenda>" \
  --key installment::<id1> --key installment::<id2> \
  --date 2026-08-27 --bank-account "<nome exato da conta>" --dry-run
aegro financial settle-installments --farm "<fazenda>" \
  --key installment::<id1> --key installment::<id2> \
  --date 2026-08-27 --bank-account "<nome exato da conta>" --execute

# desconto/juros diferentes por parcela: arquivo, uma linha por parcela
#   key;realizedDate;discount;interest;bankAccount
#   installment::<id1>;2026-08-27;115,36;;
#   installment::<id2>;2026-08-27;;12,50;
aegro financial settle-installments --farm "<fazenda>" --map baixas.csv \
  --bank-account "<nome exato da conta>" --dry-run
aegro financial settle-installments --farm "<fazenda>" --map baixas.csv \
  --bank-account "<nome exato da conta>" --execute
```

**Como montar o arquivo** — o CLI recusa, com exit 4, o que foge disto (o
separador e a excecao, ver o primeiro item):

- separador `;`, sempre. Com `,` o CLI so recusa linha com campo A MAIS: sob o
  cabecalho `key,discount,interest`, a linha `installment::a,115,36` e lida
  como desconto 115 e juros 36, sem recusa nenhuma;
- data em `AAAA-MM-DD` (o Excel costuma exportar `DD/MM/AAAA`: converta);
- arquivo em UTF-8 ("CSV UTF-8" no "Salvar como" do Excel);
- cabecalhos exatos, com esta grafia: `key`, `realizedDate`, `discount`,
  `interest`, `bankAccount` (o CLI compara letra a letra); so para leitura,
  `fornecedor`, `descricao`, `description`, `company`, `obs`, `note`. Coluna
  `valor`/`amount` e recusada;
- valor com no maximo 2 casas decimais. `1.500` (milhar sem centavos) e
  recusado como ambiguo: escreva `1500` ou `1.500,00`.

Celula vazia vale a flag: `bankAccount` em branco usa `--bank-account`, e
`realizedDate` em branco usa `--date`. Sem `--bank-account`, a conta fica a que a
parcela ja tinha. Sem `--date`, linha com `realizedDate` vazia recusa o lote
(exit 4, nomeando as parcelas sem data) — nada e gravado.

1. **Tudo-ou-nada**, como o lote de vencimento. Antes de escrever, a leitura
   previa do CLI nomeia de uma vez todas as parcelas **ja pagas** ou com
   **conciliacao confirmada** — repita essa lista ao usuario e tire-as do lote.
   As recusas que vem do servidor (fechamento financeiro, desconto maior que a
   parcela, lote misto) param na primeira parcela: tire a nomeada e repita o
   `--dry-run`. Data dentro de **fechamento financeiro** ativo e recusada com
   exit 4: confira em `aegro financial closes` e reabra o periodo pela tela, ou
   use outra data.
2. **O valor pago e do servidor**: `valor + juros - desconto`. O `--dry-run`
   chama o `/preview` e mostra `valorPagoCalculadoPeloServidor` por linha e o
   `resumoDoServidor` (`netAmount`, `discountAmount`, `interestAmount`; o numero
   esta em `losslessAmountRepresentation`). Mostre esses numeros, nao uma conta
   sua. O total do lote e o `netAmount`: a lista `baixas` do preview traz so as
   20 primeiras linhas (`baixasOmitidas` diz quantas ficaram de fora), entao
   somar as linhas nao fecha em lote grande.

   **`naoConseguiLerEstadoAtual` preenchido: pare** e repita o `--dry-run` quando
   a leitura voltar. Gravar assim perde para sempre a conta, o desconto e os
   juros de antes — o unico registro para desfazer.
3. **Campo em branco mantem, zero zera.** Desconto/juros nao informados deixam
   o que a parcela ja tinha. `--discount`/`--interest` por flag so valem com UMA
   parcela: com varias, o numero seria total ou por parcela — use as colunas.
   A linha do arquivo prevalece sobre a flag.
4. **Conta pelo nome EXATO ou pela key**, resolvida contra as contas **da fazenda
   do comando**. Pedaco de nome ("Sicredi" para "Sicredi Conta Movimento") ou
   nome repetido param o comando listando as opcoes — pergunte qual, nao
   escolha. Key `bankAccount::` de outra fazenda tambem para o comando, mas sem
   lista: confira o `--farm` e `aegro bank-accounts list`. Planilha com coluna
   `valor` e recusada: o lote nao tem valor pago livre.
5. **Guarde a saida do `--execute`.** `baixas[].conta.de`, `desconto.de` e
   `juros.de` sao o estado de antes, e o unico registro dele: reabrir a baixa
   apaga desconto e juros e **nao devolve a conta** anterior. `desfazer` traz o
   `reopen-installments ... --dry-run` pronto, com todas as parcelas e o
   `--farm`: rode-o como esta para ver o que sera apagado e, para aplicar, troque
   `--dry-run` por `--execute --confirm-undo`.
6. **Conferencia por releitura.** Depois de gravar, cada parcela e relida: status,
   data, conta, desconto, juros e valor pago. `NOT_PERSISTED` aqui quer dizer que
   o lote FOI aceito e as parcelas estao pagas, mas um campo divergiu — **nao
   repita** (seria recusado como ja paga); leia a divergencia e confira em
   `financial installments`. Divergiu data, conta, desconto, juros ou valor pago:
   o conserto e reabrir **so as parcelas nomeadas na divergencia** e baixa-las de
   novo com os dados certos. Nunca reabra o lote inteiro: reabrir apaga desconto
   e juros de todas e nao devolve a conta. Diga isso ao usuario antes, porque o
   desconto e os juros daquelas parcelas precisam ser informados outra vez.
7. **Erro de rede ou 5xx no `--execute` (timeout, conexao caida): nao repita.**
   O CLI rele as parcelas antes de reportar: se o lote foi aplicado, ele diz
   "NAO repita" e confere campo a campo. Se nem a releitura funcionou, confira
   em `financial installments` antes de qualquer nova tentativa — repetir um
   lote aplicado e recusado como ja paga, e o caminho que sobra (reabrir) apaga
   o desconto de uma baixa que valeu.
8. **Um pagamento que quitou varias contas, uma delas paga PARCIALMENTE**: a
   parcial nao cabe no lote. `settle-installments` para as cheias e `financial
   settle --realized-amount` para a parcial — nunca force desconto na parcial
   para ela caber no lote, isso grava um desconto que nao existiu. Avise antes o
   que o `settle` faz: ele **quita a parcela INTEIRA** pelo valor menor (o saldo
   nao fica em aberto), grava desconto e juros com o valor das flags (0 se
   omitidas, apagando os de antes) e **nao troca a conta** — a parcela fica na
   conta agendada.
9. **Teto de 500 parcelas por lote.** O CLI recusa pela contagem, antes de
   chamar o servidor. Acima disso, divida; cada lote e atomico por si.

**Nao faz:** baixa parcial ou valor pago que nao seja `valor + juros - desconto`
(use `financial settle`, uma parcela por vez, com `--realized-amount` — o
`settle` nao troca a conta, e `--discount`/`--interest` nele usam ponto decimal);
baixa de parcela ja paga (reabra antes); trocar a conta de parcela ja paga (so
pela tela do Aegro, por enquanto).

**Versao:** o comando existe a partir da CLI 0.29.0, e as recusas de nome parcial
de conta, de coluna `valor` e de valor com mais de 2 casas, a partir da 0.30.1.
Em CLI anterior a 0.29.0 a baixa ajustada e `financial settle`, uma parcela por
vez, sem troca de conta. Na 0.29.0 e na 0.30.0, siga as regras de arquivo acima mesmo sem o
CLI cobrar: use o nome completo da conta e nunca ponha coluna `valor`.

### Baixa feita por engano: `reopen-installments`

Quando a conta nasce "a vista", a parcela nasce **JA PAGA**. Se isso foi engano,
ha volta:

```bash
# SEMPRE primeiro: mostra o que sera apagado
aegro financial reopen-installments --farm "<fazenda>" --key installment::<id> --dry-run

# so depois de o usuario confirmar
aegro financial reopen-installments --farm "<fazenda>" --key installment::<id> \
  --execute --confirm-undo
```

**Avise ANTES de executar, sempre:** reabrir apaga mais do que o pagamento. O
servidor zera a data do pagamento, o valor realizado, a taxa de cambio da
realizacao e **o desconto e os juros** — eles pertenciam aquela realizacao —, e
a conciliacao que estava pendente continua pendente (parcela com conciliacao
CONFIRMADA e recusada: desfaca a conciliacao antes com `bank-reconciliation
undo`). **Desconto e juros digitados a mao
nao se recuperam.** O `--dry-run` mostra esses valores campo a campo: mostre-os
ao usuario e espere a confirmacao.

O `--confirm-undo` e obrigatorio em TODA escrita — nao so junto do `--execute`.
A distincao importa porque **fora do safe mode o CLI escreve sem `--execute`**:
`reopen-installments --key <chave>`, sozinho, e uma escrita. Quando o guard
estava preso ao `--execute`, era justamente a invocacao mais curta que desfazia
o pagamento sem ninguem confirmar nada. So o `--dry-run` dispensa a
confirmacao, porque ele nao escreve.

Ele existe para isto: o `--execute` diz "nao e simulacao", e nao diz "eu
entendi que isto apaga".

**A recusa nomeia a linha culpada aqui tambem.** `not-realized` (parcela ja
aberta), `other-farm` e `not-found` dizem so o problema; o CLI acrescenta as
chaves que a leitura previa nao encontrou. Repita esses nomes ao usuario —
numa reabertura em lote e por eles que se conserta a selecao.

**Reabrir nao conserta o vencimento** — e quase sempre e ele o errado. A sequencia
completa de um lancamento a vista feito por engano e:

1. `reopen-installments` (volta para em aberto, no vencimento original)
2. `update-installments` (corrige o vencimento)
3. se o pagamento de fato aconteceu, so que em outra data, com desconto ou de
   outra conta: `settle-installments` com os dados reais. Sem este passo a
   parcela fica EM ABERTO — nao encerre achando que resolveu.

Nao da para pular a etapa 1: parcela paga e recusada pelo lote de vencimento
(`already-paid`).

Recusas proprias da reabertura: **parcela ja em aberto** (nada a desfazer — o CLI
nomeia todas de uma vez antes de escrever) e **conciliacao confirmada** (desfaca
a conciliacao antes).

A partir da v0.22.0 o CLI recusa antes de chamar (exit 4), no `--dry-run` e no
`--execute`, junto com qualquer chave de topo fora de `BillPatchPublicResource`.
Ate a v0.21.0 o comando aceita e voce recebe o 200 mudo — a releitura parece
certa e a parcela nao mudou.

### Parcela a prazo exige conta bancaria

**Sempre passe `--bank-account` junto com `--installments`.** A parcela que vem
no payload **nao herda** a conta do lancamento: sem a flag ela nasce sem conta
bancaria e o dinheiro nao tem de onde sair. Isso vale em qualquer versao — e
defeito da API publica (API-018), nao do CLI.

A partir da v0.22.0 o CLI cobra a conta antes de enviar: no preenchimento
interativo pergunta, em modo nao-interativo falha. Ate a v0.21.0 ele aceita sem
a flag e a parcela nasce torta em silencio, entao **confira a conta na releitura**.

Nao ofereca `--payment-method PROMPT` para contornar: PROMPT cria parcela **ja
paga** (secao acima), que e outra coisa.

### fin-categories create exige todos os 6 campos

Campos obrigatorios: `--description`, `--type`, `--operation-type`, `--status`, `--bill-type`, `--code`.
Nao ha valores default. Omitir qualquer um retorna erro 422.

### purchase-orders --items e JSON string

O parametro `--items` recebe uma string JSON (nao e flag repetivel). Exemplo:
`--items '[{"elementKey":"element::xyz","quantity":10,"quantityDelivered":0,"measuringUnit":"L","unitAmount":30,"totalAmount":300}]'`
(`productKey` e item sem os cinco campos obrigatorios saem com exit 4).

### Filtros usam POST (nao GET)

Todos os endpoints de listagem (`installments`, `fin-categories list`, `bank-accounts list`, `companies list`, `purchase-orders list`) usam POST com body JSON, nao GET com query params.

### Ambiente: prod vs staging (multi-env)

`--env prod|staging` (ou `AEGRO_ENV`) seleciona base URL e credenciais por
ambiente -- cada ambiente tem credenciais proprias (`aegro auth login --env staging`).
`staging` (`app.staging.aegro.io`) e **uso interno** e serve para conhecer um
comando novo. **Nao serve como prova de que a operacao vai valer**, por tres
motivos medidos:

- **O que se lanca la some.** O ambiente inteiro e restaurado a partir de um
  snapshot de producao **todo dia as 03:15 BRT** — restore de cluster, sem merge
  e sem preservar escrita. Ajuste de estoque conferido a mao volta ao valor
  original no restore seguinte.
- **As chaves NAO diferem entre os ambientes.** Staging e uma copia de producao,
  com os mesmos `_id`: uma chave achada em staging vale em prod. O que nao vale
  e o **registro que voce criou la**. O batch de `create-bills` continua
  *name-based* de proposito — assim re-resolve cadastro criado depois do ultimo
  restore, num ambiente ou no outro.
- **Sucesso em staging nao e prova.** Existe caminho de escrita que aceita um
  campo **declarado no contrato** e responde 200 sem que a alteracao valha.
  O que protege e a tabela de conferencia (`--complete`)
  **antes** e a releitura **depois**, nos dois ambientes.

Nao sugira staging a clientes.

---

## 6. Padroes e Exemplos

### Listar despesas pendentes dos proximos 30 dias

```bash
aegro financial installments --farm "<fazenda>" --operation-type EXPENSE --status NOT_PAID \
  --due-date-start 2026-03-13 --due-date-end 2026-04-13
```

### Buscar categorias de despesa para vincular a insumo

```bash
# 1. Listar categorias analiticas de despesa
aegro fin-categories list --farm "<fazenda>" --type ANALYTIC --operation-type DEBTOR --status ACTIVE

# 2. Vincular categoria ao elemento (ponte estoque -> financeiro)
aegro elements set-categories --farm "<fazenda>" element::xxx --expense-category-key financialCategory::yyy
```

### Consultar saldo consolidado de contas

```bash
# Listar todas as contas e verificar saldo
aegro bank-accounts list --farm "<fazenda>" --output table
```

### Fluxo completo: criar fornecedor e ordem de compra

```bash
# 1. Criar empresa fornecedora
aegro companies create --farm "<fazenda>" --name "Syngenta Brasil" --type PROVIDER \
  --fiscal-code 60744463000178 --fiscal-type CNPJ

# 2. Anotar a key retornada (company::abc123)

# 3. Criar ordem de compra vinculada
aegro purchase-orders create --farm "<fazenda>" --company-key company::abc123 \
  --order-date 2026-03-15 --gross-amount 25000 \
  --items '[{"elementKey":"element::def456","quantity":200,"quantityDelivered":0,"measuringUnit":"L","unitAmount":125,"totalAmount":25000}]' \
  --description "Defensivos safra soja 25/26"
```

### Realizar parcelas vencidas em lote

```bash
# 1. Listar parcelas vencidas
aegro financial installments --farm "<fazenda>" --operation-type EXPENSE --status NOT_PAID \
  --due-date-start 2026-01-01 --due-date-end 2026-03-13

# 2. Apresentar a lista ao usuario (parcela, valor, vencimento) e obter
#    confirmacao explicita: realize marca como PAID em lote, na data e na
#    conta agendadas. Desfazer custa desconto e juros (reopen-installments).
#    Pago em outra data, com desconto/juros ou de outra conta: settle-installments.

# 3. Realizar as parcelas confirmadas (o --dry-run so mostra o corpo que sairia)
aegro financial realize --farm "<fazenda>" --key installment::aaa --key installment::bbb --key installment::ccc --dry-run
aegro financial realize --farm "<fazenda>" --key installment::aaa --key installment::bbb --key installment::ccc --execute
```

---

## 7. Anti-padroes

1. **Nao invente comandos de parcela.** `create-installment`,
   `update-installment` e `delete-installment` NAO existem (nem no CLI nem na
   API). Parcelas nascem no `create-bill` (campo `installments`); pagamento via
   `realize`; **vencimento de parcela ja lancada pelo `update-installments`**
   (lote por fazenda), e o **valor** so pela tela do Aegro. O que nunca serve
   para nenhum dos dois e o `update-bill`: ele responde 200 e nao grava (ver
   secao 5).

2. **Desfazer pagamento nao e de graca.** Nao ha unrealize na API publica; o
   caminho e `financial reopen-installments` (API interna), que exige
   `--confirm-undo` porque **apaga desconto e juros** junto com o pagamento e
   devolve a conciliacao para PENDING. Confirme ANTES de executar o realize —
   existir conserto nao torna a baixa errada barata. E lembre que reabrir nao
   conserta o VENCIMENTO: para isso, `update-installments` depois.

3. **Nao misture formatos de moeda.** Envie `{"currencyCode": "BRL", "amount": X}`
   (MoneyPublicResource unificado na spec atual). Em ordem de compra,
   `currencyCode`/`grossAmount` sao campos na raiz do body.

3a. **Nao exclua para consertar pagamento.** Se o erro e so a baixa (pagou
   errado, data errada), `delete-bill` e o caminho errado: ele leva junto a
   conciliacao, o estoque e a NF-e. Desfaca a baixa e mantenha a conta. E nunca
   passe `--include-paid` sem o usuario ter visto o dry-run.

4. **Nao use `cropProrateGroupKey` na raiz do bill.** E aceito e IGNORADO em
   silencio. Apropriacao direta = `financialApportion` (type CROP_PRORATE +
   cropKeys); apropriacao salva (grupo com percentuais) nao pode ser aplicada
   via API — so leitura.

5. **Nao associe lancamentos a categorias SYNTHETIC.** Somente ANALYTIC recebe lancamentos. Verifique o tipo com `aegro fin-categories get <key>`.

6. **Nao esqueca --parent-code ao criar subcategoria.** Sem `--parent-code`, a categoria sera criada como raiz, quebrando a hierarquia.

7. **Verifique saldo antes de sugerir realize.** O realize nao valida saldo bancario. Confirme com o usuario que ha saldo suficiente na conta antes de marcar parcelas como pagas.

8. **Nao crie empresa duplicada.** Antes de `companies create`, busque com `companies list --search-text "nome"` ou `--fiscal-number-type CNPJ` para evitar duplicatas. Atencao: a busca textual da API tem falso-negativo conhecido (empresa existente pode nao aparecer) — em caso de duvida, liste sem filtro antes de criar. `fiscalNumber` e obrigatorio (required na spec).

9. **Nao use PROMPT sem baixa confirmada.** PROMPT gera parcela JA PAGA, e desfazer isso depois apaga desconto e juros. Conta a vencer com parcela unica = INSTALLMENT com 1 parcela - inclusive quando o usuario diz "a vista" e o pagamento ainda nao aconteceu (1 parcela vencendo na data da nota).

10. **Nao confie no totalAmount quando enviar inputs.** Com itens, o total gravado e a soma dos `amount` dos itens — o totalAmount enviado e ignorado.

11. **Nao ignore a categoria dos itens.** Se a conta tem itens com categoria ja cadastrada (ou usada em lancamentos anteriores), categorize por item via `inputs` — jogar tudo numa categoria unica da bill distorce o DRE por categoria.

12. **Nao conclua que conta, parcela ou contrato nao existe por um "nao encontrado".** A leitura por chave responde igual para chave inexistente e para chave de outra fazenda: confira o `--farm` primeiro (regra completa em `/aegro-operacional`).
