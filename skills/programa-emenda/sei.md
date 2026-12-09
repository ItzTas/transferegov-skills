# Tirar os dados do programa do processo SEI da emenda

Referência para o Passo 0 da `SKILL.md`. Leia o processo com o MCP do SEI (`sei_arvore_processo`,
`sei_ler_documento`). Tudo aqui foi visto em RR, emendas da LOA 2026, em 03/12/2026.

## Achar o processo

- A planilha de estimativa da SECONV ("Estimativa de emendas impositivas em processo de formalização")
  traz emenda, parlamentar, concedente, OSC, valor, instrumento, **processo SEI** e ação. O número do
  processo pode estar errado: o da IVC (37101.001291/2026.72) não existia, e o processo real era o da
  SECULT, achado pela especificação ("INSTITUTO IVC").
- A planilha de controle da SECONV ("PLANILHA SELC-SECONV 005", anexada no SEI, uma aba por ano) tem
  uma linha por destino de cada emenda, com autor, órgão, objeto, valor, processo e situação. É nela que
  aparece como uma emenda foi **dividida** (a 42 de 2026 tem quatro linhas, uma por OSC, que somam o
  valor da LOA).
- Duas planilhas do Google Drive, compartilhadas com o usuário, cobrem todas as emendas do ano. Leia
  com o MCP do Google Drive: `search_files` pelo título, depois `download_file_content` com
  `exportMimeType` de xlsx e `openpyxl` (as abas são grandes demais para `read_file_content`).
  - **"CONTROLE EMENDAS PARLAMENTARES - LOA 2026"** (cabeçalho da SEPLAN, Coordenadoria Geral de
    Orçamento Público). Aba "MAPA GERAL DAS EMENDAS - LOA 20…", cabeçalho na linha 9: nº da emenda,
    tipo (EII, ECI, ECNI), autor, valor, UO de origem e de destino, funcional programática, natureza,
    meta, "SEI / FIPLAN" e valores empenhado, liquidado e pago. Emenda remanejada tem **duas linhas**:
    a de origem zerada e a de destino com o valor. A aba "CÁLC. EMENDAS INDIVIDUAIS - LOA" numera os
    parlamentares; em 2026 o número bateu com o Código do Parlamentar do Transferegov nos dois casos
    conferidos (21 Rarison Barbosa, 4 Catarina Guerra).
  - **"BD EMENDA PARLAMENTAR CONSOLIDADO (2023, 2024, 2025, 2026)"**. Abas "EMENDAS" (emenda no formato
    `2026.114`, autoria, indicação, valor), "PROCESSOS E AGÊNCIAS" (processo SEI original),
    "EMPENHOS" (nº do empenho, cujo prefixo é a UO que executa, ex. `20601.0001.26.03999-4`) e
    "MOVIMENTAÇÕES" (cada versão da emenda, com o processo SEI e a data da alteração).
  - Servem para conferir autor, tipo, valor, UO e processo, e para achar o processo de remanejamento.
    Não substituem o SEI. No Reflorescer (2026), as duas deram à emenda 193 a meta "Reforço nos
    recursos do Termo de Fomento n° 037/2025", que no Ofício 74/2026/SESAU/CGPLAN/DO (SEI 22435736,
    processo 20101.032877/2026.86) é só da emenda 358. A meta da 193 nesse ofício é "Execução do
    Projeto Saúde no Lar", a mesma do Ofício 190/2026 da Comissão. Quando a planilha diverge, confira
    no ofício de remanejamento da secretaria (o processo citado na coluna "SEI / FIPLAN" ou em
    "MOVIMENTAÇÕES"). Nenhuma das duas registra o apoiador de emenda coletiva.
- No MCP, o protocolo pode ir com ponto ou hífen antes do dígito (`37101.000528/2026.06` ou `-06`).
  `sei_pesquisar_processos` faz busca no texto e traz muito ruído; prefira o número.

## Qual documento dá cada campo

