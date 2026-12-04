---
name: aegro-entrada-nota-fiscal
requires-cli: 0.36.0
description: >-
  Orquestra a entrada de notas fiscais recebidas da SEFAZ no Aegro pela CLI:
  comeca pelo que o agente de lancamento de NF-e deixou pendente (e nunca relanca
  o que ele lancou), lista as notas nao lancadas, apresenta a ficha da nota
  (resumo identificavel + fornecedor resolvido + consulta SEFAZ), concilia
  produtos ao catalogo, verifica duplicidade e lanca como conta (bill) ou pedido de compra com vinculo NF-e<->bill.
  Sempre dry-run antes de execute. Detecta se o usuario e do time Aegro (diario
  de sessao) ou cliente (producao direta). Use quando pedirem "dar entrada em nota fiscal",
  "listar notas nao lancadas", "lancar essa NF-e como conta/pedido", "conciliar os
  itens da nota", "o que o agente de NF-e deixou pendente"; EN "launch SEFAZ
  invoice", "give entry to a received invoice". NAO use para lancar conta manual sem nota (use /aegro-lancamento-financeiro), lancamento em
  massa por planilha, ou NFS-e municipal (fora do recorte v1 -> revisar na UI).
---

# Entrada de Nota Fiscal no Aegro

## Objetivo

Decidir **o que fazer com uma NF-e recebida** e leva-la ao financeiro com
seguranca e rastreabilidade. Esta skill e a camada de **processo**: lista as
notas, mostra uma ficha identificavel, entende o que a nota e (despesa, receita,
remessa, retorno, transporte), concilia os produtos e **lanca** — como conta ou
pedido de compra — pelo grupo unificado `received-fiscal-documents`, que cria o
lancamento com **vinculo NF-e<->bill** (mesmo fluxo da UI web).

O preenchimento fino da conta (categoria, parcelas, rateio) apoia-se em
`/aegro-lancamento-financeiro`; aqui cuidamos da **decisao, da conciliacao e do
lancamento a partir do documento**.

> **Nota que veio da SEFAZ se lanca por aqui, nao pelo `financial create-bill`.**
> O caminho deste grupo (`received-fiscal-documents`) e o que concilia item a
> elemento, **vincula a NF-e a conta** e — com **todos** os itens conciliados e
> `--stock-location` — da entrada no estoque. O `create-bill` e para
> conta **sem** nota; usado numa nota da SEFAZ, ele cria uma conta que nao
> concilia item nenhum, e a nota **continua como nao lancada** na tela Fiscal —
> pronta para alguem lancar de novo. E o vinculo depende de um campo que so
> existe na **criacao** (`nfeAccessKey`, a chave de acesso): esquecer dele nao se
> conserta com um `update-bill` depois, porque o patch publico nao aceita esse
> campo (conferido no `BillPatchPublicResource`, serv-core). Se por algum motivo
> a nota tiver de ser lancada por fora, passe `--nfe-access-key <chave>` na
> criacao — e diga ao usuario o que ficou de fora (conciliacao e estoque).

## Modo da sessao: time Aegro vs. cliente (ler primeiro)

Antes de qualquer coisa, identifique quem esta operando pelo **e-mail do
usuario** disponivel no contexto da sessao:

- **Interno — e-mail `@aegro.com.br`** (time de Servicos / EV operando a fazenda
  de um cliente): opera no ambiente do trabalho, com **dry-run conferido antes
  de cada escrita e releitura depois**, e mantem o **diario de sessao** (ver
  secao propria). Este e o modo do piloto ENTRADA-44. Um ensaio em `staging`
  serve para conhecer um comando novo — **nao para provar que o lancamento vai
  valer**: o ambiente e reposto de producao todo dia as 03:15 BRT e o que foi
  lancado la desaparece (ver "Ensaio em staging: o que ele prova").
  A sessao interna **comeca pelo passo 0**: o que o agente de NF-e ja fez e
  deixou pendente na fazenda, antes de listar qualquer nota (salvo se o usuario
  pedir para ir direto a lista; ver "Pular o passo 0 a pedido").
- **Externo — qualquer outro dominio** (cliente operando a propria fazenda):
  opera **direto em producao**. **Nao conduza o cliente a staging** — o ambiente
  existe, nao e segredo, mas nao e o caminho dele. Diario/telemetria nao sao
  exigidos.

Se o e-mail nao estiver disponivel ou for ambiguo, trate como **externo** (o
default seguro e nao levar ninguem a staging). Um EV logado com conta pessoal
pode ativar o modo interno se dizer explicitamente que e do time.

> **A protecao que vale nos dois modos e o `--dry-run` antes de todo
> `--execute`**, conferido com quem opera. Em sessoes de agente, some a isso o
> `AEGRO_SAFE_MODE=1`: alem de exigir `--execute`, ele recusa escrita cuja fazenda
> nao veio de `--farm` (`IMPLICIT_FARM_BLOCKED`) — no envelope do dry-run, confira
> `farm` e `farmSource: "flag"` antes de aprovar.

## Pre-requisitos

- **Login OAuth**: os comandos usam **APIs internas** do Aegro — exige
  `aegro auth login` (nao funciona com API key). Confira com `aegro auth status`.
- Fazenda identificada em **cada comando** com `--farm "<Fazenda|farm::key>"`, e
  ambiente certo (`--env prod` no modo externo; `--env staging` no interno ate
  promover). Prefira a flag ao `farms select`: o state e global por maquina, e com
  varias sessoes abertas (uma por fazenda) a selecao de uma troca o alvo das
  outras. Em safe mode, a escrita recusa fazenda implicita
  (`IMPLICIT_FARM_BLOCKED`).
- `/aegro-financeiro` — bills, categorias, parcelas, empresas, contas bancarias.
- `/aegro-lancamento-financeiro` — sequencia de decisao de a pagar/receber.

## Comandos (grupo `received-fiscal-documents`)

Aliases PT entre parenteses. Todos aceitam `--env prod|staging`.

| Passo | Comando | O que faz |
|---|---|---|
| Listar | `list` (`listar`) `--start-date <YYYY-MM-DD> --end-date <YYYY-MM-DD> [--not-launched\|--launched] [--type NFE\|NFSE] [-o table]` | Resumo por nota: numero, fornecedor (e se ja tem cadastro), CFOPs, valor, se ja esta lancada e as contas vinculadas. Traz `sugestaoDestino` (triagem CFOP conservadora) e `instrucaoUI` para destinos nao executaveis. Alias PT: `--desde/--ate/--tipo/--texto`. |
| Detalhe | `items <doc>` (`detalhe`) `[--full]` | Itens (codigo, descricao, NCM, CFOP por item, qtd, valor), totais, pagamento/parcelas, fornecedor/produtor conciliados e sugestoes de elemento. `--full` = Invoice bruto. `doc` = numero, chave de acesso (44) ou key. |
| Status | `status <doc>...` | Confere em lote se cada nota ja foi lancada, com referencia das bills (guardrail contra duplicidade). |
| Conciliar | `conciliate <doc> --item CODIGO=elemento --execute` (`conciliar`) | Persiste o mapa produto-da-nota -> elemento (por fazenda+fornecedor+item), reaproveitado nas proximas notas. Elemento por nome ou id; preserva `conversionRate` salvo. |
| Lancar conta | `launch-bill <doc> --category X --bank-account C [--revenue\|--expense] [...] --dry-run/--execute` | Cria a conta **com vinculo NF-e<->bill**. `--revenue`/`--expense` **obrigatorio em nota de entrada**; `--bank-account` **obrigatoria** sempre que o lancamento gerar parcela (so `--no-payment` dispensa). |
| Lancar pedido | `launch-purchase-order <doc> --dry-run/--execute` | Idem como pedido de compra, com guard de pedido duplicado. |

