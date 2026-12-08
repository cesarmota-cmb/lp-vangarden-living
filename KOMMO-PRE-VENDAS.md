# LPs → Kommo 01 - PRÉ-VENDAS

Pendente desde 08/12/2026. O mesmo arquivo está nos três repositórios (`lp-operaliving`,
`amoreiras-captacao` e `lp-vangarden-living`), e também como documento editável:
https://claude.ai/artifact/Fpu5xw1Kao7gUavfsrCrxS

## Resumo

As três LPs passam a mandar os leads só para o funil **01 - PRÉ-VENDAS** (`12646787`) do
Kommo. A mudança é toda nos gatilhos do Visimob Leads (leads.visimob.com): o código das LPs
não muda.

| LP | Webhook no Visimob | Destino hoje | Destino novo |
| --- | --- | --- | --- |
| Ópera Living | `1751d6cb25b844778e37ca650345c9ec` | Kommo, 03 - [ÓPERA] PRÉ-VENDAS (`13037831`) | Kommo, 01 - PRÉ-VENDAS |
| Residencial Amoreiras | `1490c737885d4a0487d530703e8c2617` | Kommo, 02 - [AMOREIRAS] PRÉ-VENDAS (`12675995`) | Kommo, 01 - PRÉ-VENDAS |
| Vangarden Living | `4f9f759144254d2c8c873fc18e063180` | Fora do Kommo (ferramenta da lançadora parceira) | Kommo, 01 - PRÉ-VENDAS, e para de ir para a parceira |

Os leads que já estão nos funis 02 e 03 ficam onde estão: a mudança vale só para leads novos.

## IDs de referência

O funil 01 - PRÉ-VENDAS recebe leads dos quatro empreendimentos, e quem separa é o campo
**Empreendimento** (`field_id` `461528`). Os três gatilhos precisam preenchê-lo, e o funil
exige esse campo numa das etapas (status `97849295`).

| Empreendimento | `enum_id` |
| --- | --- |
| Residencial Amoreiras | `362110` |
| Ópera Living | `362112` |
| Vangarden | `362114` |
| Plaza Acqua Living | `362108` |

Os IDs dos campos de rastreio (UTMs, gclid, fbclid, referrer) são os mesmos da conta inteira
e estão no `AGENTS.md` do repositório `lp-operaliving`. Conferido na API do Kommo em
08/12/2026.

## Ópera Living: trocar o funil

Só o `pipeline_id` muda. O resto do gatilho, incluindo o Empreendimento `362112`, continua
igual.

1. No Visimob Leads, abrir o gatilho POST do webhook `1751d6cb…` (Ópera).
2. No body, trocar `"pipeline_id": 13037831` por `"pipeline_id": 12646787`.
3. Salvar.
4. Reabrir o gatilho e conferir que o `pipeline_id` novo ficou gravado. O `AGENTS.md`
   registra que a edição de gatilho já falhou por diferença entre `payload_template` e
   `form_data.body`; o disparo usa o `payload_template`.

## Residencial Amoreiras: trocar o funil e conferir o Empreendimento

Como o funil 02 era só do Amoreiras, o gatilho pode não estar mandando o campo
Empreendimento. No funil geral ele é obrigatório.

1. No Visimob Leads, abrir o gatilho POST do webhook `1490c737…` (Amoreiras).
2. No body, trocar `"pipeline_id": 12675995` por `"pipeline_id": 12646787`.
3. Em `_embedded.leads[0].custom_fields_values`, conferir se existe o Empreendimento. Se não
   existir, acrescentar: `{"field_id": 461528, "values": [{"enum_id": 362110}]}`.
4. Salvar, reabrir e conferir os dois valores gravados, como no Ópera.

A LP do Amoreiras manda `whatsapp`, `entrada` e `fgts`. O resto do gatilho não muda.

## Vangarden Living: criar o gatilho do Kommo e desligar o destino atual

O Vangarden nunca foi para o Kommo, então o gatilho é novo. A parceira deixa de receber esses
leads: vale combinar com ela antes de desligar.

1. No Visimob Leads, no webhook `4f9f7591…` (Vangarden), desligar o envio atual para a suíte
   antiga / ferramenta da parceira.
2. Criar um gatilho POST para `https://lbraga.kommo.com/api/v4/leads/unsorted/forms`, com os
   mesmos headers do gatilho do Ópera (o token do Kommo já cadastrado no Visimob).
3. Montar o body a partir do modelo do Ópera (`AGENTS.md` do `lp-operaliving`), com as trocas
   da tabela abaixo.
4. Salvar, reabrir e conferir que o body ficou gravado.

| Onde | No modelo do Ópera | No Vangarden |
| --- | --- | --- |
| `source_name` | `LP Ópera Living V2` | `LP Vangarden Living` |
| `source_uid` | `opera-living-lp-form` | `vangarden-living-lp-form` |
| `metadata.form_id` | `opera-contact-form` | `vangarden-contact-form` |
| `pipeline_id` | `13037831` | `12646787` |
| Nome do lead | `Ópera Living - @nome` | `Vangarden Living - @nome` |
| Empreendimento (`461528`) | `enum_id` `362112` | `enum_id` `362114` |
| Telefone do contato e da nota | `@whatsapp` | `@telefone` |
| Nota: linha de interesse | `Interesse: @interesse` | `Tipologia: @tipologia` |
| Campos `213102` (gclientid) e `1723755` (ga_utm) | presentes | remover: a LP do Vangarden não envia |

A LP do Vangarden envia: `nome`, `telefone`, `email`, `tipologia`, `entrada`, `origem`,
`pagina`, `current_url`, `referrer`, os cinco `utm_*`, `gclid` e `fbclid` na raiz, além de
campos extras de atribuição (`primeiro_toque_*`, `landing_page`, `origem_detectada`) que podem
ir na nota se o comercial quiser.

## Teste e conferência

Um lead de teste por LP, preenchido no formulário da página no ar, com o nome
`TESTE - não atender`.

- [ ] Ópera: o card entra em 01 - PRÉ-VENDAS com Empreendimento Ópera Living
- [ ] Amoreiras: o card entra em 01 - PRÉ-VENDAS com Empreendimento Residencial Amoreiras
- [ ] Vangarden: o card entra em 01 - PRÉ-VENDAS com Empreendimento Vangarden, telefone no
      contato e tipologia na nota
- [ ] Nos três: contato com telefone e e-mail, nota com a entrada, UTMs na aba Estatísticas
      do card
- [ ] Nenhum lead novo nos funis 02 e 03, e nada novo na ferramenta da parceira
- [ ] Apagar os três leads de teste do Kommo
- [ ] Avisar o Cesar, que atualiza a documentação dos repositórios (`AGENTS.md`,
      `INTEGRACAO-LEADS.md` e `README.md` do Vangarden) e remove este arquivo

## Token do Kommo

O token fica só nos gatilhos do Visimob. No gatilho novo do Vangarden, reaproveitar o que já
está cadastrado, sem colar o token em mensagem, print, documento ou arquivo de repositório.
Se ele aparecer em algum desses lugares, revogar e gerar outro, como pede o `AGENTS.md`.