| Campo do programa | Documento | Observação |
|---|---|---|
| Autor (código do parlamentar), nº da emenda, ação, valor | **QDD** / espelho da emenda | É a página da LOA no DOE nº 5104 (11/02/2026), com o formulário da emenda. Mesmo texto do Diário da ALE. |
| GND | Natureza da despesa no QDD | 3.3.x.x = custeio = GND3; 4.4.x.x = investimento = GND4. |
| Objetivo do Programa | "META" do espelho | O usuário prefere copiar o espelho, não o plano de trabalho. |
| Problema(s) a ser(em) resolvido(s) | "Justificativa" do espelho | Idem. |
| Se houve remanejamento | **Ofício do deputado** pedindo o remanejamento | Vale mais que o espelho: use a "Meta nova" e a "Justificativa nova" e o valor novo. Só o autor assina esse pedido, então o ofício também prova a autoria. |
| Confirmação de valor, natureza e autor | Declaração de Disponibilidade Orçamentária (DDO) | Assinada pelo secretário da pasta. |
| CNPJ e razão social | **Cartão CNPJ** do processo | Não copie o CNPJ de planilha nem de texto lido de PDF. |
| Público-Alvo | Texto genérico, na abrangência do objeto | Ação que atende o estado todo: "População do Estado de Roraima." (programas da SESAU). Evento ou projeto num município só: a população desse município, ex. "População do município de Rorainópolis." (2026-00092). Tire a abrangência da Meta do espelho/ofício e do plano de trabalho. |
| Resultados Esperados | Texto genérico | O usuário pediu algo **genérico**, sem nome de evento. Ex.: "Ampliação do acesso da população do Estado de Roraima à cultura e fortalecimento da produção e da difusão cultural no Estado." Monte com palavras do espelho e do nome da ação. |
| Tipo de Instrumento, normativo, categoria de despesa | Plano de trabalho aprovado ou Justificativa de Inexigibilidade | Ex.: "Termo de Fomento", "exclusivamente custeio", "custeio de serviços de terceiros". |
| Requisitos | "Checklist Fomento" anexado no processo | Ver "Requisitos" abaixo. |
| Anexo "Emenda N" do programa | Sem remanejamento: o **QDD (espelho)**. Com remanejamento: o **ofício do deputado** | O ofício traz número, autor, UO, funcional, natureza, fonte, valor, Meta e Justificativa novas, além do bloco cancelado; o espelho mostraria o destino antigo. Anexo opcional: programas de outros órgãos só anexam o checklist (varredura de 07/12/2026). |

Se o usuário quiser textos mais completos, use o **plano de trabalho aprovado mais recente** (o
processo pode ter várias versões; vale a última aprovada pela secretaria, não a primeira enviada pela
OSC). Documentos sem assinatura (nota técnica, justificativa em minuta) não valem como fonte.

Ao mostrar o programa preenchido, dê para **cada campo** a origem, com o que o usuário precisa para
abrir e conferir:

| Origem | O que informar |
|---|---|
| SEI | Número do processo, tipo e nome do documento (como aparece na árvore), número SEI do documento e a posição dele na árvore (o MCP não informa a pasta; a posição na lista de `sei_arvore_processo` ajuda a achar) |
| Planilha ou outro arquivo do usuário | Caminho do arquivo, aba e linha/coluna (ex. mapeamento BB Ágil: arquivo, linha da ação 2179). Planilha do Drive: título, aba e linha |
| Outro programa no Transferegov | Código do programa (ex. 2026-00084) e aba onde está o valor |
| Registro de padrões ou skill | Caminho do arquivo e a linha (data · programa · campo) |
| Site ou publicação (MTO, DOE, Diário da ALE) | URL ou edição e a página |
| Decisão do usuário nesta conversa | "Você pediu" e o que foi dito |
| Texto montado pelo agente | "Montagem minha", e a partir de quê |

Nunca deixe um campo sem origem.

**Diga também o porquê de cada escolha que não é cópia literal.** Origem diz de onde veio o texto;
o porquê diz por que esse valor e não outro. Exemplos:

- Público-Alvo "População do Estado de Roraima.": "o plano de trabalho (SEI n, seção Local de
  Execução) diz que o projeto atende o estado todo". Para "População do município de Caracaraí.",
  cite o trecho que restringe a Caracaraí.
- Valor copiado de outro programa: diga por que aquele programa serve de modelo (mesma ação, mesmo
  órgão) e se você conferiu que o caso atual é igual.