> `preparar` foi **descontinuado** (ensinava o caminho publico sem vinculo
> NF-e<->bill, ENTRADA-84). Se aparecer, o stub aponta para `launch-bill --dry-run`.

Agente de lancamento de NF-e (grupo `nfe-agent`, so leitura, OAuth, CLI v0.36.0+;
ver passo 0):

| Comando | O que faz |
|---|---|
| `aegro nfe-agent pending --farm "<fazenda>"` | Notas por etapa, com a regra da tela "Notas do agente de NF-e": padrao `TO_RECONCILE` e `TO_POST`, emissao nos ultimos 30 dias. `--stage POSTED` (repetivel) troca a etapa; `--since`/`--until AAAA-MM-DD`, ate 366 dias. |
| `aegro nfe-agent executions --farm "<fazenda>"` | Ultimas rodadas (`--limit` 1 a 50, padrao 10) com as decisoes por nota: `outcome`, motivo, contas atuais (`currentBillKeys`) e `registrations` (fornecedor, produto e conciliacao que o agente cadastrou). So ve as 50 rodadas mais recentes. |
| `aegro nfe-agent config --farm "<fazenda>"` | Configuracao do agente na fazenda: `active`, `autonomyLevel`, `shadowMode`, `noteLimit`, `documentTypes`. |

Opcoes do `launch-bill` que replicam a UI web:
- `--category` (obrigatoria na pratica — aceita nome, id ou key; exige folha `ANALYTIC`)
- `--bank-account` (**obrigatoria** quando o lancamento gera parcela — aceita nome,
  id interno ou `bankAccount::<id>`). A parcela nao herda conta de lugar nenhum:
  sem a flag ela nasce sem conta bancaria e o dinheiro nao tem de onde sair.
  A partir da v0.22.0 o comando **recusa antes de qualquer escrita** (exit 4);
  ate a v0.21.0 ele aceita e a parcela nasce torta em silencio, entao **confira
  as parcelas na releitura**. Nao existe conta padrao, e a fazenda tem varias: escolher uma
  em silencio seria decidir por onde o dinheiro anda. Descubra com
  `aegro bank-accounts list`.
- Modo de pagamento (os mesmos rotulos da UI): `--no-payment` (Sem pagamento),
  `--prompt` (A Vista: 1 parcela **JA PAGA** - baixa automatica na criacao),
  `--installments N` (A Prazo: parcelas em aberto - N=1 vence na data da nota,
  N>1 sao mensais); sem nenhum, usa as duplicatas da propria nota (nota sem
  duplicatas: o efeito e 1 parcela em aberto na data da nota). Antes de
  escolher, leia a traducao logo abaixo: "a vista" dito pelo usuario **nao**
  vira `--prompt` automaticamente.
- `--currency USD --exchange-rate 5.42` (moeda estrangeira; parcelas acompanham)
- `--create-company` (cria o fornecedor com os dados da nota) e
  `--company <nome|id|key>` (desambigua emitente com CNPJ duplicado)
- **Estoque — duas flags, dois estoques diferentes** (ver secao 5b):
  `--stock-location <key>` movimenta o estoque de **INSUMO** e so vale em
  **despesa**; `--stock-harvest <asset::silo>` (+ `--stock-harvest-crop "Safra X"`)
  movimenta o estoque de **PRODUCAO** — e o que da **baixa** numa venda de graos.
- `--apportion-crop "Safra X"` (rateio), `--asset <id>`, `--tag`,
  `--description`, `--producer`, `--force`.
- `--no-attach-danfe` desliga o anexo automatico da DANFE. A partir da
  **v0.24.0** a conta nasce com a DANFE anexada; ate a **v0.23.0** nasce sem, e
  o anexo e um passo a parte (ver Comportamentos conhecidos).

### Pagamento: "a vista" (fala do usuario) != "A Vista" (rotulo da UI)

No Aegro, o rotulo **"A Vista" gera 1 parcela JA PAGA** (baixa automatica na
criacao; desfazer depois pede `financial reopen-installments`, que apaga
desconto e juros junto). Quando o usuario diz
que a nota "e a vista" - ou a nota vem sem duplicatas - ele normalmente
descreve a **condicao de pagamento** (vencimento na data da nota), nao uma
ordem para dar baixa.
Traducao correta:

| O que foi dito / esta na nota | Flag | Efeito |
|---|---|---|
| "a vista" (condicao; baixa NAO confirmada) | `--installments 1` | 1 parcela **em aberto** com vencimento na data da nota; o produtor confirma o pagamento depois |
| "a vista", pagamento JA feito **e** baixa automatica desejada | `--prompt` | 1 parcela ja paga na data da nota |
| Pagamento ja feito, mas o produtor prefere conferir antes de baixar | `--installments 1` | 1 parcela em aberto na data; apos a conferencia, a baixa (`realize` se foi na data e na conta agendadas; `settle-installments` se nao) |
| "a prazo" / nota com duplicatas | sem flag | parcelas das duplicatas (o cronograma real da nota) |
| Sem duplicatas e parcelamento combinado | `--installments N` | N parcelas mensais em aberto |
| Remessa / registro sem efeito de caixa | `--no-payment` | sem parcelas (ver secao 3) |

Qualquer linha desta tabela que gere parcela (`--installments`, `--prompt` ou as
duplicatas da nota) exige `--bank-account` — inclusive a traducao default de "a
vista". So `--no-payment` dispensa a conta. Ver a secao de opcoes do
`launch-bill`.

Se a fala e o documento conflitam (usuario diz "a vista"/"ja paguei" mas a
nota TEM duplicatas), as duplicatas sao o cronograma real: aponte a
divergencia e so sobrescreva com `--installments`/`--prompt` se o usuario
confirmar. Nota a prazo ja quitada: lance pelas duplicatas (nascem em aberto)
e registre os pagamentos em seguida com `financial settle-installments` — um
lote so, cada parcela com a data e a conta em que foi paga de fato (o `realize`
baixaria todas na data de vencimento de cada duplicata). **Pergunte ao usuario
a data e a conta de cada pagamento**: nunca assuma a data de emissao nem a conta
do lancamento. As chaves das parcelas novas nao vem prontas na saida do
`launch-bill`: pegue o `billId` dela e liste com `aegro financial installments
--farm "<fazenda>" --bill-key bill::<id>`. Sintaxe e regras do arquivo em
`/aegro-financeiro`.

### Vencimento diferente do que a nota diz

Por default o vencimento vem da NOTA: a duplicata quando ela traz uma, senao a
data de emissao. **Nao mude isso por conta propria.** Mas ha clientes com prazo
combinado que a nota nao reflete — nota de servico e CT-e entram vencendo na
emissao e o cliente paga 15 dias depois. Quando existir essa instrucao:

| Instrucao | Flag |
|---|---|
| "esse cliente paga N dias depois" — nota SEM duplicata (vence na emissao) | `--due-days N` |
| "paga cada parcela N dias depois do vencimento dela" — nota COM duplicatas | `--due-days N` |
| "vence no dia X" (parcela unica) | `--due-date AAAA-MM-DD` |

`--due-days` **desloca** cada parcela a partir do vencimento que ela ja tem:
nota 30/60/90 com `--due-days 15` vira 45/75/105. Nao e "N dias depois da
emissao" quando a nota tem duplicatas — nesse caso ("paga tudo 15 dias depois
da emissao", nota com duplicatas a 30 dias) nenhuma flag traduz a instrucao:
pergunte se o cliente quer uma parcela so (`--installments 1 --due-date
AAAA-MM-DD`) ou manter o carne da nota. As duplicatas sao o cronograma real:
so troque por `--installments 1` com o sim explicito do usuario, nunca por
conta propria. `--due-date` **fixa** a data e so vale
com UMA parcela — em nota parcelada o comando recusa, porque fixar colapsaria o
carne numa data so.

