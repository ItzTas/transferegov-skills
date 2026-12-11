# Telas da Esteira de Parcerias

Domínio: `https://parcerias.transferegov.sistema.gov.br` (treinamento:
`https://tre-siconv.estaleiro.serpro.gov.br`, mesmos caminhos). Rótulos exatos como aparecem na versão
2.39.2 (dezembro de 2026). Fontes: gravação de uma sessão real de cadastro e exploração do ambiente de
treinamento. Quando algo não foi visto, está marcado como **não visto**. Nesse caso, use
`browser_snapshot` e não presuma.

Layout comum: ☰ abre o menu lateral; avatar (canto superior direito) troca o vínculo; à direita do
breadcrumb ficam o relógio da sessão e a unidade ativa; rodapé fixo com "Voltar" à esquerda e os botões
de ação à direita.

## Índice

1. [Home](#home)
2. [Gerenciar Programa](#gerenciar-programa)
3. [Programa: aba Dados](#programa-aba-dados)
4. [Programa: aba Beneficiários e Contas](#programa-aba-beneficiarios-e-contas)
5. [Programa: abas Plano de Trabalho, Requisitos, Configuração de Anexos](#programa-demais-abas)
6. [Detalhamento do Programa](#detalhamento-do-programa) e [Parceria](#parceria-consulta-e-detalhamento)
7. [Parlamentar Estadual](#parlamentar-estadual)
8. [Terceiro Setor (OSC)](#terceiro-setor-osc)
9. [Ente Estadual e usuários](#ente-estadual-e-usuarios)
10. [Modal Anexo e limites de arquivo](#modal-anexo-e-limites-de-arquivo)

## Home

- `/ep-atos-prep-web/home`. Título "Gestão de Parcerias", subtítulo "Atos Preparatórios".
- Logado: cartão com a unidade, "Você esta logado com este vínculo." e "Seus Vínculos".
- Deslogado: botão "Entrar com gov.br". O login do gov.br oferece CPF + senha, banco, QR code e
  certificado digital, e pode pedir verificação em duas etapas.

## Gerenciar Programa

- `/ep-atos-prep-web/atos-prep/programa/consulta` (menu ☰ > Programa). Botão "Incluir".
- Filtros (todos opcionais): Código do Programa (`0000-00000`), Ente Repassador/Concedente (busca + lupa),
  Ano, Situação, Nome do Programa, Tipo de Instrumento, Parceria/Normativo, Categoria de Despesa,
  Proposta Recebida em Sistema Externo?, Tags ("Recebimento de Propostas Não Iniciado" / "Recebendo
  Propostas"). Botões "Limpar", "Pesquisar".
- Tabela: Código do Programa (+ tag "Recebendo", "Não Iniciado", "Encerrado", "Integração"), Nome do Programa, Ente
  Repassador / Concedente, Situação ("Em Elaboração", "Disponibilizado"), Ações (lápis = editar; olho =
  detalhamento). O lápis continua no programa "Disponibilizado" quando o vínculo ativo é a unidade dona
  do programa (treinamento 2.39.2). Em produção, com o vínculo "ESTADO DE RORAIMA - G E R", um programa
  da SECULT só mostrou o olho, embora o perfil tivesse `PROGRAMA_ATOS_EDITAR`. Em 03/12/2026 o usuário
  ganhou um vínculo com a própria SECULT (perfil Gestor Repassador - Atos Preparatórios - Nível 1) e,
  nele, o mesmo programa mostrou o lápis, e a aba Beneficiários e Contas mostrou o "+" e a lixeira.
  Sem lápis, confira o vínculo ativo antes de concluir que o programa não se edita.

## Programa: aba Dados

- Inclusão: `/atos-prep/programa/edicao`. Depois de salvar: `/atos-prep/programa/edicao/<id>`.
- Na edição há cabeçalho com Programa (código - nome), Repassador/Concedente, Situação e o período de
  "Beneficiário Parlamentar".
- Abas: Dados | Beneficiários e Contas | Plano de Trabalho | Requisitos | Configuração de Anexos.

| Campo | Tipo | Observação |
|---|---|---|
| Código do Programa | leitura | Gerado ao salvar (ex. `2026-00078`). |
| Ente Superior / Ente Repassador/Concedente | leitura | Vêm do vínculo ativo. |
| Nome Fantasia do Programa | texto | Ex. visto: "2425 FOMENTO À DIFUSÃO CULTURAL - Emenda 118". |
| Ano | texto | Pré-preenchido com o ano corrente. |
| Tipo de Instrumento | select pesquisável | Só os tipos que o ente do vínculo tem parametrizados (ver abaixo). No treinamento: RR tem Convênio, Termo de Fomento e Transferências Especiais; AC tem seis. |
| Parceria/Normativo | select | Fica travado até escolher o Tipo de Instrumento. Ex.: "Termo de Fomento / Decreto Estadual nº 40.317-E, de 24 de março de 2026". Preenche "Categoria" sozinho ("Transferências Discricionárias Voluntárias"). |
| Categoria de Despesa | checkboxes | Custeio: Materiais, Serviços, Serviços de Reforma. Investimento: Equipamentos, Obra, Serviços de Engenharia. **Precisa casar com os GND dos beneficiários** (ver ER148). |
| Origem de Recurso | select com checkbox | "Repasse", "Terceiros - Nacional", "Terceiros - Internacional". |
| Valor Global do Programa (Opcional) | número | |
| Norma | busca + lupa + "+" | Mínimo 3 caracteres. Sem resultado mostra "Não encontrado". A norma associada aparece abaixo, com lixeira. Na sessão de referência foi associada "BENEFICIÁRIO ESPECÍFICO EMENDA PARLAMENTAR"; o clique exato **não foi visto** (provavelmente o "+"). |
| Unidade Gestora (Opcional) | texto + "+" | Código orçamentário da unidade que executa a emenda. Como achar: `programa-emenda/sei.md`, "Código orçamentário". |
| "O recebimento de propostas será realizado em sistema externo?" | radio | Padrão Não. Com Sim, exige o Link do Sistema Externo. |
| Objetivo do Programa | textarea (5000) | |
| Problema(s) a ser(em) resolvido(s) | textarea (5000) | **Obrigatório.** |
| Público-Alvo | toggle + textarea | Ex.: "População do Estado de Roraima". |
| Resultados Esperados | toggle + textarea | |
| Indicadores do Programa (Opcional) | tabela + "+" | |
| Tipo de Projeto (Opcional) | radio | "É um Projeto Estruturante e/ou Calamidade?" padrão Não. |
| Anexos (Opcional) | tabela + "+" | Abre o [modal Anexo](#modal-anexo-e-limites-de-arquivo). |

Botões: na inclusão, "Salvar Rascunho"; na edição, "Salvar Rascunho" e "Disponibilizar".

### Tipo de Instrumento e Parceria/Normativo travados

A tela trava cada um desses dois selects em dois casos (regra lida no código da tela e conferida no
treinamento 3.1.0, nos cinco vínculos estaduais da conta de teste):

1. **A lista de opções veio vazia.** Os tipos vêm de
   `GET /ep/api/atos-prep/cadastros/tipos-instrumento?idUnidade=<ente do vínculo>`, e as parcerias de
   `.../parametrizacao-esteira/listar?idTipoInstrumento=<tipo>&idUnidade=<ente>`. As duas listas saem
   da **parametrização da parceria**: cada par tipo + normativo é ativado para entes específicos
   (`todasUnidadesHabilitadas`, com a opção de estender aos subordinados ou vinculados). No treinamento,
   cada parametrização habilitava só o ente principal do estado (ex. "ESTADO DE RORAIMA - G E R"), sem
   os subordinados, exceto a de Transferência Especial do RN. Então:
   - Parceria/Normativo fica travado até escolher o Tipo de Instrumento. É o normal, não é erro. Trocar
     o tipo limpa a parceria.
   - Num vínculo cujo ente não está habilitado em nenhuma parametrização (por exemplo, uma secretaria
     quando a parametrização só cobre o governo do estado), o Tipo de Instrumento vem vazio e travado.
     Esse caso **não foi reproduzido**: a conta de teste só tinha vínculos de governo do estado.
   - Quem cadastra a parametrização é um **Administrador da plataforma** (papel próprio, listado em
     Módulo Administrativo > "Gerenciar Administradores"; permissões `PARAMETRIZACAO_ESTEIRA_*`), em
     Administrativo > "Gerenciar Parametrização da Parceria"
     (`/ep-cadastro-web/administrativo/parametrizacao-esteira`). Nenhum perfil de órgão de
     `perfis.md` tem essas permissões, e a conta de repassador do treinamento não vê o item. Se faltar
     opção, o caminho é pedir ao administrador que habilite o ente; a tela do programa não resolve.
   - A tela de parametrização (lida no código, **não vista**): consulta com filtros Tipo de
     Instrumento, Normativo, Repassador/Concedente e Situação, e ações Ativar, Inativar e Remover. Na
     edição: Tipo de Instrumento, Normativo, Parceria, Categoria, Esfera, "Habilitar para todos os
     Repassadores/Concedentes?" e a tabela "Repassadores/Concedentes Habilitados", com "Adicionar"
     (escolhe o ente) e, por linha, "Habilitado Subordinados?" e "Habilitado Vinculados?". Há também
     subprocessos (ex. Programa) com parâmetros como "Permite Contrapartida?".
   - O pedido ao administrador tem três formas: adicionar a unidade (ex. a secretaria) na lista de
     habilitados da parametrização certa; marcar "Habilitado Subordinados?" na linha do governo do
     estado, o que libera todas as unidades abaixo dele; ou marcar "Habilitar para todos". Diga qual
     parametrização (ex. "Termo de Fomento / Decreto Estadual nº 40.317-E") e qual unidade.
     **Mande o CNPJ da unidade já no primeiro pedido**, junto com o nome: os administradores sempre
     pedem o CNPJ antes de mexer na parametrização. Em 07/12/2026, no pedido de Convênio para a SESAU,
     a primeira resposta do administrador foi só "cnpj". Exemplo de pedido: "Poderia adicionar na
     parametrização da SESAU (CNPJ 84.013.408/0001-98) o tipo de instrumento Convênio?"
2. **O servidor proíbe editar.** O programa vem com `permissoesEdicaoCampo`. Num programa
   **Disponibilizado**, `tipoInstrumento` e `parametrizacaoEsteira` vêm com `permitirEditar:false`
   (chave `DISP_SEM_PROPOSTA`), **mesmo sem proposta**, e os dois ficam travados com o valor salvo.
   Em Elaboração, os dois ficam livres. Escolha tipo e parceria certos antes de disponibilizar.

**Produção RR, 07/12/2026:** no vínculo da SESAU, `tipos-instrumento` devolveu só "Termo de Fomento";
o "Convênio" não estava habilitado para ela. A SEINF já tinha programas de convênio com município
(2026-00091 e 2026-00093), com a parceria "Convênio / Decreto Estadual nº 40.332-E, de 24 de março de
2026". O decreto no SEI é o **40.322-E** (SEI 22008984); o "40.332" veio da planilha que o órgão
mandou ao administrador para pedir a parametrização. Avisado, o administrador corrigiu o normativo no
mesmo dia, e os programas que já usavam a parametrização passaram a mostrar o número novo: o campo
Parceria/Normativo lê a parametrização. A Norma Instituidora é texto do programa e continua como foi
digitada. Programa de convênio ganha a aba **Contrapartida** (regra "Administração Pública
Municipal, 2% à 10%") e a Origem de Recurso "Contrapartida" + "Repasse".

**Mandato do ente não trava esses campos.** No treinamento, o mandato do ente de MG foi encerrado na
véspera (sem mandato vigente) e a inclusão de programa seguiu com o tipo e a parceria selecionáveis,
sem mensagem. O mandato só entra na lista de responsáveis que assinam o instrumento.

## Programa: aba Beneficiários e Contas

- "Programa Destinado a Beneficiários de Emenda Parlamentar?" radio, padrão **Não**. Para emenda,
  marque **Sim**. Isso troca o conteúdo da aba.
- **Categorias de Conta**: "+" abre o modal "Informações sobre Abertura de Conta":
  - Nome Categoria (texto; ex. "CONTA ESPECÍFICA - EMENDA 118")
  - Tipo de Conta (select; ex. "Bancária")
  - Descrição (Opcional, 200 caracteres)
  - Código do Programa BB Ágil (Opcional; "Preenchimento obrigatório para Programas que trabalham com o
    Banco do Brasil")
  - Nome Personalizado da Conta (Opcional). **Aceita só 25 caracteres** e corta o resto sem avisar
    ("EMENDA 114, 115, 119 e 193 - SESAU" virou "EMENDA 114, 115, 119 e 19"). Confira o valor do
    campo antes de salvar.
  - Botão "Salvar" (salva a linha da conta, não o programa).
  - A conta vale **por emenda**: o aviso da seção diz que, na proposta, ela é criada para cada emenda
    referenciada. Programa com várias emendas usa uma linha só (ex. 2026-00078: "CONTA ESPECÍFICA -
    EMENDA 118 e 194"). A linha tem Editar e Excluir.
- **Período para Recebimento de Propostas** → "Beneficiário de Emenda Parlamentar": data início "à" data
  fim (date pickers).
- **Beneficiários Parlamentares**: "+" abre o modal "Incluir Beneficiário Parlamentar":
  1. Código do Parlamentar + **lupa** → carrega Nome, UF, Tipo da Emenda. O parlamentar precisa existir
     em [Parlamentar Estadual](#parlamentar-estadual).
  2. Código da Emenda (texto).
  3. CNPJ (máscara `00.000.000/0000-00`) + **lupa** → vira "Beneficiário: <CNPJ> - <razão social>". Se
     der ER039, a OSC não está cadastrada (ver [Terceiro Setor](#terceiro-setor-osc)). Digitando o CNPJ
     tecla a tecla (`slowly:true`), a pesquisa disparou sozinha no 14º dígito, sem clicar na lupa.
  4. "Valores GND do Beneficiário Parlamentar": GND3 - Custeio (R$) e GND4 - Investimento (R$), ambos
     opcionais; Valor Total é calculado. Preencha **só** o GND que a emenda tem e deixe o outro vazio.
  5. **Apoiadores** (aparece quando o parlamentar é do tipo **Comissão**): Código do Parlamentar +
     lupa → "Identificação do Apoiador: <código> - <nome>"; GND3 (R$) e GND4 (R$), com "Saldo
     restante" calculado sobre o GND do beneficiário; Valor Indicado (calculado); botão "Incluir". A
     tabela abaixo mostra Código / Apoiador / GND / Valor Indicado. Em 2026-00086 (emenda 193 da
     Comissão 100), o apoiador 4 entrou com o GND3 inteiro (137.335,00, saldo restante 0,00).
  6. "Confirmar" (só habilita com parlamentar + CNPJ válidos).
- Tabela: Beneficiário / Emenda Parlamentar / Tipo Emenda / GND (R$) / Valor Total (R$) / Ações (lápis,
  olho, lixeira), com total no rodapé. A coluna Emenda Parlamentar mostra "<ano>.<código do
  parlamentar>.<código da emenda> - <nome do parlamentar>" com o nome atual do cadastro: se o nome do
  parlamentar for editado, a linha passa a mostrar o nome novo. Um GND deixado em branco no modal aparece
  como "0,00" na linha.
- Lixeira (botão "Excluir" da linha): abre o diálogo "Excluir Beneficiário de Emenda Parlamentar?" com
  "(AT002) Deseja confirmar a exclusão do Emenda/Beneficiário: <emenda> - <parlamentar> - <razão social> ?"
  e os botões "Não" e "Sim". Leia a emenda citada antes do "Sim". Depois de um "Salvar Rascunho" a tabela
  se redesenha e pode inverter a ordem das linhas; no treinamento, uma referência de snapshot anterior ao
  salvamento abriu o AT002 da outra linha. Clique pela linha, por exemplo
  `role=row[name=/2026\.9901\.9901/] >> role=button[name="Excluir"]`.
- O "Sim" do AT002 só tira a linha da tela: o navegador não manda nenhuma requisição ao servidor. A
  exclusão, assim como a inclusão, só fica gravada no "Salvar Rascunho" ("(IN001) Alteração realizado(a)
  com sucesso!"). Recarregue o programa para conferir.
- **Anexos (Opcional)**: mesma tabela e mesmo modal da aba Dados.

## Programa: demais abas

**Plano de Trabalho** (nada foi alterado na sessão de referência):
- "Dispensar envio do plano de trabalho para a seleção das parcerias?" (Não)
- "Existem Metas Padrão a serem cadastradas na parceria?" (Não)
- "Exigir Datas Específicas no Plano de Trabalho?" (Sim). A outra opção é "Não - Programa Permite
  Sazonalidade", que o usuário marca nos programas de emenda (`programa-emenda/SKILL.md`).
- "Permite cadastro de metas pelo proponente?" (Sim, desabilitado)

**Requisitos**: três blocos, cada um com Descrição + "+":
- "Condicionantes para Recepção de Recursos (Opcional)", com checkbox "Cláusula Suspensiva"
- "Habilitação (Opcional)"
- "Regularidade (Opcional)", com "Utilizar o CAUC no processo de habilitação das parcerias?"

Ex. usado: condicionante "Atendimento à lista de documentos necessários do Decreto nº 40.317/2026", sem
cláusula suspensiva. Em 2026 (programa 2026-00079) o usuário pediu os 19 itens do checklist, um por
linha, todos em Condicionantes; a Cláusula Suspensiva variou entre programas (`programa-emenda/sei.md`).

- **Descrição: no máximo 300 caracteres**, embora a textarea diga 5000. Acima disso, o "+" abre o
  AT007 ("O tamanho máximo do(a) Descrição é 300 caracteres. O conteúdo excedente será descartado.
  Deseja continuar?"); "Sim" corta o texto. Resuma antes de incluir.
- Cada linha incluída vira uma textarea editável na tabela, com "Excluir" (pede confirmação, AT003).
- Em Condicionantes, a caixa de Cláusula Suspensiva de cada linha às vezes não marca no primeiro
  clique. Confira linha a linha antes de salvar. A caixa do cabeçalho aparece marcada mesmo sem linhas
  marcadas: não confie nela.
- Nada grava até o "Salvar Rascunho" (IN001). Recarregue a página e confira a aba depois.

**Configuração de Anexos**:
- "Permitir inclusão de anexos do tipo 'Outros'?" (Sim)
- "Tipos de Anexo": Tipo (texto) + Funcionalidade (select) + "+"
- Funcionalidades vistas: Análise Relatório de Execução, Análises, Dados, Instrumento, Intervenções,
  Outros, Plano de Trabalho, Publicações, Relatório de Execução, Subrogação
- A tabela tem a coluna "Obrigatório" (checkbox)
- Automação: o Tipo é texto livre, sem autocomplete. A Funcionalidade abre um `listbox` "Options List"
  (`getByRole('option')`). O checkbox do cabeçalho `#marcarTodosComoObrigatorios` marca todas as
  linhas; o ícone "?" ao lado dele abre um modal de ajuda que bloqueia os cliques até ser fechado.
- Ex. usado:

  | Tipo | Funcionalidade | Obrigatório |
  |---|---|---|
  | "Check List do Decreto nº 40.317/2026" | Dados | sim |
  | "Projeto Específico" | Plano de Trabalho | sim |
  | "Cotações Específicas" | Plano de Trabalho | sim |

**Disponibilizar** (rodapé): mostra o AT008 (irreversível). Sucesso: "(IN001) Disponibilização
realizado(a) com sucesso!" e volta para Gerenciar Programa com Situação "Disponibilizado" e tag
"Recebendo".

As pendências só aparecem depois do "Sim" no AT008. O "Salvar Rascunho" aceita o programa incompleto.
No treinamento, a primeira tentativa deu ER013 com "Campo obrigatório" no Público-Alvo (aba Dados); a
segunda, depois de preenchê-lo, trouxe juntas "(ER001) Norma obrigatório(a).", "(ER001) Resultado
Esperado obrigatório(a)." e o ER098 (conta "Bancária" exigida pelo normativo).

**Edição do programa disponibilizado** (lápis, treinamento 2.39.2): o rodapé tem só "Voltar" e "Salvar"
("(IN001) Alteração realizado(a) com sucesso!"); cada "Salvar" grava direto no programa público. Na aba
Beneficiários e Contas, o radio de emenda fica desabilitado, mas dá para incluir e excluir beneficiário
parlamentar, mexer nas contas e mudar o período de recebimento. Levar o início do período para o
futuro tira o programa do recebimento: a lista passa a mostrar a tag "Não Iniciado".

**Com proposta** (em qualquer situação, até rascunho), o lápis continua, mas a aba Beneficiários e
Contas muda. As linhas de emenda ficam só com "Editar" (valores de GND) e "Visualizar", sem lixeira,
todas elas, inclusive as que a proposta não usa.
O "Adicionar" de beneficiário segue ativo, e a linha nova também perde a lixeira depois do "Salvar".
O "Adicionar" das contas fica desabilitado e o período de recebimento continua editável. Enquanto
uma proposta está **Aprovada**, a aba Dados trava mais: Categoria de Despesa, Público-Alvo,
Resultados Esperados, Normas, Unidade Gestora e Origem de Recurso deixam de aceitar inclusão. Os
beneficiários continuam como no caso anterior. Campo a campo: tabela abaixo.

Para saber se o programa já tem proposta: `GET /ep/api/atos-prep/programa/detalhamento/editar/<id>`,
com o vínculo dono (outro vínculo dá ER026), devolve `permissoesEdicaoCampo`, uma regra
(`chaveRegraEdicao`) por campo. Só `DISP_SEM_PROPOSTA` significa que não há proposta;
`DISP_COM_PROPOSTA_SEM_APROVACAO` significa que há; `DISP_INSTRUMENTO_CELEBRADO_PROPOSTA_APROVADA`,
que há uma na situação Aprovada. A proposta não tem "Excluir" na tela, e estornar a análise e o
envio até "Em Elaboração" mantém a regra de programa com proposta. Já uma proposta **Rejeitada** não conta: com só
propostas rejeitadas, a API volta a dar `DISP_SEM_PROPOSTA` e as linhas de emenda voltam a ter
lixeira. Estornar a conclusão da rejeição trava de novo. **A lixeira mente para a emenda usada:**
excluir a linha de uma emenda que uma proposta rejeitada usou faz o "Salvar" receber HTTP 500, sem
mensagem na tela, e nada grava (treinamento 3.1.0). Emenda nunca usada sai com IN001.

**O que se edita, campo a campo** (treinamento 3.1.0, 04/12/2026). Fonte: `permissoesEdicaoCampo` de
21 programas de AC, RN e RR, mais o código da tela e a tela do 2026-00193 conferida. Cada regra traz
`permitirEditar` (mudar ou tirar o que já foi salvo) e `permitirAdicionar` (incluir item novo, marcar
caixa nova, passar um Sim/Não de Não para Sim). Campo sem regra fica livre. As regras se somam por
situação:

| Programa | Regras que valem |
|---|---|
| Em Elaboração | nenhuma, tudo livre |
| Disponibilizado sem proposta, ou só com propostas Rejeitadas | `DISP_SEM_PROPOSTA` (4) |
| Disponibilizado com proposta Em Elaboração (rascunho), Em Análise, Assinada ou Em Execução | as 4 + `DISP_COM_PROPOSTA_SEM_APROVACAO` (45) |
| Disponibilizado com proposta **Aprovada** | as 49 + `DISP_INSTRUMENTO_CELEBRADO_PROPOSTA_APROVADA` (11) |

**A trava de "Aprovada" sai quando a proposta é assinada.** O 2026-00248 tinha 60 regras com a
proposta Aprovada (03/12) e 49 depois de Assinada (04/12). O mesmo padrão aparece em RN (2026-00191 e
2026-00193 Aprovadas: 60; 2026-00196 e 2026-00204 Assinadas: 49) e em RR (2026-00031 e 2026-00061
Aprovadas: 60; 2026-00066, Assinada e Em Execução: 49). Proposta Em Captação não foi vista.

**Rascunho já conta como proposta.** O repassador não vê a proposta Em Elaboração na lista de
Parcerias, mas o programa já recebe as 45 regras (ex. AC 2026-00212, sem parceria visível).

Legenda: **livre**; **altera** (pode mudar o valor); **só incluir** (acrescenta, mas o que já foi
salvo não muda nem sai); **travado**.

| Aba | Campo | Sem proposta | Com proposta | Com proposta Aprovada |
|---|---|---|---|---|
| Dados | Nome Fantasia, Valor Global, Objetivo, Problema, textos de Público-Alvo e Resultado Esperado, Número do Programa Externo | livre | livre | livre |
| Dados | Ano, Tipo de Instrumento, Parceria/Normativo | travado | travado | travado |
| Dados | Categoria de Despesa, Origem de Recurso, Normas, Unidade Gestora, Público-Alvo (lista), Resultados Esperados (lista) | livre | só incluir | travado |
| Dados | Anexos | livre | só incluir | só incluir |
| Dados | "Existe público-alvo padrão?", "Exigir que a proposta vincule estes resultados esperados aos indicadores", Indicadores, Informações sobre Abertura de Contas, "O recebimento de propostas será realizado em sistema externo?" | livre | travado | travado |
| Dados | Prazo para Captação (em dias) | livre | livre | livre |
| Beneficiários e Contas | Período para Recebimento de Propostas (espontâneo, específico, emenda) | livre | altera | altera |
| Beneficiários e Contas | Beneficiários Parlamentares, Beneficiários Específicos, Qualificação dos Beneficiários, "Programa Destinado a Beneficiários de Emenda Parlamentar?", Programa Atende a, Estados Habilitados, Áreas de Atuação, CNAE | livre | só incluir | só incluir |
| Plano de Trabalho | Exigir Datas Específicas | livre | altera | altera |
| Plano de Trabalho | Metas Padrão | livre | só incluir | só incluir |
| Plano de Trabalho | Dispensar envio do plano, Possui visão de produto, Exige Plano de Distribuição, Categorias de Distribuição, Percentual de meia entrada | livre | travado | travado |
| Requisitos | Requisitos, Utilizar o CAUC | livre | só incluir | só incluir |
| Configuração de Anexos | Tipos de anexo (lista) | livre | só incluir | só incluir |
| Configuração de Anexos | Obrigatório | livre | travado | travado |
| Configuração de Anexos | Permitir anexos do tipo Outros | livre | altera | altera |
| Contrapartida | Regras, Bens e Serviços, de Terceiros | livre | travado | travado |
| Social | Permite definir critérios, "É necessário que as propostas atendam...", Personalize as Análises Sociais | livre | altera | travado |

Nas linhas de beneficiário "só incluir" quer dizer: sem lixeira nas linhas salvas, mas o "Editar" de
GND continua (ver abaixo). "Informações sobre Abertura de Contas" travado é o "Adicionar" das contas
desabilitado.

No "Editar" de uma linha de emenda, com proposta, o modal "Editar Beneficiário Parlamentar" mostra
Código do Parlamentar, Nome, UF, Código da Emenda, Beneficiário e Tipo como texto, e só GND3 e GND4
como campos. Reduzir o GND abaixo do que as propostas usam dá ER112 no "Confirmar". Depois do
"Confirmar", a linha mostra o valor novo ao lado do antigo até o "Salvar" do rodapé.

O "Adicionar" de Beneficiários Parlamentares abre "Incluir Beneficiário Parlamentar": Código do
Parlamentar + lupa (traz Nome, UF e Tipo), Código da Emenda, CNPJ + lupa, GND3, GND4 e Valor Total. O
CNPJ tem máscara: preencher o campo de uma vez (`fill`) não habilita a lupa; digite tecla a tecla.

## Detalhamento do Programa

- `/atos-prep/programa/detalhamento/<id>` (olho na consulta). Somente leitura. Use para conferir o
  resultado final.
- Abas vistas no treinamento (2.39.2): Dados | Beneficiários e Contas | Plano de Trabalho |
  **Contrapartida** | Requisitos | Configuração de Anexos. "Contrapartida" não apareceu na sessão de
  referência; pode depender do programa.
- O recebedor também abre esta tela (botão "Abrir Programa" na proposta). A aba Plano de Trabalho mostra
  "Dispensar envio do plano de trabalho?": com **Sim**, a proposta não tem abas Plano de Trabalho nem
  Dados Bancários.

## Parceria (consulta e detalhamento)

- Menu: ☰ > Gestão da Parceria > Parceria. Consulta: `/ep-atos-prep-web/atos-prep/proposta/consulta`
  (título "Gestão de Parcerias", "Lista de Parcerias").
- Recebedor vê o botão **"Incluir Proposta"**; repassador não (ver `transferegov:proposta`).
- Filtros: Código da Parceria (`0000-00000000`), Ente Recebedor/Proponente (busca), Situação da Parceria,
  Nome da Parceria, Tags, Cadastrada Via Integração, Possui Empenho, Número Externo; seções recolhidas
  "Programa", "Recebedor/Proponente", "Refine sua Busca".
- **Situação da Parceria**: Em Elaboração, Em Análise, Aprovada, Rejeitada, Assinada, Em Captação, Em
  Execução, Em Prestação de Contas, Inativa.
- Tabela: Código da Parceria / Nome da Parceria / Ente Repassador / Concedente / Ente Recebedor /
  Proponente / Situação da Parceria / Ações (repassador: Editar, Visualizar; recebedor: Visualizar).
- Detalhamento: `/atos-prep/proposta/detalhamento/<id>`. Cabeçalho com Parceria, Programa, Situação,
  Recebedor/Proponente e Repassador/Concedente (botões "Abrir ..."), botão "Gerar Relatório da Parceria".
  Abas de uma parceria em execução: Proposta · Plano de Trabalho · Dados Bancários · Análise ·
  Publicação · Instrumento · Alterações · Autorização Execução · Dados Orçamentários · Histórico.

## Parlamentar Estadual

- Menu: ☰ > Gestão da Parceria > Parlamentar Estadual (o item depende do perfil; se faltar, use a URL).
  Consulta: `/ep-atos-prep-web/atos-prep/parlamentar-estadual/consulta`.
- Filtros: Ano, UF (vem com a UF do vínculo), Código do Parlamentar, Tipo, Nome. Vazio dá AT001. O
  filtro de código compara o valor inteiro: "990" não encontra o 9901. Pelo mesmo motivo, "1" e "01"
  são códigos diferentes: combine o formato com o usuário antes do primeiro cadastro.
- A lista pagina de 10 em 10. Para conferir um cadastro, filtre pelo código em vez de procurar a linha
  na primeira página.
- Tabela: Ano / UF / Código do Parlamentar / Tipo / Nome / Ações (Editar, Visualizar). O cadastro é
  por **ano** e **UF**, não por unidade: a tabela não tem coluna de unidade, e em produção (02/12/2026) o
  vínculo "ESTADO DE RORAIMA - G E R" listou um parlamentar incluído antes, em outra sessão de cadastro.
- **"Editar" depende do perfil.** Em produção, com o vínculo "ESTADO DE RORAIMA - G E R", a lista só
  mostrou "Visualizar", inclusive nos registros que o próprio usuário acabara de incluir, mas "Incluir"
  funcionou. Nesse caso uma inclusão errada só se corrige pedindo ao suporte. Em 03/12/2026, com o mesmo
  vínculo e o mesmo usuário, a lista já mostrava "Editar", e a troca de nome gravou com IN001. Não se
  sabe o que mudou (talvez o perfil). Confira a coluna Ações **antes** de incluir, a cada sessão.
- Para saber se um código já existe, preencha o filtro "Código do Parlamentar" e "Pesquisar": aparece a
  linha ou o AT001. Lendo a tabela por script, use `getByRole('cell')` (as células não são `<td>`).
- Inclusão ("Incluir"): `/atos-prep/parlamentar-estadual/edicao`. Campos: Ano, UF (travado na UF do
  ente), Código (texto livre, ex. "01", "11"), Tipo (**Individual, Bancada ou Comissão**), Nome, E-mail
  (Opcional). Botão "Salvar". Depois do IN001 a tela **continua em "Incluir"**, com os campos vazios, e
  não mostra o registro gravado: confira pela consulta, filtrando pelo código.
- Edição (botão "Editar" na lista): `/atos-prep/parlamentar-estadual/edicao/<id>`, título "Editar Parlamentar
  Estadual", abas **Dados | Histórico**. **Só Nome e E-mail são editáveis.** Ano e Código são `readonly`
  e UF e Tipo `disabled`, sempre: com emenda ligada e também depois de a emenda sair do programa
  (treinamento 2.39.2, testado salvando nos dois casos). Atenção:
  o snapshot do Playwright não mostra `readonly`, então Ano e Código parecem editáveis; `browser_type`
  neles dá timeout ("element is not editable"). Rodapé "Voltar", "Salvar" ("(IN001) Alteração
  realizado(a) com sucesso!").
- Com ou sem emenda ligada (beneficiário parlamentar num programa), a edição do Nome é aceita sem aviso.
  O nome novo aparece na hora nos programas que usam o parlamentar: em produção (03/12/2026), renomear o
  código 9 mudou a linha da emenda para "2026.9.118 - <nome novo>", sem mexer em valores, período ou conta.
  Trocar o parlamentar de uma emenda é outro fluxo, feito no programa: ver
  `transferegov:programa-emenda`, seção "Trocar o parlamentar de uma emenda".
- **Não existe excluir** parlamentar estadual: nenhum botão na lista ou na edição, e nenhum perfil do
  catálogo tem essa operação (`perfis.md`). Ano, Código, Tipo ou UF errados **não se corrigem**: cadastre
  um novo registro certo e peça ao suporte do Transferegov a remoção do errado.

## Terceiro Setor (OSC)

- Menu: Cadastro > Demais Instituições > Terceiro Setor. Consulta:
  `/ep-cadastro-web/cadastro/terceiro-setor/consulta`; inclusão `/terceiro-setor/edicao`; edição
  `/terceiro-setor/edicao/<id>`.
- Consulta: filtros CNPJ do Terceiro Setor, Nome, Situação do Cadastro, UF, Município, Áreas de Atuação.
  Botão "Incluir".
- Inclusão. O passo de digitar o CNPJ **não foi visto**; depois dele, os dados da Receita aparecem
  preenchidos (CNAE, endereço). Campos a preencher:
  - Complemento: Telefone, E-mail, Telefone Adicional (Opcional), E-mail Adicional (Opcional)
  - Área de Atuação: select com busca e múltipla seleção (ex. "08 - Cultura" / "08.2 - Difusão
    Cultural") + "+"
  - **Objeto do Estatuto Social** (obrigatório, 4000 caracteres)
  - Anexos: Anexo + Tipo do Anexo (Opcional) + "Incluir"
  - "Salvar" → IN001
- A edição tem as abas Dados Básicos / Usuários / Mandatos / Histórico. O representante da OSC aparece
  em Usuários com vínculo "Pendente".

## Ente Estadual e usuários

- Consulta: `/ep-cadastro-web/cadastro/ente-estadual/consulta` (filtro UF; resultado em árvore, com o
  Estado e as secretarias). Edição: `/ente-estadual/edicao/<id>`, com abas Dados Básicos / Usuários /
  Mandatos / Histórico.
- Aba Usuários → "+" ("Incluir Usuário") → modal "Inclusão de Usuário":
  - Primeiro só o **CPF**, com a lupa "Buscar informações na Receita Federal"
    (`GET /ep/api/cadastro/usuario/cpf?cpf=...&codigoTipoUnidade=5`).
  - Depois da lupa aparecem Nome e Situação do Vínculo (só leitura) e os campos Cargo/Função, E-mail
    Institucional e Telefone Institucional (máscara `(99) 99999-9999`). Os três são obrigatórios.
  - Tabela **Perfis**: select "Perfil" + "Adicionar", um por vez. As opções vêm de
    `perfil/selecionavel?tipoUnidade=5`.
  - Seção recolhida "Outros Vínculos do Usuário".
- "Confirmar" abre um diálogo com os vínculos ativos do usuário → "Confirmar". Esse passo só valida
  (`POST /usuariovinculo/validar`). Quem grava é o **"Salvar"** da página (`PUT /enteestadual/<id>` →
  IN001). Passo a passo e alcance do cadastrador: `cadastros/SKILL.md`.

## Modal Anexo e limites de arquivo

- Campos: Anexo (upload "Selecione os arquivos") e Descrição (Opcional). Botões "Cancelar"/"Confirmar".
- Na tabela, "Data e Hora" mostra "Será gerado após salvar": o anexo só grava com o "Salvar Rascunho" do
  programa.
- Automação: o `input[type=file]#upload` do modal aceita `setInputFiles` direto (não abre file chooser).
  O primeiro botão do modal é o "X" de fechar, não o upload. A Descrição fica em
  `br-input[name=descricao] input`.
- Na tabela, a Descrição de cada linha é um campo editável (`br-input#descAnexo`): o `innerText` da
  linha vem vazio nessa coluna. Leia o `value` do input antes de concluir que a descrição se perdeu.
  A linha só tem "Excluir" (lixeira, com confirmação AT003), não tem editar.
- Limites mostrados na tela:

  | Tipo | Programa | Terceiro Setor |
  |---|---|---|
  | Planilhas | 60 MB | 60 MB |
  | Documentos | 60 MB | 60 MB |
  | Imagens | **1 MB** | **1 MB** |
  | Vídeos | 60 MB | (não aparece) |
