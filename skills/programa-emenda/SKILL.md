---
name: programa-emenda
description: Use when registering a state parliamentary amendment (emenda parlamentar estadual) in Transferegov.br / Esteira de Parcerias - creating or editing a Programa for a beneficiário específico, adding a Parlamentar Estadual, Beneficiário Parlamentar, conta, GND3/GND4 values or período de propostas, or disponibilizar a programa so it starts receiving proposals.
---

# Cadastrar programa de emenda parlamentar estadual

**REQUIRED BACKGROUND:** use `transferegov:transferegov` (login, regras de confirmação, `telas.md`, `erros.md`).

## Visão geral

Uma emenda estadual vira um **Programa** na Esteira de Parcerias, com um **Beneficiário Parlamentar**
(a OSC que recebe). O programa só começa a receber propostas depois de **Disponibilizar**.

A ordem importa porque o modal do beneficiário pesquisa duas coisas que precisam já existir:

```
Parlamentar Estadual ──┐
                       ├──> Programa > Beneficiários e Contas > Incluir Beneficiário Parlamentar
OSC em Terceiro Setor ─┘
```

## Passo 0: reúna os dados antes de abrir o navegador

**Os padrões mudam e variam por usuário e órgão.** Os exemplos abaixo são de uma época e de um
órgão, não são regra. Antes de montar o resumo, leia o registro pessoal do usuário
(`~/.local/share/transferegov-skills/padroes/<UF>/`: `geral.md` e o arquivo do órgão, se existirem)
e os programas mais recentes do mesmo
órgão em Gerenciar Programa (todas as abas, sem gravar). Diferença entre a tela e o registro: mostre e
pergunte qual vale. Durante o cadastro, anote no registro pessoal cada correção do usuário. Método,
formato e o que sobe para a skill: `padroes.md`.

Peça ao usuário, **numa pergunta só**, o que faltar:

| Dado | Exemplo (sessão de referência) |
|---|---|
| Código, nome e tipo do parlamentar; ano | 11, nome do deputado, Individual, 2026. Vêm da planilha/painel de emendas do usuário. Não presuma o nome a partir do código. Em RR (emendas de 2026), o código é a **linha do parlamentar na tabela de emendas** (Indicação × Ind./Col. Impositiva × Col. Não Impositiva), sem contar a linha da comissão; a Comissão Mista de Orçamento, Fiscalização Financeira, Tributação e Controle (nome usado no Diário da ALE-RR) é sempre **100**, Tipo **Comissão** (autora das emendas coletivas). **Não** use a ordem alfabética de uma lista "INDICAÇÃO" com todos os deputados: ela inclui quem não tem emenda e dá códigos errados. Confirme com o usuário de qual tabela vem o código antes de cadastrar. |
| Número da emenda | 118 |
| CNPJ do beneficiário | CNPJ da OSC, no formato 00.000.000/0000-00 |
| Valores: GND3 (custeio) e/ou GND4 (investimento) | GND3 R$ 190.000,00, sem GND4 |
| Programa novo ou existente | Na referência foi **um programa novo por emenda**. Emenda dividida entre OSCs, ou várias emendas num projeto só: ver "Um programa por projeto" em `sei.md`. |
| Nome do programa | "2425 FOMENTO À DIFUSÃO CULTURAL - Emenda 118": ação + emenda, nada mais. **Não acrescente o beneficiário nem o evento** ao nome, nem quando a mesma emenda já tem outro programa: o nome repetido é aceito (2026-00082 e 2026-00087, emenda 123; 2026-00079 e 2026-00092, emenda 42), e o código do programa e o beneficiário já distinguem os dois. |
| Tipo de Instrumento e Parceria/Normativo | Termo de Fomento / Decreto Estadual nº 40.317-E/2026, **só quando o beneficiário é OSC** (o decreto rege parcerias com o terceiro setor). Confirme o instrumento na minuta do termo ou no plano de trabalho do processo. Beneficiário que é município ou outro órgão (ex. convênio com prefeitura) não usa esse decreto, nem o checklist de fomento nos Requisitos e Anexos: pergunte ao usuário qual instrumento, normativo e checklist valem. |
| Categoria de Despesa (tem que casar com os GND) | Custeio > **Serviços + Materiais**. Orientação recebida pelo usuário em 2026: quando o objeto é serviço, marcar Materiais junto não está errado. A proposta só oferece as categorias que o programa marcou (`proposta/telas.md`), então marcar as duas deixa a OSC lançar também o material usado no serviço. Investimento só se houver GND4 (ER148). |
| Origem de Recurso e Valor Global | "Repasse"; Valor Global = valor da emenda (190.000,00) |
| Objetivo, Problema(s), Público-Alvo, Resultados Esperados | Pergunte de qual processo SEI tirar. Pode não ser o mesmo dos documentos da OSC. Qual documento dá cada campo: `sei.md`. |
| Conta: nome da categoria, tipo, descrição, código BB Ágil, nome personalizado | Ex.: "CONTA ESPECIFICA - EMENDA 1", Bancária, "CONTA CORRENTE EMENDA 1 - SESAU", código BB Ágil, "EMENDA 1 - SESAU". O padrão do órgão vem do registro pessoal ou de um programa já salvo do mesmo órgão. **Código BB Ágil: pergunte se o usuário tem uma tabela de mapeamento** (em 2026, uma planilha que liga cada ação do PEAOE ao código do programa BB Ágil, ex. ação 2179 → 493). Não deduza o código. Com código BB Ágil preenchido, o Nome Personalizado é obrigatório (ER148). |
| Período de recebimento de propostas | 01/12/2026 a 24/12/2026. Pode começar no dia do cadastro. |
| Requisitos | checklist do Decreto 40.317/2026 (`sei.md`, "Requisitos a partir do checklist") |
| Configuração de Anexos (tipos que a **OSC** anexa na proposta, não os PDFs do programa) | Ex.: "Outros" = Sim; "Check List do Decreto nº 40.317/2026" → Dados; "Cotações Específicas" → Plano de Trabalho; "Projeto Específico" → Plano de Trabalho; os três obrigatórios. Os tipos variam por órgão: veja o registro pessoal e um programa já salvo. Os PDFs tirados do SEI (QDD, checklist, decreto) vão em **Anexos** do programa, não aqui. |
| Plano de Trabalho | Padrões da aba, salvo o que o registro pessoal ou o usuário disser. Confira "Exigir Datas Específicas no Plano de Trabalho?": o padrão da tela é Sim, e há usuários que marcam "Não - Programa Permite Sazonalidade". |

Não invente texto de Objetivo/Problema. Leia o processo SEI indicado pelo usuário com o MCP do SEI e
mostre o rascunho antes de usar. O mapa campo × documento (espelho da emenda, ofício de remanejamento,
DDO, cartão CNPJ, checklist) e as armadilhas de leitura estão em `sei.md`.

**Dado que não está claro: pergunte ao usuário, não escolha por ele.** Vale para qualquer campo, no
passo 0 e no meio do preenchimento, quando a tela pede algo que o resumo não cobriu. Conta como "não
claro":

- o documento não traz o dado, ou traz de um jeito que dá para ler de duas formas;
- duas fontes divergem (ex. o espelho diz R$ 190.000,00 e o ofício diz R$ 180.000,00);
- o dado só sairia de dedução (ex. adivinhar a categoria de despesa pelo nome da ação);
- o usuário deu o dado, mas ele não bate com o que a tela ou o documento mostra.

Junte as dúvidas numa pergunta só quando der, e diga de onde veio cada candidato. Não preencha com o
valor "mais provável" nem deixe o padrão da tela no lugar sem avisar. Os únicos padrões que dispensam
pergunta são os que o usuário confirmou no resumo do passo 0 ou que estão no registro pessoal dele.