Nao combine com `--prompt`: aquela parcela nasce PAGA na data da nota, e o
comando recusa. Se a parcela ainda nao foi paga, e `--installments 1 --due-date
AAAA-MM-DD`; se ja foi paga em outra data, lance em aberto e registre a baixa
com `financial settle-installments`, na data e na conta reais (o `realize`
baixaria na data de vencimento). Em CLI anterior a 0.29.0, onde o comando nao
existe, a baixa com data e `financial settle`, uma parcela por vez.

**Confira no `--dry-run` antes de executar**: o preview traz `vencimentos` com a
data ja legivel e `vencimentoDefinidoPor`, dizendo se a data veio da nota ou da
flag. **Leia tambem o stderr**: parcela sem vencimento de origem nao tem de onde
deslocar, e o CLI avisa (`ATENÇÃO: ... vão SEM data`) sem recusar. Com esse
aviso, nao execute: use `--due-date` (parcela unica) ou `--installments N`.

**Prefira acertar no lancamento.** A data errada tem conserto —
`aegro financial update-installments` muda o vencimento de parcela ja lancada,
em lote — mas o conserto exige levantar quais parcelas erraram, e o lote e
atomico (uma linha inelegivel recusa o conjunto inteiro). Perguntar o prazo
ANTES de lancar um lote continua sendo o barato.

**Nunca traduza "a vista" direto para `--prompt`** sem confirmar que o
pagamento ja ocorreu **e** que a baixa automatica e desejada. O proprio time de
Servicos lanca nota com data a vista como "A Prazo" de 1 parcela na mesma data,
justamente para o sistema nao marcar "pago" sozinho e o produtor poder revisar
lancamentos retroativos.

## Fluxo de decisao

```text
0. nfe-agent pending: o que o agente de NF-e deixou
   |- TO_RECONCILE -> resolver cada nota com o motivo do agente (1b em diante)
   |- TO_POST      -> o agente preparou; revisar e lancar (1b em diante)
   '- POSTED       -> ja lancada: NUNCA relancar
        |
list (janela recente, --not-launched) -> so o que sobrou do passo 0
        |
1. Escolher a nota -> FICHA DA NOTA (obrigatoria, antes de qualquer pergunta)
        |
2. DUPLICIDADE: status <doc>  (financialEntryMultiplicity != NONE OU relatedBills -> ja lancada)
        |
3. CLASSIFICAR pelo trio: papel da fazenda (emitiu/recebeu) + CFOP + natureza
        |
4. CONCILIAR (padrao): produtos (item -> elemento); fornecedor/produtor por CNPJ
   (excecao: item sem quantidade -> nao concilia, secao 3)
        |
5. launch-bill (ou launch-purchase-order) --dry-run  ->  conferir  ->  --execute
        |
6. releitura: conferir na listagem/status o que ficou gravado (o dry-run nao prova)
```

## Sequencia de passos

### 0. O que o agente de NF-e ja fez

A fazenda pode ter o agente de lancamento de NF-e ativo: ele lanca ou prepara
notas sozinho. Comece por ele, para conferir so o que ele deixou pendente e
nunca relancar o que ele lancou:

```bash
aegro nfe-agent pending --farm "<fazenda>" --env <staging|prod>
```

A saida (JSON) traz `stageCounts` (todas as etapas do periodo, inclusive
`POSTED`) e `notes[]` com numero, fornecedor, valor, `stage`, o motivo
(`stageReasonText`, ou a chave crua em `stageReason` quando o texto vier `null`),
`lastProcessing` e, quando houver, `suspectedDuplicateBillKey`. Mostre ao usuario
a contagem por etapa e a lista, e trate nota por nota:

- **`TO_RECONCILE` ("A conciliar")**: o agente nao conseguiu ou desconfiou. Leia
  o motivo, ponha na ficha (passo 1b) e resolva pelo fluxo a partir dali. Com
  `suspectedDuplicateBillKey`, a nota pode ja estar lancada: passo 2 antes de
  qualquer outra coisa.
- **`TO_POST` ("Para lancar")**: o agente preparou e espera um humano. Revise
  (ficha, classificacao, conciliacao) e lance pelo passo 5, com `--dry-run`
  antes do `--execute`.
- So depois siga para o passo 1 com o que sobrou, pulando as notas ja tratadas
  aqui.

`truncated: true` quer dizer leitura incompleta, nao "nada pendente": estreite o
periodo com `--since`/`--until`. Para conferir o que o agente fez (decisoes,
contas e cadastros em `registrations`):
`aegro nfe-agent executions --farm "<fazenda>"`. Para a configuracao dele:
`aegro nfe-agent config --farm "<fazenda>"`.