Copiar de outro programa **não prova abrangência**: o 2026-00084 dizer "Estado de Roraima" não
prova que o projeto novo atende o estado todo. Confira no ofício e no plano de trabalho do caso
atual. Se as fontes divergem (ex. ofício genérico, plano só em Boa Vista), mostre as duas e pergunte.

## Código orçamentário (campo Unidade Gestora)

O código que vale é o da **unidade que executa a emenda**, e ela pode não ser a secretaria. Em 2026,
a emenda 1 da SESAU sai da UO **20601 – Fundo Estadual de Saúde**, não da 20101 (SESAU).

Onde achar, do mais direto ao menos direto:

1. **Pedido de empenho (PED)** da emenda, ou de outra emenda do mesmo órgão e tipo. Traz "Unidade
   Orçamentária: 20601 - Fundo Estadual de Saúde", "Unidade Gestora: 0001 - FUNDES - UG Executora" e a
   dotação completa (`20601.0001.10.301.078.2179...`). Fica no processo de empenho (`20101.xxxxxx`),
   que se acha com `sei_pesquisar_processos` pelo nome da OSC ou pelo número da emenda.
2. **QDD/espelho** e **DDO**: mostram a UO da dotação (ex. "UO 20.601").
3. **Manual Técnico do Orçamento (MTO) da SEPLAN** (`seplan.rr.gov.br/wp-content/uploads/<ano>/08/MTO-<ano>.pdf`):
   o Anexo III lista as UOs e o Anexo IV as UGs (4 dígitos: `0000` UG Orçamentária, `0001` UG
   Executora). Baixe com `curl` e procure com `pdftotext` + `grep`. Serve para traduzir o código em nome,
   não para saber de qual UO sai a emenda.

| Órgão | UO da secretaria | UO de fundo | UG executora |
|---|---|---|---|
| SESAU | 20101 Secretaria de Estado da Saúde | 20601 Fundo Estadual de Saúde (FUNSESAU/FUNDES) | 0001 |
| SECULT | 34101 Secretaria de Estado da Cultura e Turismo | — | 0001 |

Fonte da tabela: MTO 2025, Anexos III e IV. A 20601/0001 foi confirmada num PED de novembro de 2026.

Emenda paga pelo fundo pode ter como repassador a secretaria ou o **próprio fundo**: em produção, o
FUNDES tem vínculo próprio e cria programa (rascunho 2026-00097). Qual dos dois usar é decisão do órgão,
então pergunte. Com a secretaria como repassadora, o fundo só aparece no código da Unidade Gestora.
Detalhes em `transferegov/fundos.md`.

No programa 2026-00084 (emenda 1, SESAU) o usuário pôs **`20101`** (UO da secretaria) no campo
Unidade Gestora, e o campo aceitou só os 5 dígitos. Não está registrado o que foi posto nos programas
2026-00078 a 00080. Confirme com o usuário qual código usar (o da unidade executora ou o da
secretaria).

## Armadilhas

- **Erro de leitura do PDF escaneado** (o texto vem por OCR). Vistos em 2026: `000I` no lugar de
  `0001`, `n'` e `n"` no lugar de `nº`, `$ 5n` no lugar de `§ 5º`, `art.13` no lugar de `art. 113`.
  Revise todo texto copiado de PDF antes de colar, sobretudo CNPJ e números.
- **CNPJ errado em planilha:** a planilha de controle da SECONV tinha o CNPJ da SATUAL como
  `05.747.241/0001-22` e `05.747.24/0001-22`; o certo, do cartão, é `05.747.024/0001-22`.
- **Erro no próprio SEI:** a Justificativa de Inexigibilidade da emenda 3 da SESAU dizia "Emenda nº 1".
  Confira número, valor e OSC entre os documentos e avise o usuário da divergência.
- **`sei_ler_documento`:** use o **número SEI** do documento (`protocoloFormatado` da árvore). Com o id
  interno ele pode abrir outro documento ou dizer "não encontrado". Documento de poucos dias pode ainda
  não estar indexado e não abrir.
