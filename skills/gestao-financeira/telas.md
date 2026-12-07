# Telas da Gestão Financeira

Fontes, da mais confiável para a menos:

- **(treinamento 2.39.2)**: ambiente de treinamento, dezembro de 2026. Só o menu e os hrefs foram
  vistos; nenhuma tela desta fase foi aberta.
- **(reunião)**: menu de produção visto numa reunião, mesma versão.
- **(manual, vX)**: cinco tutoriais oficiais de Gestão de Parcerias (Extrato Bancário, Classificar
  Ingresso, Analisar Classificação, Ordenador de Despesas, OPP), com telas das versões 1.0.0, 2.1.0 e
  2.27.1 (2024-2025).

Quando treinamento e manual divergem, vale o treinamento. O que nenhuma fonte mostrou está marcado
como **não visto**: use `browser_snapshot` e não presuma.

No treinamento as páginas ficam dentro de um iframe: use as refs do snapshot, não seletores CSS da
página. Em checkboxes no padrão gov.br, o `<label>` cobre a caixa: clique no rótulo.

## Índice

1. [Menu e URLs](#menu-e-urls)
2. [Perfis](#perfis)
3. [Selecionar parceria](#selecionar-parceria)
4. [Extrato Bancário](#extrato-bancario)
5. [Classificação de Ingresso de Recurso](#classificacao-de-ingresso-de-recurso)
6. [Analisar Classificação](#analisar-classificacao)
7. [Ordenadores de Despesas - OPP](#ordenadores-de-despesas-opp)
8. [OPP: consulta e inclusão](#opp-consulta-e-inclusao)
9. [Autorizar OPP GF e OD](#autorizar-opp-gf-e-od)
10. [Situações da OPP](#situacoes-da-opp)
11. [Regras e prazos](#regras-e-prazos)
12. [Mensagens](#mensagens)
13. [Lacunas](#lacunas)

## Menu e URLs

Os itens mudam com o perfil e o vínculo.

| Item | URL (treinamento 2.39.2) | Onde foi visto |
|---|---|---|
| Classificar Ingresso | `/gestaofinanceira/classificacao/consulta` | treinamento, reunião, manual |
| Extrato Bancário | `/gestaofinanceira/extrato/consulta` | treinamento, reunião, manual |
| Analisar Classificação | **não vista** | reunião, manual |
| Gerar DBF | **não vista** | reunião |
| Emitir Recibo do Incentivador | `/gestaofinanceira/recibo/externo` | treinamento, reunião |
| Ordenadores de Despesas - OPP | **não vista** | reunião, manual |
| OPP | **não vista** | reunião, manual |
| Autorizar OPP GF | **não vista** | reunião, manual |
| Autorizar OPP OD | **não vista** | reunião, manual |
| Cadastro Bancário | `/gestaofinanceira/banco/consulta` | treinamento (em **Administrativo**); manual v2.27.1 (em Gestão Financeira) |

- Treinamento, conta repassador com vínculo de ente estadual: Gestão Financeira tinha só Classificar
  Ingresso, Extrato Bancário e Emitir Recibo do Incentivador. Nenhum item de OPP.
- Reunião (produção): 9 itens, na ordem da tabela, de Classificar Ingresso a Autorizar OPP OD.
- Manual v2.27.1: com perfil OPP, o menu mostrava só Cadastro Bancário, Extrato Bancário,
  Ordenadores de Despesas - OPP e OPP.
- As URLs são relativas ao domínio da Esteira. Se o item faltar no menu e a URL não abrir, o perfil não
  tem acesso.

## Perfis

| Funcionalidade | Perfil (manual) |
|---|---|
| Extrato Bancário | não informado |
| Classificar Ingresso | não informado; pelo contexto, o recebedor. O item também aparece no menu do repassador (treinamento) |
| Analisar Classificação | "Executor Repassador - Atos Preparatórios Nível I" ou "Gestor Repassador - Atos Preparatórios Nível I" (manual, v2.1). Em `transferegov/telas.md` o nome visto é "Gestor Repassador - Atos Preparatórios - Nível 1 ( Intermediária )" |
| Ordenadores de Despesas - OPP | Cadastrador do módulo Cadastro (CAD2.0), que não é o Cadastrador de Discricionárias e Legais; "Cadastrador - Recebedor" (manual, v2.27.1) |

Perfis de OPP (manual, v2.27.1):

| Funcionalidade | Operador Recebedor - GF - Operador Financeiro - OPP | Gestor Recebedor - GF - Gestor Financeiro - OPP | Gestor Recebedor - GF - Ordenador de Despesas - OPP |
|---|---|---|---|
| Incluir OPP | sim | sim | sim |
| Autorizar OPP GF | não | sim | não |
| Autorizar OPP OD | não | não | sim, depois do GF |
| Autorizar no banco | não | não | sim, depois do Transferegov |

- Operador e Gestor Financeiro: atribuição simples no módulo Cadastro, sem vínculo a uma parceria.
- Ordenador de Despesas: atribuído pelo Cadastrador **por conta bancária** da parceria (tela
  [Ordenadores](#ordenadores-de-despesas-opp)). Tem de ser Representante Legal Autorizado (RLA) da
  conta, com plenos poderes de movimentação.
- A grafia exata dos perfis na 2.39.2 é **não vista**: confira em Cadastro > Usuário/Perfil.

## Selecionar parceria

Tela comum a todos os itens (manual, v2.1 e v2.27.1).

- Título "Gestão de Parcerias", bloco "Lista de Parcerias" (v2.27.1; "Selecione uma parceria" na
  v2.1).
- Filtros: Código da Parceria (Opcional, máscara `0000-00000000`), Ente Recebedor/Proponente (busca),
  Situação da Parceria, Situação da Análise da Proposta, Período de Envio da Proposta para Análise,
  Tags, Cadastrada Via Integração, Número Externo, Possui Empenho, Possui Anexo, grupos recolhidos
  Programa e Recebedor/Proponente. Botões "Limpar", "Pesquisar".
- Tabela: Código da Parceria | Ente Repassador / Concedente | Ente Recebedor / Proponente | Situação
  da Parceria | Situação da Análise | Ações.
- Entrar na parceria: ícone **olho** em Ações (v2.27.1); **pasta** na v1.0/2.1.
- Depois aparece a faixa "Parcería selecionada: <código>" (grafia da tela) com uma borracha para
  trocar de parceria.

## Extrato Bancário

(manual, v2.1; URL do treinamento 2.39.2)

- Título "Extrato Bancário". Cabeçalho: Parceria (código + link externo), Situação,
  Recebedor/Proponente, Programa, Repassador/Concedente.
- Quadro azul "Saldo na data de competência <dd/mm/aaaa>": saldo em conta corrente + aplicações,
  informado pelo banco.
- Filtros: Banco/Agência/Conta (select pré-preenchido, sem "(Opcional)"), Mês, Período Inicial,
  Período Final, Depositante/Beneficiário, Tipo de Lançamento, Tipo de Operação, Identificador (todos
  "(Opcional)"). Precisa de **ao menos um** filtro. Botões "Limpar", "Pesquisar".
- Tabela: Data | Identificador | Depositante/Beneficiário | Tipo de Lançamento | Valor (R$) | Ações
  (lupa). Paginação "Exibir 10".
- Detalhe (lupa), só leitura: Banco/Agência/Conta - Parceria, Identificador do Lançamento, Data do
  Lançamento, Número Interno de Referência, Tipo de Operação (ex. "Crédito"), Valor (R$), Código da
  Transação, Tipo de Lançamento, Beneficiário (Depositante) (ex. "Não informado pelo banco"),
  Banco/Agência/Conta - Beneficiário (Depositante).
- "Lista de Sublançamentos": Data | Valor (R$) | Situação | Beneficiário | Documento. Vazia: "Nenhum
  item encontrado". Link "Voltar".

## Classificação de Ingresso de Recurso

(manual, v1.0/2.1; URL do treinamento 2.39.2)

**Lista de Ingressos de Recursos Não Classificados**

- Filtros: Banco/Agência/Conta (select), Depositante (Opcional), Identificador (Opcional). "Limpar",
  "Pesquisar".
- Faixa "Valor Total Não Classificado: R$ <valor>".
- Tabela: expandir | Identificador | Data Ingresso | Depositante ("- -" quando o banco não informou) |
  Valor (R$) | Classificação (select com busca em cada linha) | Ações (lápis = editar; lupa =
  visualizar, desabilitada sem depositante).
- Ao escolher a classificação, a linha fica azul. Pode marcar várias.
- Rodapé: "Valor Não Classificado na Página 1", botões "Limpar" e **"Classificar selecionados"**.

**Edição do ingresso** (lápis; obrigatória quando o depositante é "- -")

- Bloco "Ingresso de Recurso": Valor (R$), Data da Movimentação, Número do Ingresso, Recebedor,
  Instituição do Recebedor, Agência/Conta do Recebedor, Depositante (com lápis), Instituição do
  Depositante, Agência/Conta do Depositante.
- Modal "Informar CPF/CNPJ do depositante": CPF/CNPJ + **lupa** (carrega Nome/Razão Social).
  "Cancelar", "Limpar", "Confirmar".
- "Classificações Realizadas para o Ingresso de Recurso": Classificação + Valor (R$) + "Adicionar
  Classificação" + "Limpar". Abaixo, "Saldo disponível para classificação: R$ <valor>". Tabela
  Classificação | Valor | Ações (lápis, ⊗). Um ingresso parece poder ser repartido em várias
  classificações (o manual não diz isso explicitamente).
- "Histórico de Alterações": Responsável | Data-Hora da Classificação | Classificação | Depositante.
- Rodapé "Voltar", "Salvar".

Opções de Classificação vistas (a lista tem rolagem; há mais): Contrapartida, Desbloqueio Judicial,
Devolução de Pagamento, Doação, Doação - Renúncia, Ingresso Indevido, Patrocinio - Renúncia.

**Lista de Ingressos de Recursos Classificados**

- Filtros: Banco/Agência/Conta, Depositante, Classificação, Identificador. Faixa "Valor Total
  Classificado".
- Tabela: Identificador | Data Ingresso | Depositante (ⓘ = incluído manualmente) | Valor (R$) |
  Classificação | Data Classificação | Ações (lápis, lupa, ⊗ "Cancelar classificação").
- Cancelar a classificação devolve o ingresso à lista de não classificados.

## Analisar Classificação

(manual, v1.0/2.1; repassador)

- Título "Analisar Classificação", breadcrumb "Análise > Consulta". Cabeçalho da parceria.
- "Dados da Captação": Prazo de Captação, Valor Inicial Autorizado.
- "Dados da Análise de Classificação": Valor Captado Aprovado, Valor Aguardando Análise, Valor
  Pendente de Captação, barra "Captação" em percentual.
- **Lista de Ingressos Aguardando Análise**: filtros Banco/Agência/Conta, Depositante, Identificador,
  Classificação, Data Ingresso Início/Fim. Tabela checkbox | Identificador | Data do Ingresso |
  Depositante | Valor (R$) | Classificação | Ações (lupa). Botões "Limpar" e **"Analisar
  Selecionados"**.
- **Modal de análise** (título cortado no manual):
  - Alerta: "Existem lançamentos cujo depositante foi incluído manualmente. Ao aprovar o ingresso, a
    informação do depositante estará sendo aprovada também."
  - "Foram selecionados os seguintes ingressos:" tabela Tipo de Renúncia | Valor (R$) | Quantidade,
    com total.
  - "Resultado da Análise (Aprovação ou Reprovação):" select, "Aprovado" ou "Reprovado".
  - Textarea de 1000 caracteres (rótulo **não visto**).
  - "Anexo (Opcional)" + "Descrição do Arquivo (Opcional)" + "+ Anexar Arquivo".
  - Botão **"Concluir Análise"** (citado no manual, não visto na imagem).
- **Lista de Ingressos Analisados**: filtros como acima + Análise. Coluna Análise ("Aprovado",
  "Cancelado"), Data Análise, Ações (lápis, lupa, ⊗ cancelar análise).

## Ordenadores de Despesas - OPP

(manual, v2.27.1; Cadastrador)

- Bloco "Representantes Legais das Contas". Filtros: Banco/Agência/Conta (Opcional) (select; contas
  aparecem com o banco e, quando houver, "Captação"), Representante Legal da Conta (Opcional).
  "Limpar", "Pesquisar".
- Tabela: Representante Legal Conta | OD-OPP (toggle "Ativo"/"Inativo").
- Regras: no máximo **2** OD-OPP por parceria; atribuição **por conta** (repita na conta de captação e
  na comum); o mesmo usuário não pode ser OD-OPP e GF-OPP (ER386).
- Se o OD ainda não é usuário do Transferegov, o Cadastrador informa cargo, e-mail e telefone, e no
  primeiro acesso o usuário aceita os Termos de Uso. Essa tela é **não vista**.

## OPP: consulta e inclusão

(manual, v2.27.1)

- Título "Ordem de Pagamento da Parceria - OPP", breadcrumb "OPP > Consulta", botão "Incluir" no canto
  superior direito.
- Lista: ID | Data Inclusão | Favorecido | Valor | Descrição | Tipo Operação | Usuário | Situação |
  Ações (lupa, clipe = anexos, lixeira só em "Incluída").
- Tipo Operação vistos: "Transferência via Pix", "Pagamento via Pix", "Transferência via PIX com QR
  Code", "Pagamento de Boleto".

Assistente em 3 etapas: "Escolha o tipo de OPP", "Preencha os dados da OPP", "Validar dados e
concluir". Botões "Cancelar", "Anterior", "Próximo" (etapa 3: "Salvar").

**Etapa 1**: Parceria, "Conta de Débito", "Repetir OPP" (não explicado), seção "Pix" ("Pix Chave",
"Pix Copia e Cola", "Pix Agência e Conta"), seção "Outros Serviços Bancários" ("Código de Barras").

**Etapa 2, Pix Agência e Conta** ("Pix com dados de conta do favorecido"):

| Rótulo | Observação |
|---|---|
| Banco | select |
| Agência | "digite o número da agência SEM o dígito verificador" |
| Conta com dígito | com dígito; "Se o dígito verificador da conta for a letra X, informe 0 (zero)." |
| Tipo de Conta | select (pode vir desabilitado) |
| Documento | select (ex. "CPF") |
| CPF | o rótulo provavelmente segue o Documento |
| Nome do Titular | texto |

**Etapa 2, Código de Barras** ("Documento de Cobrança"): "Código de Barras".
Etapa 2 de "Pix Chave" e "Pix Copia e Cola": **não vista**.

**Etapa 3, Pix**: Favorecido (Nome/Razão Social, Banco / Agência / Conta, leitura); "Valor"; "Mensagem
Pix (Opcional)"; "Descrição da Operação (Opcional)" (100 caracteres); "Anexo (Opcional)" +
"Descrição do Arquivo (Opcional)" + "+ Adicionar".

**Etapa 3, Boleto**: Código de Barras e Tipo; Favorecido (Nome Completo, Instituição Financeira,
Beneficiário Cedente, Sacador Avalista, Beneficiário Final, Pagador Sacado); Data de Vencimento,
Valor (R$), Multa, Juros, Abatimentos, Descontos, Total (R$); "Aceite": "Aceita que o pagamento seja
realizado por valor diferente do valor do boleto?" Sim/Não (padrão Não; boleto vencido pede Sim);
"Descrição da operação (Opcional)"; Anexos.

O manual pede que a descrição se ligue ao item de despesa ou meta e que se anexem NF, contrato etc.,
mas os campos são opcionais na tela.

## Autorizar OPP GF e OD

(manual, v2.27.1)

- Seleção da parceria igual à [comum](#selecionar-parceria).
- Lista: checkbox | ID | Data Inclusão | Favorecido | Valor | Descrição | Tipo Operação | Usuário |
  Situação | Ações (lupa, clipe). Só tem checkbox a OPP na situação certa: "Incluída" para o GF,
  "Autorizada GF" para o OD.
- Botões: GF "Limpar" / "Avançar"; OD "Limpar Selecionados" / "Avançar".
- Conferência: blocos "Gestor Financeiro" (CPF e nome do usuário logado), "Parceria", "Ordens de
  Pagamento da Parceria - OPPs" (ID | Favorecido | Descrição | Valor | clipe; "Valor Total"),
  "Motivação (Opcional)" (1000 caracteres, "Explique as razões que levaram a pratica do ato").
  Rodapé "Voltar", "Rejeitar", "Autorizar".
- Sucesso GF: "Autorização GF-OPP efetuada com sucesso".
- Sucesso OD: modal "Autorização Registrada", "Para concluir o processo, você deve autorizar a
  operação no aplicativo Banco", "Código do Lote: <número>_<n>", botão "Fechar".
- Diálogo de confirmação antes de "Autorizar" ou "Rejeitar": **não visto**.

## Situações da OPP

(manual, v2.27.1)

Fluxo normal: Incluída > Autorizada GF > Autorizada OD TGov > Autorizada OD Banco > Efetivada >
Conciliada.

| Situação | Ação possível |
|---|---|
| Incluída | autorizar ou rejeitar (GF), excluir |
| Autorizada GF | autorizar ou rejeitar (OD) |
| Autorizada OD TGov | autorizar ou recusar no banco (OD) |
| Autorizada OD Banco | aguardar o banco; sem mudança até o dia útil seguinte, abrir chamado |
| Agendamento Autorizado | cancelar o agendamento pelo Transferegov (tela **não vista**) |
| Excluída, Rejeitada GF, Rejeitada OD, Recusada Banco, Cancelada, Efetivada, Conciliada | final |

Recusada Banco tem três motivos: "Não passou pelas validações do banco", "OD-OPP recusou pelo sistema
do banco", "Recusada por expiração de tempo" (exibida como "Recusada Banco// Motivo: expirada por
tempo").

## Regras e prazos

(manual, v2.27.1)

- Gov.br **nível ouro** para qualquer operação de OPP.
- Janela no Transferegov, da inclusão à autorização OD: **segunda a sexta, 07h00 às 19h30 (Brasília)**.
- Autorização no banco pelo OD: **até 20h do mesmo dia**. Depois disso, "Recusada Banco" por expiração,
  e a OPP tem de ser refeita desde a inclusão.
- Rejeição é final: para pagar, inclua nova OPP.
- Exclusão só em "Incluída", antes do GF.
- Chave Pix alterada pelo favorecido antes da autorização no banco: a OPP é recusada e tem de ser
  refeita.
- A conta da parceria, e as anexas como a poupança, precisa estar aberta e regularizada.
- Cada envio (uma ou várias OPPs) gera um Código do Lote. Onde consultá-lo depois: **não visto**.

## Mensagens

Os sucessos desta fase aparecem **sem código** nos manuais (não presuma IN001):

| Código | Texto | Onde | O que fazer |
|---|---|---|---|
| (sem código) | "...ssificados com sucesso." (fragmento) | Classificar selecionados | Confira na lista de classificados. |
| (sem código) | "O perfil OD-OPP foi atribuído com sucesso ao usuário <nome>" | Ordenadores, toggle | Confira o toggle "Ativo". |
| ER386 | "(ER386) Não é possível atribuir o perfil OD-OPP(OD-OPP) quando o usuário já possui o perfil GF-OPP(GF-OPP)" | Ordenadores, toggle | Segregação: escolha outro representante ou peça a retirada do GF-OPP. |
| (sem código) | "A OPP foi incluída com sucesso. Esteja ciente que a chave Pix dessa OPP poderá não estar válida no momento da autorização do OD-OPP, caso o proprietário da referida chave Pix faça alguma alteração na mesma. Nesse caso, a OPP será recusada pelo banco." | Salvar OPP | Anote o ID; situação "Incluída". |
| (sem código) | "Autorização GF-OPP efetuada com sucesso" | Autorizar OPP GF | Situação "Autorizada GF". |
| (sem código) | Modal "Autorização Registrada" com "Código do Lote" | Autorizar OPP OD | Anote o lote; lembre o usuário do banco até 20h. |

## Lacunas

- Nenhuma tela desta fase foi aberta no treinamento 2.39.2; só o menu e quatro hrefs.
- URLs de Analisar Classificação, Ordenadores, OPP e Autorizar OPP GF/OD.
- Gerar DBF, Emitir Recibo do Incentivador e Cadastro Bancário: sem manual.
- Perfil exigido para Extrato Bancário e Classificar Ingresso.
- Etapa 2 de "Pix Chave" e "Pix Copia e Cola"; o que faz "Repetir OPP".
- Listas completas de Classificação, Tipo de Lançamento, Tipo de Operação e filtros de situação da OPP.
- Rótulo da textarea e título do modal de análise; texto e código do sucesso de "Concluir Análise" e
  de "Classificar selecionados".
- Erros de validação: valor acima do saldo, código de barras ou chave Pix inválidos, fora do horário,
  terceiro OD. Só o ER386 foi visto.
- Diálogos de confirmação (AT) ao excluir OPP, cancelar classificação ou análise, rejeitar e autorizar.
- Consulta do Código do Lote e cancelamento de "Agendamento Autorizado".
- Cadastro de um OD que ainda não é usuário.
- Limites de tamanho e tipo dos anexos de OPP e de análise.