**Pular o passo 0 a pedido.** Se o usuario pedir para ir direto a lista ou
trabalhar como antes, nao rode o passo 0: siga do passo 1. Continua valendo a
regra de nunca relancar nota que o agente lancou (passo 2, "Nota que o agente de
NF-e lancou nao se relanca"), e a verificacao de duplicidade segue sendo a
protecao.

**Quando o passo 0 nao roda, siga do passo 1 e diga ao usuario que nao deu para
ver o que o agente fez:**

- `aegro nfe-agent --help` falha: CLI anterior a v0.36.0, sem o grupo. Sugira
  atualizar (`pip install -U aegro`), mas nao espere por isso.
- `OAUTH_REQUIRED` (exit 2): a sessao esta so com API key; o agente so responde a
  login OAuth (`aegro auth login`).
- `AUTH_ERROR`: o papel do usuario nessa fazenda nao ve o agente.
- Qualquer outro erro (`FARM_KEY_REJECTED`, `UNKNOWN_NFE_AGENT_SHAPE`) tambem nao
  quer dizer "nada pendente".

Sem o passo 0, a verificacao de duplicidade (passo 2) segue sendo a protecao
contra relancar o que o agente lancou.

### 1. Listar e escolher a nota

`list --not-launched` na janela desejada. Apresente ao usuario como **tabela de
conferencia em texto** antes de qualquer lancamento. `--launched` mostra as ja
lancadas.

**Ja sei o numero da nota.** Busque por ele — nao va ao navegador, e nao
pagine a listagem inteira: `list` aceita `--search` (`-s`, ou `--texto`), que e
**busca no servidor** sobre numero, fornecedor e chave de acesso.

```bash
aegro received-fiscal-documents list --farm "<fazenda>" --env prod --search 161286
```

### 1b. FICHA DA NOTA (obrigatoria, antes de qualquer pergunta)

Antes de perguntar categoria/pagamento/qualquer coisa, apresente uma ficha
identificavel da nota escolhida (dados do `list`/`items` + dry-run):

```
NF-e 9161610 - emitida 15/07/2026 - R$ 1.600.000,00
Emitente: fornecedor_x (CNPJ **.***.**8/0001-**) - fornecedor resolvido no cadastro: SIM
CFOP: 1949 (Outra entrada) - Tipo de operacao: ENTRADA/RETORNO
Natureza da operacao: RETORNO DE COMODATO
Itens: COLHEITADEIRA CR6.80 (1 un) - PLATAFORMA DE SOJA (1 un)
Conferencia externa: https://www.nfe.fazenda.gov.br/portal/consultaRecaptcha.aspx
  (colar a chave de acesso: 3526...  - 44 digitos)
```

Sempre inclua: numero, datas, valor, emitente **mascarado** + "fornecedor
resolvido: sim/nao", CFOPs com descricao, **natureza da operacao**, itens e o
link de consulta publica da SEFAZ com a chave, para conferir fora do Aegro. Para ver o documento fiscal:
`aegro received-fiscal-documents xml <doc> -o nota.xml` e `danfe <doc> -o nota.pdf`.

### 2. Verificar duplicidade

Rode `status <doc>` (ou leia `financialEntryMultiplicity`/`relatedBills` do
`list`/`items`). Considere **ja lancada** quando `financialEntryMultiplicity != NONE`
**OU** `relatedBills` preenchido — verifique os dois. Se ja lancada: conciliar
ou arquivar, **nunca duplicar**. O guard de duplicidade tambem age no
`launch-bill` e mostra a(s) conta(s) suspeita(s) (inclusive deletadas — causa
comum de falso positivo); so use `--force` depois de confirmar que nao e real.

**Nota que o agente de NF-e lancou nao se relanca.** Nota em etapa `POSTED`, ou
com conta em `currentBillKeys` numa decisao do agente, esta lancada: nunca passe
por `received-fiscal-documents launch-bill`. Vale mesmo sem conta no `status`:
nota que o agente deu como entregue num pedido de compra fica `POSTED` so com a
remessa (`shipmentKey`, `purchaseOrderKey`), e lancar de novo duplica a entrada.
Para conferir uma nota, com a data de emissao dela:

```bash
aegro nfe-agent pending --farm "<fazenda>" --stage POSTED --since <AAAA-MM-DD> --until <AAAA-MM-DD>
aegro nfe-agent executions --farm "<fazenda>" --limit 50
```

### 3. Papel da fazenda + natureza fiscal

Do `items`: **a fazenda emitiu ou recebeu?** Combine com **CFOP** e **natureza
da operacao** — esse trio define a classificacao. Nao decida despesa/receita so
porque "parece compra".

**Nota de ENTRADA/RETORNO (CFOP 1xxx/2xxx, ex. 1949, 1905): cuidado redobrado.**
O CLI **se recusa a classificar** receita/despesa nessas notas (protecao apos um
quase-lancamento de R$ 1,6M como receita). Recomendacao default, nesta ordem:
1. **Arquivar** o documento (retorno de maquina/remessa sem efeito financeiro), ou
2. **Lancar sem efeito de pagamento** (`--no-payment` + `--expense`/`--revenue`
   — registro documental, sem parcelas), ou
3. So lancar cheio se o usuario confirmar o efeito financeiro real.
Nunca encaminhe lancamento cheio dessas notas sem alerta explicito.

**Nota recebida com CFOP 59xx/69xx de remessa ou retorno: NAO e compra — nao
monte conta a pagar.** Foram ~R$ 827 mil em passivo falso quase lancados numa
sessao (uma remessa para demonstracao 5912 e um retorno de deposito 5906),
evitados so pela leitura manual da natureza.

Desde o CLI **v0.17.0** esse guard existe **tambem no `launch-bill`**: nota de
nao-compra lancada como **despesa** para o comando, e so segue com
`--allow-non-purchase` (a decisao aparece no preview do dry-run). Em
**receita** o guard nao dispara — ele protege contra conta a **pagar** falsa, e
receita e classificacao explicita de quem opera (uma venda de producao com CFOP
1905 e legitima; ver secao 5b).

Isso **nao dispensa a leitura**: o guard olha so o CFOP, e a natureza da
operacao ("RETORNO DE COMODATO") costuma decidir antes. Leia `cfopCode` +
`natureOfOperation` no `items` ANTES de oferecer qualquer lancamento — e trate
o bloqueio do CLI como segunda rede, nao como a primeira.

- **Nao-compra (default: arquivar ou acionar a pessoa):** 5905/5906/5907
  (deposito/armazem e retornos), 5912/5913 (demonstracao), 5901/5902
  (industrializacao), 5915/5916 (conserto) — e os equivalentes interestaduais
  69xx. Em 5949/6949 ("outra saida"), decida pela natureza da operacao.
- **Nao confunda com os 59xx lancaveis:** 5929 (cupom->nota de abastecimento)
  e 5922/5923 (faturamento/entrega futura) tem fluxo normal de lancamento.
- **Devolucao** (grupos x2xx/x41x) segue **fora do recorte v1**: revisar na UI.
- So siga para `launch-bill` se o usuario confirmar explicitamente o efeito
  financeiro real, e registre essa confirmacao na conversa.

**Nota COMPLEMENTAR (de preco ou valor): quantidade zero e o formato certo.**
Reconheca pela natureza da operacao ("Nota Complementar de Preco") e pelo item
com `quantidade: 0` no `items`, com o valor preenchido. E o caso tipico da usina
pagando premio ou diferenca de preco da cana ja entregue. A mercadoria foi
declarada na nota ORIGINAL; a complementar so acerta o valor. Por isso a
quantidade vem zerada: repeti-la contaria a entrega duas vezes. **A nota NAO
esta errada** — nao peca ao cliente para corrigi-la.

Item com quantidade zero nao e exclusivo da complementar: tambem aparece em nota
de ajuste, de devolucao, de credito ou debito e ate de finalidade normal. Quem
diz qual e o campo `finNFe` do XML, que o CLI le e mostra (ver abaixo).

- **Como lancar:** receita (ou despesa) so de valor, **sem estoque**. Se o CFOP
  for de entrada (1xxx/2xxx), passe `--revenue` ou `--expense` explicito — o CLI
  nao classifica sozinho. A complementar e excecao ao default de arquivar dessas
  notas: ela tem efeito financeiro real.
- **Nao passe `--stock-harvest` nem `--stock-location`:** nao ha mercadoria, e o
  comando recusa com exit 4.
- **Nao concilie o item nesta nota:** a conta vai sem insumos, e o comando
  recusa `--conciliate` (exit 4) para nao salvar um de/para que valeria para as
  proximas notas do fornecedor. O aviso de "mapeamento com defeito" que ele
  imprime vale para as **proximas notas de entrega**, nao para esta.
- **Leia o texto da nota antes do rateio:** ele costuma dizer a safra de
  referencia ("COMPL. PRECO REF. PREMIO SAFRA 2025/26"), que pode ser anterior
  a safra corrente. Rateie nela com `--apportion-crop "<safra>"` e confirme com o
  usuario. Em receita o servidor pode descartar o rateio: leia a conferencia que
  o comando imprime depois de lancar.
- **Retencao (ex. INSS) citada no texto:** o lancamento sai pelo valor cheio da
  nota. Pergunte ao usuario como a fazenda registra a retencao, e nao altere o
  `--total` sem essa decisao.
- **Confira no dry-run se o CLI trata o caso:** o `preview` deve trazer
  `notaSemQuantidade` (com `finNFe` e `semInsumos: true`), e o stderr avisa "Nota
  sem quantidade ...". Com `finNFe: 2` e complementar; com `finNFe: null` o XML
  nao foi lido — confirme a finalidade pela natureza da operacao antes de
  seguir. Nota de **devolucao** (`finNFe: 4`) o comando recusa: revise na UI.
- **Sem `notaSemQuantidade` no preview, NAO rode o execute:** o CLI ainda manda o
  item com quantidade zero, e o servidor devolve `400 Requisicao invalida` so com
  `correlationId`, com qualquer combinacao de flags. Nao tente variacoes: lance
  pela UI.

### 4. Conciliar entidades — por padrao, sempre

> **Excecao:** nota com item sem quantidade (complementar e afins, secao 3) nao
> se concilia — a conta vai sem insumos e o comando recusa `--conciliate`.

Conciliar preserva o **detalhamento por item** (elemento do catalogo, custo,
estoque). Conduza a conciliacao salvo opt-out explicito:

- **Produtos**: para cada item, o `items` traz `sugestaoCatalogo` (quando ainda
  nao ha de/para) ou `conciliadoCom` (quando ja ha). Busque tambem candidatos com
  `aegro elements list -s "<nome do item>"`. So depois rode
  `conciliate <doc> --item CODIGO=Nome --execute`. Item com `conciliadoCom` ja
  tem de/para salvo e nao precisa de `conciliate`: mostre a descricao da nota e
  o elemento vinculado lado a lado, e so regrave se o usuario disser que esta
  errado.
  Nao existindo candidato, ofereca criar o elemento (`aegro elements create-item`)
  ou seguir sem baixa de estoque (explicando a consequencia).
- **Nota com muitos itens** (ou fazenda com milhares de elementos): resolva
  TODOS os itens antes de gravar qualquer um, e apresente ao usuario uma tabela
  unica (codigo, descricao da nota, elemento proposto, unidade da nota x unidade
  do elemento, fator) para um "sim" so.
  - No `--item`, passe o **id do elemento** que o `elements list` devolveu
    (`CODIGO=<id>`), nao o nome: nome parecido com outro do catalogo para o
    comando por ambiguidade (exit 4). Se o CLI responder "Não resolvi element"
    para o id, repita so esse item pelo nome exato.
  - Ate a v0.35.0 cada `--item` por nome rele o catalogo inteiro, e o comando
    fica minutos **sem imprimir nada**. Silencio nao e travamento: mande no
    maximo 3 `--item` por chamada e espere terminar. Se a chamada for cortada,
    rode `items <doc>` e veja o `conciliadoCom` antes de repetir — repita so o
    que nao gravou.
  - Itens sem elemento no catalogo: liste-os de uma vez e pergunte, por item, se
    cria o elemento ou se fica sem conciliar. **Nao crie em serie sem esse sim**:
    elemento criado errado nao some com a nota, e um item fora ja deixa a conta
    sem estoque (regra do tudo-ou-nada, abaixo) — nesse caso criar os outros nao
    compra nada.
  - Unidade: o elemento novo nasce na unidade em que a fazenda **controla o
    estoque**, nao na da nota. Unidade da nota diferente da do elemento exige
    `--conversion-rate CODIGO=fator` no mesmo `conciliate`; sem saber o fator
    (embalagem, peso do saco), pergunte — nunca use 1.
- **Livro Caixa (LCDPR)**: se a fazenda tem o modulo, a conta precisa dizer a
  qual **imovel rural** pertence — e isso **nao** e o campo "Produtor".
  `--auto-rural-property` casa a inscricao estadual do DESTINATARIO da nota com
  a do imovel; `--rural-property <nome|IE|key>` quando voce ja sabe. Recusa por
  IE ausente, nao cadastrada ou ambigua = **pergunte qual imovel**, nao escolha.
  Ver `/aegro-financeiro` (secao 4.1.2).
- **Fornecedor / produtor**: vem conciliado por CNPJ->empresa no `items`; se
  faltar, use `--create-company` no lancamento ou cadastre em `/aegro-financeiro`.

> **`sugestaoCatalogo` e PALPITE, nao resposta — confirme com o usuario antes de
> gravar.** Ela vem de similaridade de TEXTO sobre a descricao da nota, com o
> limiar mais frouxo do sistema (0.85), e o servidor **nao usa** o codigo do
> produto do fornecedor, o NCM nem o GTIN, que estao todos no XML. O score nao e
> exposto: voce nao tem como saber se a sugestao veio quase certa ou no limite.
>
> Errar aqui e pior do que nao conciliar. Sem cadastro o fluxo avisa; com o
> elemento errado o custo e o estoque vao para o **produto errado em silencio**.
> E o de/para fica **salvo por (fazenda, fornecedor, codigo do item)**: a partir
> dali TODA nota seguinte daquele fornecedor recebe o elemento errado
> automaticamente, como se fosse fato, sem passar por similaridade de novo.
>
> Exemplos, todos aceitos pela similaridade:
>
> | descricao na NF-e | sugerido (errado) |
> |---|---|
> | `ADUBO FB 20 00 20` | `ADUBO BT 20 00 20` |
> | `ADUBO MS KCL 00 00 60` | `ADUBO TO KCL 00 00 60` |
> | `SOLUPAN SD4=40 5LT SINODET` | `SOLUPAN GALAO` |
> | `ONU 1202 - OLEO DIESEL B S500 ADITIVADO` | `DIESEL` |
>
> Regra pratica: **mostre a descricao da nota e o nome do catalogo lado a lado e
> peca o "sim" do usuario para toda sugestao, sem excecao.** Nao julgue voce
> mesmo se sao "obviamente o mesmo produto": `ADUBO FB 20 00 20` e
> `ADUBO BT 20 00 20` passam nesse teste e sao adubos de marcas diferentes. Quem
> erra ao olhar as duas strings e o mesmo que erraria de novo.
>
> Nem o nome do catalogo **inteiramente contido** na descricao da nota e seguro:
> a nota pode dizer MAIS e ser outro produto. `ONU 1202 - OLEO DIESEL B S500
> ADITIVADO` -> `DIESEL` (aditivado e outro produto); `UREIA PROTEGIDA NBPT` ->
> `UREIA` (outro fertilizante). Confirme tambem nesses casos.
>
> Suspeitando de de/para ja salvo errado, o conserto e `conciliate` com o item
> certo — ele regrava o vinculo e vale para as proximas notas.

> **Conciliacao parcial -> conta SEM baixa de estoque** (o backend exige total =
> soma dos insumos; e tudo-ou-nada). Para ter estoque, concilie **todos** os
> itens.
>
> O `launch-bill --stock-location` **recusa** (exit 4) quando a entrada de
> estoque nao seria possivel — item sem conciliacao, ou nenhum item estocavel.
> Mesmo assim confira no resultado que o estoque entrou: a recusa cobre os casos
> que o CLI enxerga antes de gravar.

### 5. Lancar — sempre dry-run primeiro

```bash
# --env explicito nas DUAS fases: staging no modo interno, prod no externo.
# Sem ele o comando usa o default e um lancamento interno pode ir para producao.

# 1o: preview (nenhuma escrita acontece; o plano completo e exibido)
aegro received-fiscal-documents launch-bill --farm "<fazenda>" --env <staging|prod> <NUMERO> \
  --category "Categoria" --bank-account "<conta bancaria>" --expense --dry-run

# 2o: so depois que o usuario conferir o plano (fornecedor, categoria, parcelas, valor):
aegro received-fiscal-documents launch-bill --farm "<fazenda>" --env <staging|prod> <NUMERO> \
  --category "Categoria" --bank-account "<conta bancaria>" --expense --execute
```

Descubra o nome exato da categoria com `aegro fin-categories list -s "<trecho>"`
("Combustivel" nao casa "Combustiveis e Lubrificantes"); a conta exige categoria
**ANALYTIC** (folha) — sinteticas nao servem.

**Conferencia do dry-run — 3 checagens obrigatorias antes do `--execute`:**

1. **Nomes resolvidos no cadastro.** O dry-run **serializa localmente e NAO
   valida no servidor**: categoria/tag/conta com typo passam batidas e so
   estouram (ou entram erradas) no `--execute`. Resolva cada nome antes, via
   listagem (`fin-categories list -s`, `elements list -s`, cadastros de
   `/aegro-financeiro`) — nunca confie no dry-run para pegar nome errado.
2. **Total da conta = o que se deve ao fornecedor.** E o "VALOR TOTAL DA NOTA"
   do DANFE (`vNF` no XML): produtos, menos desconto, mais ICMS-ST, IPI, frete,
   seguro e outras despesas. Os nomes dos campos enganam: em `items --full`,
   `value` e esse total, e `totalValue` e o **bruto dos produtos antes do
   desconto**, que ninguem paga. Quando os totais divergem o comando **para**
   (exit 4) e exige `--total <valor>`:
   - **Leia os rotulos pela versao.** Se a mensagem traz o bloco `Composição`,
     `totalNota` e o total da nota. Sem esse bloco (ate a v0.35.0) os rotulos
     estao trocados: `totalNota` e o bruto e `valorProdutos` e o total da nota.
     Passar o `totalNota` dessas versoes em nota com desconto cria conta **maior
     que a divida**. Na duvida, confira com `value` do `items --full` ou com o
     DANFE.
   - **Desconto nao e divergencia.** Ele ja esta abatido no total da nota e nos
     itens. Nunca suba o `--total` para "fechar" com o bruto.
   - **Com itens conciliados o total tem de ser a soma dos itens** (`somaItens`).
     O valor de cada item ja traz frete, seguro, IPI e ICMS-ST e ja abate o
     desconto, entao a soma costuma **bater** com o total da nota; nao espere
     divergencia so porque a nota tem frete ou imposto. Quando sobra diferenca,
     ela nao cabe nessa conta. Mostre a diferenca ao operador e
     deixe ele escolher: (a) `--total <somaItens>`, mantendo itens e estoque, e
     a diferenca lancada a parte em `/aegro-lancamento-financeiro`; ou (b) sem
     conciliar, com `--total <total da nota>`, perdendo itens e estoque. Nao
     escolha (b) sozinho para o comando passar.
   - Repita `--dry-run` e `--execute` com o mesmo `--total`.
3. **Quantidades do estoque plausiveis.** Confira `inputs[].amount` do dry-run
   contra a quantidade da nota: distorcao tipo x1000 indica `conversionRate`
   errado persistido na conciliacao (ex. fator 1000 com nota e elemento na
   MESMA unidade, que deveria ser 1). Nesse caso, lance **sem**
   `--stock-location` **nem** `--stock-harvest` (a mesma distorcao infla os
   dois estoques; com a flag o cost-apportion tende a dar 422) — corrija com
   `conciliate --unit`/`--conversion-rate`, rode um novo dry-run e so ai
   execute, e reporte via `/aegro-feedback-dev`.

Como **pedido de compra**: `launch-purchase-order <doc> --order-code <n> --dry-run`
(depois `--execute`). Requer itens conciliados (itens sem conciliacao ficam fora
do pedido — o comando avisa); itens conciliados ao mesmo elemento sao agregados.

### 5b. Nota que MOVIMENTA ESTOQUE — escolha o estoque certo

> Requer CLI **v0.18.0+** (`--stock-harvest`). Confira com `aegro --version`;
> em versao anterior a flag nao existe e **nao ha caminho de baixa de producao
> pelo CLI** — o fluxo e a UI web (Estq. Producao -> VENDER).

O Aegro tem **dois estoques** e cada um tem a sua flag. Errar a flag foi o
atrito de campo que gerou o ENTRADA-170: numa venda de graos, `--stock-location`
nao da baixa nenhuma da producao.

| Quero... | Flag | Vale em |
|---|---|---|
| Entrada de **insumo** comprado (adubo, defensivo, semente) | `--stock-location <stockLocation::key>` | so **despesa** — em receita o comando para com exit 4 |
| **Baixa** de **producao** vendida (graos saindo do silo) | `--stock-harvest <asset::silo>` + `--stock-harvest-crop "Safra X"` | **receita** = saida; despesa = entrada (compra de graos) |

**A direcao vem da conta, nao da flag**: com `--stock-harvest`, receita **baixa**
o silo e despesa **credita**. Nao existe flag de sentido — classifique a conta
certo e o estoque segue. E o mesmo grupo que a UI monta no switch "RETIRAR E
MOVIMENTAR ITENS -> Estoque de producao".

```bash
# Venda de arroz com baixa do silo (o caso do feedback):
aegro received-fiscal-documents launch-bill <NUMERO> --revenue \
  --category "Venda Agricola" --bank-account "<conta bancaria>" \
  --stock-harvest asset::<id-do-silo> --stock-harvest-crop "Safra Arroz 25/26" \
  --farm "<Fazenda>" --env prod --dry-run
# so depois de o usuario conferir o preview, o MESMO comando com --execute:
aegro received-fiscal-documents launch-bill <NUMERO> --revenue \
  --category "Venda Agricola" --bank-account "<conta bancaria>" \
  --stock-harvest asset::<id-do-silo> --stock-harvest-crop "Safra Arroz 25/26" \
  --farm "<Fazenda>" --env prod --execute
```

Tres coisas que fazem o comando parar antes de escrever — e o conserto:

- **O silo e um `asset` do tipo GARNER**, id de 24 hex. Pegue em
  `aegro assets list --farm "<Fazenda>" --env <staging|prod> --type GARNER`
  (sem `--farm`/`--env` o id pode vir da fazenda/ambiente errado); nome nao
  resolve aqui, e asset que nao seja silo o comando recusa dizendo que nao
  existe nesta fazenda.
- **Todos os itens conciliados**, e o grao (item de categoria SEED) numa unidade
  **compativel com kg** (`kg`, `t`, `sc60`...). `un`/`L` nao convertem — o
  lancamento para e manda reconciliar com `conciliate --unit` /
  `--conversion-rate`. Semente **contada** (`mil sem`, `sc60k sem` e o resto
  da familia de contagem) tambem nao e compativel com kg e nao entra neste
  grupo. O grupo aceita so semente + servico: adubo/defensivo no
  meio da nota faz o comando reclamar do item, com o codigo dele.
- **A safra e obrigatoria na pratica** (`--stock-harvest-crop`): sem ela a baixa
  nasce sem origem de producao. Nome de safra resolve normalmente.

Depois do `--execute`, o comando **confere a movimentacao no servidor** — existe?
no silo certo? no sentido certo? na quantidade e unidade certas? na safra certa
(o rateio com `--stock-harvest-crop` e conferido junto)? — e responde
"saida de N conferida". Se nao conseguir conferir, o envelope sai `partial` com
`stockUnverified`: **isso nao quer dizer que falhou**, quer dizer que ninguem
confirmou. Confira na UI (Estq. Producao -> Movimentacoes) antes de cogitar
relancar; relancar duplica a baixa.

### 6. Ensaio em staging: o que ele prova

`staging` (`https://app.staging.aegro.io`) e bom para **conhecer um comando
novo** e ver a forma da saida. Nao e prova de que a operacao vai valer, e a razao
esta no ambiente, nao no comando:

- **O que voce lanca la some.** Staging e restaurado por completo a partir de um
  snapshot de producao **todo dia as 03:15 BRT** — sem merge, sem preservar
  escrita. Ajuste conferido a mao volta ao valor original no restore seguinte,
  e a maioria volta.
- **As chaves sao as MESMAS de producao** (e uma copia, com os mesmos `_id`).
  Uma chave achada em staging vale em prod; o **registro que voce criou la**,
  nao. Mesmo assim, prefira o **NUMERO da nota** e os nomes (categoria, safra,
  fornecedor) a chaves: eles re-resolvem no ambiente certo, e cadastro criado
  depois do ultimo restore existe num ambiente e nao no outro.
- **Sucesso em staging nao e prova.** Ha caminho de escrita no Aegro que aceita
  um campo **declarado no contrato** e responde 200 sem que a alteracao valha.
  Releia sempre.

O que protege de verdade, nos dois ambientes:

```bash
# A fazenda vai no PROPRIO comando (--farm), nao num 'farms select' anterior:
# assim o alvo nao depende de estado global que outra sessao pode ter trocado.
# SEMPRE --dry-run primeiro, e --env explicito:
aegro received-fiscal-documents launch-bill <NUMERO> --category "..." --expense \
  --bank-account "<conta bancaria>" --dry-run --env prod --farm "<Fazenda do Cliente>"
# O EV confere o plano (incluindo o campo farmSource) e SO ENTAO:
aegro received-fiscal-documents launch-bill <NUMERO> --category "..." --expense \
  --bank-account "<conta bancaria>" --execute --env prod --farm "<Fazenda do Cliente>"
```

- **Dry-run e inegociavel**, e ele **serializa localmente**: nome errado passa
  batido e so estoura (ou entra errado) no `--execute`. Resolva cada nome antes,
  na listagem.
- **Releia depois de gravar** (`status <doc>` ou a listagem): e a unica coisa que
  distingue "gravou" de "respondeu 200".
- O guard de duplicidade continua ativo; em prod, duplicata e dado real de
  cliente — **investigue antes de qualquer `--force`**.

## Escopo por release (v1)

- **Triagem: 100%** — toda nota recebe `sugestaoDestino`.
- **Execucao: parcial** — `launch-bill`/`launch-purchase-order` funcionam;
  **remessa e arquivar sao classificacao + instrucao de UI na v1** (execucao na
  v1.1); a skill mostra a `instrucaoUI` e nao tenta executar.
- **NFS-e Nacional** funciona; **NFS-e municipal -> "revisar" na UI**. CT-e e
  devolucoes (CFOP de retorno/devolucao) ficam **fora**: nao lance pelo CLI.

## Casos que acionam a pessoa (v1)

| Caso | Sinais | Acao |
|---|---|---|
| Contra-nota / retorno | espelha uma emissao existente | localizar a emissao e **arquivar** (instrucao de UI) |
| Transporte em suspensao | natureza de transporte, ICMS suspenso | **acionar a pessoa** |
| Remessa sem processo | remessa sem venda/compra fechada | vincular a pedido/contrato ou **acionar a pessoa** |
| NFS-e municipal / CT-e / devolucao | fora do recorte v1 | **revisar na UI** |

## Comportamentos conhecidos

| Comportamento | O que fazer |
|---|---|
| **"500 cosmetico"**: o servidor as vezes responde 5xx **depois** de criar a conta. O `launch-bill` detecta, mas **a conta existir nao prova que o lancamento inteiro persistiu** — a conta e gravada ANTES das parcelas e fora de transacao. | "A conta FOI criada" **nao e mais sinal de sucesso sozinho**: leia o que vem depois. Se disser lancamento **PARCIAL** (exit 1, a partir da v0.22.0), a conta ficou sem as parcelas — **corrija pela UI e NAO relance**, relancar duplica. Ate a v0.21.0 esse aviso nao sai: confira as parcelas na UI por conta propria. |
| **Lancamento PARCIAL**: a partir da v0.22.0 o comando confere a contagem de parcelas gravadas contra a enviada e sai com exit 1 quando nao bate. Ate a v0.21.0 ele nao confere: o 5xx e a unica pista. | Nunca trate exit 1 como "tentar de novo": a conta ja existe. Abra a conta na UI e complete as parcelas. Na v0.21.0, depois de qualquer 5xx **confira as parcelas na UI antes de concluir** — e nao relance. |
| Guard de duplicidade acusa por numero da nota **na fazenda inteira** (nao so por fornecedor); mostra a(s) conta(s) suspeita(s). | Confira as contas listadas; so `--force` apos confirmar que nao e duplicata real. |
| Categoria financeira e **obrigatoria** e o CLI ainda nao sugere sozinho (a UI sugere). | Pergunte/descubra com `fin-categories list -s`. Exige folha ANALYTIC. |
| Conciliacao parcial -> conta **sem baixa de estoque** (tudo-ou-nada). | Concilie **todos** os itens para ter estoque. |
| Fornecedor recem-criado demora a "aparecer" (consistencia eventual); o CLI contorna buscando por CNPJ. | Se falhar mesmo assim, aguarde ~10s e repita. |
| Busca por chave de acesso (44 digitos) so olha os 50 documentos mais recentes. | Prefira o **numero** da nota (busca no servidor). |
| `xml`/`danfe`/`status` que nao acham a nota respondem "nao encontrado" igual para nota de outra fazenda. | Antes de dizer que a nota nao chegou, confira o `--farm`: o grupo pode ter a nota na fazenda do outro CNPJ. |
| Nota de ENTRADA/RETORNO exige `--revenue`/`--expense` explicito (nao infere). | Siga a secao 3: default e arquivar ou lancar sem pagamento. |
| Desde a **v0.17.0** o `launch-bill` **bloqueia** NF de nao-compra (59xx/69xx) lancada como **despesa**; em receita nao dispara. | Libere com `--allow-non-purchase` so apos conferir. O guard le so o CFOP — a natureza da operacao continua sendo leitura sua (secao 3). |
| Nota com item sem quantidade (complementar e afins) cujo dry-run **nao** traz `notaSemQuantidade` no `preview`: o execute devolve `400 Requisicao invalida` so com `correlationId`. | Nao e defeito da nota nem da conciliacao — nao repita variacoes de flags. Lance pela UI (secao 3). |
| Totais divergentes (total da nota x soma dos itens) **param** o lancamento. Frete, IPI e ST ja vem dentro do valor do item e sozinhos nao causam isso. Ate a v0.35.0 a mensagem rotula o bruto dos produtos como `totalNota`. | Checagem 2 da conferencia do dry-run (secao 5): o total e o valor total da nota do DANFE, nunca o bruto; com itens conciliados, o operador decide entre soma dos itens e lancar sem itens. |
| `conciliate` com varios `--item` por nome fica minutos sem saida em fazenda com milhares de elementos (ate a v0.35.0). | Nao e travamento. Id do elemento no `--item`, no maximo 3 por chamada; cortou, confira `conciliadoCom` no `items` antes de repetir (secao 4). |
| `--stock-location` **nunca** da baixa de producao — e o estoque de **insumo**, e em nota de receita o comando para (exit 4). | Venda de graos usa `--stock-harvest <asset::silo>` (secao 5b), CLI v0.18.0+. |
| Apos `--execute` com estoque, o envelope pode sair `partial` com `stockUnverified`. | **Nao relance** — a conta foi criada; faltou a *conferencia*. Confira na UI (Estq. Producao -> Movimentacoes). |
| Conciliacao pode ter `conversionRate` errado persistido (ex. 1000 com nota e elemento na mesma unidade) — estoque sairia x1000; `--stock-location` -> 422 de cost-apportion. | Checagem 3 da conferencia do dry-run (secao 5): confira `inputs[].amount` vs quantidade da nota; distorcido -> lance sem `--stock-location` e reporte. |
| Unidade da nota nao reconhecida (ex. SC) gravava `measuringUnit: "ENUM_NOT_FOUND"` em silencio. Na **v0.17.0+** o `conciliate` grava a unidade do **elemento** e o `launch-bill` recusa mapeamento com defeito. | Siga o conserto que o proprio comando indica: `conciliate <doc> --unit CODIGO=un` e/ou `--conversion-rate CODIGO=fator`. O de/para e reusado por (fazenda, fornecedor, item) — fator errado contamina a proxima nota. |
| Semente pode estar cadastrada em **contagem** (`seed`, `mil sem` ou o saco padrao da cultura: milho `sc60k sem`, soja `sc200k sem`, sorgo `sc500k sem`). A unidade da nota (`SC`, `BAG`, `MIL`) nao diz se a embalagem e de kg ou de sementes, e o CLI nunca deduz. `bag3M sem`/`bag5M sem` sao embalagem de **compra**: valem na nota e na conta, nunca como unidade do elemento. | Dentro da contagem o fator e fixo: nota em bag de 5 milhoes e elemento em `sc200k sem` -> `--conversion-rate CODIGO=25` (4 bags = 100 sacos); nota em sacos de 60 mil e elemento em `mil sem` -> `60`. Cultivar nova vinda de nota em bag: cadastre no saco padrao da cultura, nunca em `bag5M sem`. Entre kg e contagem nao ha fator sem o PMS do lote: pergunte ao operador, nunca use 1. Se o CLI recusar `--unit` com unidade de contagem (exit 4, versao anterior a 0.35.0, que nao conhece a familia), pare: mantenha a unidade atual, nao troque por `kg` ou `un` e nao crie outra cultivar para contornar (ver `/aegro-estoquista`). |
| Dry-run serializa localmente e **nao valida nomes no servidor** (categoria/tag/conta com typo passam). | Checagem 1 da conferencia do dry-run (secao 5): resolva cada nome via listagem antes do execute. |
| `items <numero>` ambiguo pede a key completa mas nao lista os candidatos. | Rode `list` com `--texto <numero>` (ou a janela de datas) para ver os candidatos e escolher a key. |
| A partir da **v0.24.0** o `launch-bill` e o `launch-purchase-order` anexam a DANFE no proprio create (`--no-attach-danfe` desliga); ate a **v0.23.0** o registro nasce sem anexo e nada avisa. | Na v0.24.0+ **nao anexe de novo** depois de lancar: um `files attach` ali deixa a mesma DANFE duas vezes na conta. Ate a v0.23.0, baixe com `danfe <doc> -o nota.pdf` e anexe com `files attach --entity bill --key bill::<id> --file nota.pdf --execute`. |
| Anexo que falha **nao** bloqueia o lancamento: o registro e criado sem ele. O aviso sai no stderr e o envelope traz `anexo.status: "falhou"`, com o `status` geral em `partial` — nunca `verified`. | Leia o `anexo` do JSON antes de dar o lancamento por completo. Para reanexar, use a chave S3 que o aviso traz (`files attach --url ...`) — **nunca** `--file`, que sobe o arquivo de novo e deixa duas copias. Nao relance o comando: o registro ja existe. |
| Conteudo que nao e PDF (pacote com mais de um arquivo) **nao** vira anexo, e o lancamento segue sem ele. | E aviso, nao erro: a conta esta certa. Baixe a DANFE com `danfe <doc>` e anexe por `files attach` se o cliente exige anexo. |

## Diario de sessao (modo interno / EV)

No modo interno, registre em `$AEGRO_LEARNING_DIR/journal-<data>-<ev>.md` (ou
`./journal-piloto-notas.md` se a var nao existir) — comando, resultado, erro,
atrito e o que fluiu bem. Verifique no inicio da sessao se
`AEGRO_LEARNING_DIR`/`AEGRO_TELEMETRY_DIR` estao definidos; se faltarem, avise
que a sessao esta "cega" para a medicao e **ofereca configurar na hora**. Ao fim,
ofereca compilar o diario para o time de dev via `/aegro-feedback-dev`.

No modo externo o diario nao e exigido; se o cliente quiser reportar um problema,
ofereca registrar num arquivo local e orientar o envio pelo canal de suporte.

## Setup da fazenda e playbook de regras

O **playbook** e um arquivo Markdown **por fazenda** com as regras confirmadas
(conta por modo de pagamento, categoria default por fornecedor/CFOP/NCM, rateio
por safra, semantica de data, moeda default, quando a nota vira pedido...). Ele
vive na **skill**, nao no CLI: a skill le o playbook e traduz as regras em
flags/valores explicitos nos comandos, e declara na conversa **quais regras
aplicou** (auditavel). O CLI permanece deterministico.

- **Formato:** um `playbooks/<fazenda-slug>.md` por fazenda (frontmatter com
  fazenda/env/data + regras em secoes). Um arquivo por fazenda para carregar so o
  contexto relevante e nunca vazar regra de um cliente em outro.
- **Onde salvar:** default `$AEGRO_LEARNING_DIR/playbooks/` quando a var existe.
  Quando nao existe (cliente, ou EV sem a var), **o usuario nao precisa saber de
  variavel de ambiente**: no setup a skill pergunta onde salvar em linguagem
  simples ("vou guardar as regras desta fazenda junto dos seus arquivos — ok?") e,
  nas sessoes seguintes, se nao encontrar, pergunta onde esta e registra a
  resposta. **Nunca falhe em silencio** por diretorio ausente.
- Sessoes seguintes comecam com "playbook carregado: N regras".

**Setup (primeira conversa) — modelo "confirmar > perguntar":**

0. **Documento existente primeiro:** pergunte se ja existe um documento com as
   definicoes da fazenda (planilha de regras, doc de onboarding, anotacoes) e
   **ingira** — um documento vale mais que dez confirmacoes; o que ele responde
   nao e perguntado.
1. **Observar antes de perguntar:** leia os cadastros e os ultimos 60-90 dias de
   contas/notas e **proponha** regras ("as notas da Corteva viram sempre
   'Defensivos' pagas da conta corrente — confirmo como regra?"), em vez de um
   formulario em branco. Inclui **detectar o perfil da fazenda**: usa pedido de
   compra? remessa? rateio? SEFAZ ou so XML? — o perfil decide quais fluxos a
   triagem sequer oferece.
2. **Teto de cerimonia:** setup em <= 10 min e ~6 confirmacoes; o que nao deu para
   confirmar vira **regra pendente**, proposta quando o caso aparecer na triagem
   ("primeira nota da Bayer — uso Defensivos?"). O playbook cresce em uso.
3. **Sem jargao:** a localizacao do arquivo e oferecida como default em linguagem
   de usuario; escolha explicita so se a pessoa se importar.

> O de/para item<->catalogo **nao** vai ao playbook: a conciliacao ja persiste
> server-side por fornecedor+item e e reaproveitada.

## Entregue o link da conta lancada

Depois do `launch-bill --execute`, ofereca o link que abre a conta gerada
pela nota — e o caminho mais rapido para a pessoa conferir rateio, itens e
categoria sem procurar o lancamento na lista:

```
{host}/farm/{farmId}?billId={billId}#farm-finance
```

**Atencao ao dialeto:** `launch-bill` passa pela API interna e devolve `id`
e `farmId` (ja sem o prefixo `tipo::`), nao `key`/`farmKey`. Use esses
campos direto.

Nao existe link direto para a **nota** (documento recebido) — so para a
conta. Se a pessoa quiser ver a nota, o maximo e a secao:
`{host}/farms/{farmId}/fiscal/received-fiscal-document`. Diga que e a lista,
nao a nota.

Regras que nao podem ser puladas (detalhe em `/aegro-operacional`, secao
"Link Direto para a Entidade"): host vem do `--env` da sessao
(`https://app.aegro.com.br` em prod, `https://app.staging.aegro.io` em
staging), a URL usa a chave **sem** o prefixo `tipo::`, e link com aba
invalida **nao da erro** — cai na home da fazenda em silencio. Nunca invente
template por analogia.

## Proximos workflows

| Situacao | Proximo workflow |
|---|---|
| Preencher a conta a pagar/receber | `/aegro-lancamento-financeiro` |
| Regras de bills/categorias/parcelas | `/aegro-financeiro` |
| Cadastrar fornecedores em lote | `/aegro-importacao-fornecedores` |
| Conferir impacto no caixa | `/aegro-visao-geral` |
| Compilar erros da sessao para o dev (interno) | `/aegro-feedback-dev` |