### Conferir os parlamentares na fonte oficial (RR)

Parlamentar estadual não se exclui (`transferegov/telas.md`), então confira a lista do usuário antes de
cadastrar. Para a LOA 2026 de Roraima, duas fontes públicas trazem os autores das emendas:

- **Portal da Transparência da ALE-RR** (`transparencia.al.rr.leg.br`) > Planejamento > LOA >
  "Emendas Parlamentares ao Orçamento". A pasta "Emendas Individuais" tem uma subpasta por deputado
  (24 em 2026); a pasta "Emendas de Comissão" tem as da comissão.
- **Diário da ALE-RR** (`diarios.al.rr.leg.br`, com busca no texto). A edição 4574, de 16/01/2026,
  publica os 397 formulários de emenda ao PL 282/25 (LOA 2026): nº 1 a 138 dos 24 deputados, em ordem
  alfabética, e nº 139 a 397 da Comissão Mista. O PDF baixa por
  `https://diarios.al.rr.leg.br/api/v1/portal/diarios/<id>/pdf` (a 4574 é o id 26); o link de
  `wp-content/uploads` devolve HTML. Cada formulário diz o autor ("AUTORIA"), o número da emenda, a
  ação, a fonte e o valor.

Busca externa sempre numa aba nova e isolada (`isolatedContext`), nunca na aba logada do Transferegov:
navegar a aba logada para outro site perde o formulário que estiver aberto.

Use a grafia do Diário e da página oficial do deputado (al.rr.leg.br/deputados/...), não a de notícias.
Em 2026 isso deu "Angela Águida Portella" e "Eder Lourinho", sem acento no primeiro nome.