- **"Processo não encontrado" para processo que existe:** em 04/12/2026, `sei_consultar_processo` e
  `sei_arvore_processo` deram esse erro pelo número para 37101.000316/2026.11 (Reflorescer) e
  37101.000398/2026.01 (Conecta Gente), com ponto, hífen ou só dígitos, enquanto outros processos abriam
  normalmente. Os dois abriram pelo **IdProcedimento** (`sei_arvore_processo("24136040")`). Para achar o
  id: `sei_pesquisar_processos` pela especificação (nome da OSC, "Emenda nº 38/2026") ou o link de um
  documento de outro processo que cite este. Não conclua que o número da planilha está errado antes de
  tentar o id. Receita que funcionou para 20101.032877/2026.86: `sei_pesquisar_processos(palavras_chave=
  "<número do processo>")` traz documentos de **outros** processos que citam o número; abra um deles
  com `sei_ler_documento` e o link do número tem `id_protocolo=<id>` (aqui, a Justificativa SEI
  22343852 deu `24315012`); depois `sei_listar_documentos(protocolo_formatado="<id>")`.
- **Árvore grande:** processos com 80+ documentos estouram o limite de saída. O resultado vai para um
  arquivo; extraia com `jq` só número SEI, tipo, nome, unidade e se está assinado. A árvore do
  Reflorescer voltou com exatamente 200 documentos, e o teto se confirmou: o processo tinha 209, e os 9
  que faltavam eram os mais novos (plano de trabalho readequado, certidão de viabilidade, autorização
  do Governador). Se der 200, rode `sei_listar_documentos(protocolo_formatado=<IdProcedimento>,
  ordem="desc")`: o campo `total` diz quantos existem, e a lista começa pelos mais novos.
  Anexo PDF não abre com `sei_ler_documento` ("deve-se chamar o serviço correspondente"): baixe com
  `sei_baixar_anexo` e leia com `pdftotext`.

## Um programa por projeto

O que define o programa é a **parceria** (projeto, plano de trabalho, processo e conta próprios), não o
número da emenda:

- **Uma emenda, dois destinos** (ex.: a 42 de 2026, SATUAL e Associação de Bandas e Fanfarras): dois
  programas, cada um com o Objetivo e o Problema do seu projeto.
- **Duas emendas, um destino** (ex.: IVC, emendas 118 e 194, um projeto só): um programa com duas linhas
  de beneficiário parlamentar, e o Valor Global é a soma.

O sistema aceita os dois arranjos; é decisão do usuário. Proponha este padrão e pergunte.

Nem toda emenda do processo vira linha de programa. Em RR, 2026, o usuário tirou:

- **Emenda que entrou como termo aditivo** de uma parceria já formalizada por outra emenda (a 38 virou
  1º Termo Aditivo do Termo de Fomento 14/2026, que era da 40): ela não ganha programa.
- **Emenda não impositiva** (não obrigatória): ficou fora por causa do bloqueio orçamentário do ano (a 358
  estava no plano de trabalho do Reflorescer, mas saiu, e o Valor Global ficou menor que o do plano).

Por isso, confira o tipo de cada emenda (individual impositiva, coletiva impositiva ou coletiva não
impositiva) no ofício ou no QDD, e procure "termo aditivo" no processo.

## Requisitos a partir do checklist

O "Checklist Fomento" (Decreto 40.317-E/2026) tem 19 itens com Especificação e Dispositivo Legal (as
colunas "Entregue Sim/Não" são da análise, não do programa). O padrão do usuário em 2026:

- uma linha por item, no formato `01 - <especificação> | Dispositivo legal: <dispositivo>`;
- tudo no bloco **Condicionantes para Recepção de Recursos**; Habilitação e Regularidade vazias;
- **Cláusula Suspensiva: pergunte.** No 2026-00079 (SECULT) o usuário pediu marcada em todas; no
  2026-00080 (SESAU), no mesmo dia, pediu desmarcada em todas. Em 07/12/2026 o Detalhamento do 00079
  mostrava "Não" em todas as 19, então confira na tela antes de copiar um programa antigo;
- **armadilha da tela:** o checkbox do cabeçalho da coluna "Cláusula Suspensiva" (marcar todos) vem
  marcado, e cada item incluído entra com a cláusula marcada mesmo com o checkbox da linha de inclusão
  vazio. Para deixar todas desmarcadas, desmarque o do cabeçalho depois de incluir e salve (2026-00092);
- itens com mais de 300 caracteres resumidos (limite do campo, ver `transferegov/telas.md`), mantendo o
  dispositivo legal.

O PDF do checklist é escaneado: renderize as páginas (`pdftoppm`) e leia as imagens.