O número da emenda que o usuário informa pode não bater com a numeração do Diário (em 2026, a "Emenda
118" do programa 2026-00078 é do Eder no Transferegov, mas a nº 118 do Diário é de outro deputado).
Mostre a diferença uma vez e siga a decisão do usuário: o número costuma vir da secretaria.

**Programa existente:** se o usuário pedir para usar um programa que já existe, abra-o em Gerenciar
Programa. Se estiver "Disponibilizado" e tiver lápis, a edição só tem "Salvar" e grava direto no programa
público: confirme cada mudança com o usuário. Sem lápis, confira se o vínculo ativo é o da unidade dona
do programa (`transferegov/telas.md`); se for e mesmo assim faltar o lápis, pare e pergunte como seguir.

Mostre o resumo completo, marque o que você deduziu ou ainda está em dúvida, e peça ao usuário que
revise campo por campo. Espere o "ok". Esse "ok" aprova o conteúdo das inclusões e dos "Salvar
Rascunho" abaixo; o jeito de confirmar cada gravação segue o modo de confirmação de
`transferegov:transferegov` (parlamentar estadual é sempre item por item). O "ok" **não** cobre o
Disponibilizar: esse botão quem clica é sempre o usuário (passo 8).

## Passos

Antes de trocar de aba ou sair da tela do programa, clique "Salvar Rascunho" (ou "Salvar", no programa
disponibilizado) e espere o IN001 (`transferegov:transferegov`).

1. **Parlamentar.** ☰ > Gestão da Parceria > Parlamentar Estadual (ou a URL
   `/ep-atos-prep-web/atos-prep/parlamentar-estadual/consulta`) e pesquise pelo código e ano.
   - Se der AT001: clique "Incluir" e preencha Ano, Código, Tipo, Nome → "Salvar" → IN001.
2. **OSC.** Em Cadastro > Demais Instituições > Terceiro Setor, pesquise pelo CNPJ. Se não existir,
   **não cadastre a OSC** (`transferegov:cadastros`): avise o usuário, porque quem se cadastra é a
   própria OSC. Siga com o programa em rascunho e deixe o beneficiário para depois.
3. **Programa, aba Dados.** Menu ☰ > Programa > "Incluir".
   - Antes de clicar "Incluir", confira o vínculo à direita do breadcrumb: tem que ser a unidade
     repassadora dona do programa (ex. a SECULT).
   - Preencha os campos (ver `telas.md`). "Problema(s) a ser(em) resolvido(s)" é obrigatório.
   - "Salvar Rascunho" → IN001. **Anote o Código do Programa** (ex. `2026-00078`) e o id da URL
     (`/programa/edicao/<id>`).
4. **Aba Beneficiários e Contas.**
   - "Programa Destinado a Beneficiários de Emenda Parlamentar?" → **Sim**.
   - Categorias de Conta: "+", preencha e clique "Salvar".
   - Período "Beneficiário de Emenda Parlamentar": data início e data fim.
   - Beneficiários Parlamentares: "+".
     1. Código do Parlamentar + **lupa**.
     2. Código da Emenda.
     3. CNPJ + **lupa**. Tem que aparecer "Beneficiário: <CNPJ> - <razão social>".
     4. GND: preencha **só** o que a emenda tem. Deixe o outro **vazio**, nem "0,00".
     5. "Confirmar".
   - "Salvar Rascunho" → IN001.
5. **Requisitos** e **Configuração de Anexos**: cadastre o que foi combinado no passo 0 e salve.
6. **Anexos** do programa (ex. o checklist em PDF): use `transferegov:anexos-sei` se o arquivo estiver
   no SEI. Lembre que o anexo só grava com "Salvar Rascunho".
   - **Baixe cada anexo do processo SEI deste programa**, mesmo que já exista um arquivo igual no
     computador ou em outro processo (ex. o decreto, que se repete em todos). Pedido do usuário: o
     anexo tem que ser o documento deste processo, com o número SEI dele.
   - Dois anexos com o mesmo nome de arquivo dão **ER377**. Para trocar um anexo ainda não salvo,
     exclua a linha antes de incluir de novo.
   - Na tabela de Anexos, a **Descrição é um campo editável** dentro da linha. O texto da tela
     (`innerText`) não mostra o valor: leia com `inputValue()` do `input` da linha antes de concluir
     que a descrição ficou vazia. Se estiver errada, corrija no próprio campo, sem excluir.
   - A lixeira abre o modal **AT003** ("Confirmar Exclusão", Cancelar/Confirmar). Script que clica a
     lixeira sem tratar o modal trava; e um script parado com TaskStop pode ainda confirmar mais uma
     exclusão. Confira a lista depois.
7. **Conferência antes de disponibilizar.**
   - Categoria de Despesa casa com os GND? GND4 preenchido sem categoria de Investimento dá **ER148**.
   - O total dos beneficiários bate com o valor da emenda?
   - As datas do período estão certas?
   - Aba Dados com Público-Alvo, Resultado Esperado e Norma? Conta do tipo "Bancária" em Beneficiários e
     Contas? Sem isso o Disponibilizar falha depois do AT008 (ER013, ER001, ER098).
   - **O processo mudou desde a leitura?** Liste de novo os documentos mais novos do processo SEI
     (`sei_listar_documentos`, `ordem="desc"`) e procure a emenda na aba "MOVIMENTAÇÕES" da planilha
     BD do Drive (`sei.md`), que mostra processos de alteração abertos depois. Em 04/12/2026 o
     2026-00084 foi disponibilizado com o IDEHS um dia depois de a deputada pedir a troca para outra
     OSC (Ofício 18/2026, já no processo), e ninguém viu.
   - **Toda pendência aberta vai no topo da mensagem**, como bloqueio, com a pergunta exata, e não
     numa nota no fim das instruções. Uma pergunta feita antes e não respondida continua aberta:
     repita antes do Disponibilizar. Em 2026 o aviso de prazo de empenho vencido foi rebaixado a nota
     e o usuário só soube depois de disponibilizar.

   Mostre ao usuário um resumo do programa (ou um `browser_take_screenshot` de cada aba) e peça que
   revise antes do passo 8.
8. **Disponibilizar: quem clica é o usuário, nunca você.** Nem com "ok", "pode disponibilizar" ou
   "clica aí": o Disponibilizar publica o programa e não tem volta (AT008). Não clique o botão nem o
   "Sim" do AT008, e não faça isso por `browser_evaluate` ou JS.
   - Deixe o programa salvo e aberto na edição, avise que está pronto e peça ao usuário que clique
     "Disponibilizar" e, no AT008, "Sim".
   - Se ele pedir que você clique, explique que essa ação é só dele e mantenha o pedido.
   - Espere ele dizer que clicou. O sucesso é "(IN001) Disponibilização realizado(a) com sucesso!".
   - Se der erro (ER148, ER001, ER013, ER098), corrija o dado com o usuário, salve o rascunho e peça
     de novo que ele clique.
9. **Verifique** depois que o usuário disponibilizou. Em Gerenciar Programa, pesquise o código e confira a Situação "Disponibilizado".
   - Se o período começa hoje, a tag tem que ser "Recebendo".
   - Se começa no futuro, o esperado é a tag de recebimento não iniciado. Esse caso não foi visto:
     confira e relate o que aparecer.

   Abra o Detalhamento (olho) para conferir.

## Trocar o parlamentar de uma emenda

Se só o nome do parlamentar está errado, edite o nome em Parlamentar Estadual; a edição é aceita mesmo
com emenda ligada e a linha do programa passa a mostrar o nome novo. As propostas que usam a emenda também
mostram o nome novo (Distribuição dos Recursos e Dados Bancários), até as rejeitadas. Código, Ano, Tipo e UF não se
editam (`transferegov/telas.md`), então um parlamentar com código errado precisa ser trocado no programa.
Testado no treinamento 2.39.2 com o programa em rascunho e também disponibilizado e recebendo propostas:

1. Cadastre o parlamentar certo (passo 1).
2. No programa, aba Beneficiários e Contas, inclua o beneficiário com o parlamentar certo e o mesmo
   número de emenda. No rascunho, clique "Salvar Rascunho"; no disponibilizado, dá para fazer este passo e
   o próximo e clicar "Salvar" uma vez só.
3. Clique na lixeira da linha do parlamentar errado, selecionando pela linha e não por uma referência
   antiga, porque a tabela pode mudar de ordem depois do salvamento. Confira no AT002 se a emenda citada é
   a errada, clique "Sim" e depois "Salvar Rascunho". Antes desse salvamento a exclusão não foi gravada.
4. Recarregue o programa e confira as linhas e o total.

O parlamentar errado continua cadastrado, porque não existe excluir parlamentar. Quando nenhum programa
usa mais o código errado, o registro dele pode receber o nome do dono real daquele código (edição do
Nome); antes disso, renomear muda o nome mostrado no programa. No programa disponibilizado, o "Salvar"
grava direto no programa público, então confirme a troca com o usuário antes.

**Com proposta, a troca não dá.** Basta existir uma proposta no programa, mesmo em rascunho, para a
linha da emenda perder a lixeira; o "Editar" da linha só muda os valores de GND. O "Adicionar"
continua ativo, então a linha do parlamentar certo entra, mas a do errado não sai. Testado no
treinamento 2.39.2 com a proposta em rascunho, enviada, em análise e aprovada. A proposta não tem
"Excluir" (nem para o recebedor, nem para o repassador), e estornar a análise e o envio até "Em
Elaboração" não devolve a lixeira. Antes de trocar, confira se o programa já tem proposta
(`transferegov/telas.md`, edição do programa disponibilizado). Se tiver, pare e pergunte.

**Qualquer proposta ativa trava o programa inteiro.** Um rascunho novo também conta, e a trava vale
para todas as linhas de emenda, inclusive as que a proposta não usa.

**A rejeição devolve a lixeira, mas a emenda usada não sai.** Com todas as propostas do programa
rejeitadas, a lixeira volta às linhas de emenda. Só que excluir a linha de uma emenda que alguma
proposta usou, mesmo rejeitada, não grava: o "Salvar" do rodapé recebe HTTP 500 do servidor
(`PUT /ep/api/atos-prep/programa/<id>`), a tela não mostra mensagem nenhuma e a linha volta ao
recarregar. Uma emenda que nenhuma proposta usou sai normalmente (IN001) e pode voltar depois com o
mesmo código. Testado no treinamento 3.1.0, duas vezes, com uma linha de controle. Para o parlamentar
errado, isso quer dizer: se uma proposta já usou a emenda dele, rejeitar a proposta **não** resolve
a troca. Depois de cada exclusão, espere o IN001 e recarregue a aba para ver se a linha saiu de fato.

O sistema não conta propostas nas situações "Rejeitada" e "Inativa" (a regra aparece no texto do
ER112). Por isso uma proposta nova depois da rejeição recebe de volta o saldo inteiro da emenda, e aí
o estorno da rejeição antiga dá ER093 (a soma passaria do valor da emenda). Rejeitar é decisão do
analista, com parecer: não sugira rejeitar só para destravar o programa.

**Valor da emenda com proposta.** O "Editar" da linha aceita aumentar o GND e também reduzir, desde
que o valor novo não fique abaixo do que as propostas usam daquela emenda. Abaixo disso, o
"Confirmar" do modal dá ER112. Uma emenda que nenhuma proposta usa aceita qualquer valor. Zerar os
dois GND dá ER209. Com só propostas rejeitadas na emenda, o valor desce até R$ 0,01, mas aí o estorno
da rejeição dá ER093.

## Ao terminar: revise e mostre o que entrou e o que não entrou

O cadastro só acaba depois desta revisão, mesmo com o IN001 do Disponibilizar na tela. Faça também
quando parar antes do Disponibilizar (sessão caiu, usuário pediu para parar, erro sem saída).

1. **Releia o que foi gravado.** Recarregue o programa (Gerenciar Programa > lápis ou olho) e leia de
   novo cada aba: Dados, Beneficiários e Contas, Requisitos, Configuração de Anexos, Anexos. Leia da
   tela, não da memória do que você digitou: um campo que não salvou só aparece vazio depois do
   recarregamento.
2. **Compare com o resumo aprovado no passo 0**, campo por campo.
3. **Mostre o resultado ao usuário**, começando pelo código e nome do programa, situação final (e a tag
   de recebimento) e período de propostas. O que entrou vai nas tabelas de "Fontes, campo a campo"
   (abaixo), sempre com a coluna Fonte, sem esperar o usuário pedir. Depois, três grupos:
   - **Entrou:** campo e valor gravado.
   - **Não entrou ou ficou diferente:** campo, valor esperado, o que a tela mostra e o motivo, se
     souber (ex. AT018 de mandato da OSC, anexo que faltou, campo que não salvou).
   - **Pendente com o usuário:** dúvidas sem resposta e decisões adiadas.
4. **Peça ao usuário que revise** o programa na tela (ou nos `browser_take_screenshot` de cada aba) e
   diga se está certo. Não corrija uma divergência sem perguntar: no programa disponibilizado o
   "Salvar" grava direto no programa público.
5. **Atualize o registro pessoal** (`~/.local/share/transferegov-skills/padroes/<UF>/<órgão>.md`,
   ou `geral.md` se vale para o estado todo) com o que o usuário corrigiu ou confirmou neste
   programa. Só leve para a skill o que vale para qualquer
   usuário (critério em `padroes.md`).

### Fontes, campo a campo

Use este formato, que o usuário aprovou, **toda vez** que mostrar os dados de um programa: no resumo
do passo 0, no relatório do fim e quando ele pedir as fontes. Não troque por uma lista solta de
"Como conferir" nem por uma tabela à parte de processos com apelidos: em 14/12/2026 o usuário achou
esse formato "incompleto" e pediu o de antes.

1. **Na primeira linha, o programa e o processo principal:** código, id, nome, situação e o número
   do processo SEI de onde vêm os dados.
2. **Uma tabela por aba, na ordem da tela:** Dados, Beneficiários e Contas, Plano de Trabalho,
   Requisitos, Configuração de Anexos. Colunas: `# | Campo | Valor | Fonte`, em todas as abas,
   inclusive nas copiadas de outro programa. **Nenhum campo gravado fica sem linha nem sem Fonte**:
   Valor Global, Origem de Recurso, Categoria, Norma, UG, conta, período, os campos do Plano de
   Trabalho e cada requisito ou tipo de anexo também. Antes de mandar, compare as linhas com os
   campos preenchidos no `GET /ep/api/atos-prep/programa/<id>` e acrescente o que faltar. Em
   14/12/2026 o usuário cobrou o Valor Global sem fonte: "não é pra faltar fonte".
3. **Todo documento do SEI leva o número SEI entre parênteses**, mais a página e o trecho quando
   ajudar. Exemplo: `Ofício 528 (25419175), p. 1, "Meta:"`. O usuário cola o número na barra de
   pesquisa do SEI. Documento que está **em outro processo** leva também o número desse processo
   (ex. `Ofício 473 (24863929, processo 17302.001103/2026.32), p. 1, "Meta Atual"`).
4. **Diga de onde vem o que não é do SEI:** "Cópia do 2026-000NN" (outro programa no Transferegov),
   a planilha e a linha, um pedido do usuário na conversa, "Automático".
5. **Marque com ⚠️ o texto escrito por você** (resumo ou dedução sem frase igual no documento) e
   explique a partir de qual trecho.
6. **Anexos numa tabela própria:** `Descrição | Arquivo`, com o número SEI no nome do arquivo e o
   processo quando o documento vem de outro (emprestado).
7. **Antes das tabelas**, uma frase explicando o que quer dizer "Cópia do ...". **Depois delas**, um
   "Como conferir" com os números SEI para pesquisar e as linhas ⚠️ a reler.

## Erros comuns

| Sintoma | Causa e correção |
|---|---|
| ER039 ao pesquisar o CNPJ | OSC fora da Esteira. **Não cadastre:** avise o usuário, porque a própria OSC faz o Autocadastro (`transferegov:cadastros`). Salve o rascunho sem o beneficiário e inclua depois. |
| ER148 quando o usuário disponibiliza | GND4 informado sem categoria de Investimento. Edite o beneficiário e deixe GND4 vazio, ou marque a categoria de Investimento; depois peça ao usuário que clique Disponibilizar de novo. |
| Lupa do parlamentar não acha nada | Parlamentar não cadastrado, ou ano/código diferente. Volte ao passo 1. |
| "Confirmar" do beneficiário desabilitado | Faltou clicar numa das lupas (parlamentar ou CNPJ). |
| AT002 cita outra emenda | A tabela mudou de ordem depois do "Salvar Rascunho". Clique "Não" e use a lixeira pela linha (seletor com o código da emenda). |
| Linha da emenda sem lixeira | O programa já tem proposta, em qualquer situação. A troca de parlamentar não é possível pela tela: pare e pergunte. |
| Programa disponibilizado sem lápis | O vínculo ativo não é a unidade dona do programa. Troque pelo avatar e pesquise de novo. Se continuar sem lápis, pare e pergunte. |
| Sessão caiu no meio | Novo login (usuário). Abra o programa pelo código em Gerenciar Programa (lápis). Não crie outro. |
| Programa duplicado | Antes de "Incluir", pesquise em Gerenciar Programa pelo nome ou pela emenda. |
