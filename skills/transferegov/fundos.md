# Fundos na Esteira de Parcerias

Fontes: ambiente de treinamento **3.2.0** em 09/12/2026 (conta repassadora de teste, vínculo "ESTADO DE
RORAIMA - G E R"), o código das telas `ep-atos-prep-web` e `ep-cadastro-web` da mesma versão e o
tutorial oficial "Inclusão de Fundo" do módulo Cadastro (julho de 2026). Os fatos marcados
"produção" vêm da consulta pública de produção (sem login), lida no mesmo dia, e de outra sessão que
operava logada em produção.

**Treinamento e produção divergem aqui.** Produção tem perfis e um tipo de instrumento que o
treinamento não tem, e lá um Fundo cria programa. Não use o treinamento para concluir o que um Fundo
pode fazer em produção.

## Resposta curta

- **Produção: Fundo pode ser repassador de programa.** O FUNDES (FUNDO ESTADUAL DE SAUDE DO ESTADO
  RORAIMA, CNPJ 05.370.016/0001-00, unidade 59047, tipo Fundo, ligado ao ESTADO DE RORAIMA) tem vínculo
  próprio e o rascunho 2026-00097 com ele como Ente Repassador. Para o FUNDES,
  `tipos-instrumento?idUnidade=59047` devolve "Termo de Fomento": a parametrização do fomento foi
  habilitada para ele. Na lista pública também há o 2025-00005 (FIRECE), de um fundo federal.
- **Treinamento: Fundo não cria programa.** Lá, "Gestor Repassador - Atos Preparatórios - nível 1" só
  pode ser dado a usuário de **Ente Federal, Ente Estadual/Distrital ou Empresa/Consórcio**, e nenhum
  dos 234 programas tinha um Fundo como repassador (196 de Ente Estadual, 36 de Ente Federal, 2 de
  Empresa/Consórcio).
- **Perfil que deixa o Fundo criar programa em produção: não confirmado.** A lista de perfis de
  produção para Fundo (`perfil/selecionavel?tipoUnidade=4`) também não tem o Gestor Repassador de Atos
  Preparatórios. Tem três que o treinamento não tem: "Gestor Repassador - Fundo Específico - Nível 1"
  (objetivo: "Realizar a gestão das Parcerias do tipo Fundo Específico"), "Gestor Repassador - GF -
  Gestor Financeiro OPP - Nível 1" e "Gestor Recebedor - Relatório de Execução - Nível 1". Produção tem
  ainda o tipo de instrumento "Fundo com Finalidade Específica" (código `FUNDO ESPECIFICO`).
- **Fundo não envia proposta** (nem no treinamento nem na lista de produção): "Gestor Recebedor - Atos
  Preparatórios" não vale para Fundo.
- **Emenda paga por um fundo** (ex.: SESAU, UO 20601 Fundo Estadual de Saúde): o repassador pode ser a
  secretaria ou o próprio fundo, se o vínculo do fundo existir e estiver habilitado. Qual usar é decisão
  do órgão: pergunte ao usuário. Com a secretaria como repassadora, o fundo só entra como código no
  campo Unidade Gestora (`programa-emenda/sei.md`, "Código orçamentário").
- Além disso, os perfis de Fundo servem ao **Fundo a Fundo**, a **Transferências Especiais** e aos
  pagamentos (**OPP**). Nos dois primeiros módulos o fundo recebe recursos da União.

O código da tela do programa já prevê programa de Fundo: a aba Contrapartida tem regra para
`programa.unidade.tipo == 4`.

## Dois "Fundo" diferentes

| Nome | Onde | O que é |
|---|---|---|
| ☰ > Cadastro > **Fundo** | `/ep-cadastro-web/cadastro/fundo/consulta` | Cadastro da unidade: CNPJ, ente a que pertence, usuários, mandatos. Tipo de unidade 4. Fica no mesmo módulo Cadastro da Esteira. |
| **Transferências Fundo a Fundo** | `fundos.transferegov.sistema.gov.br` | Outro sistema, com menus Programa, Plano de Ação, Termo de Adesão, Alteração de Vigência, Sub-rogação. Repasse de fundo federal para fundo estadual ou municipal (FNSP, Aldir Blanc etc.). Manuais em gov.br/transferegov, "Módulo Transferências Fundo a Fundo". **Não visto** no treinamento. |

Os perfis com "FaF" no nome são do segundo. Não confunda o "Programa" do Fundo a Fundo com o programa
da Esteira.

## Perfis que um usuário de Fundo pode receber

A tela do Fundo carrega a lista de `GET /ep/api/cadastro/perfil/selecionavel?tipoUnidade=4`. No
treinamento 3.2.0 eram 9:

- Cadastrador de Fundo - FaF - Nível 1
- Gestor Repassador - FaF - Nível 1 e Nível 2
- Gestor Recebedor - FaF - Nível 1 e Nível 2
- Gestor  Executor - Especiais - Nível 1 (com dois espaços no nome, como está no sistema)
- Gestor Recebedor - GF - Gestor Financeiro OPP - Nível 1
- Gestor Recebedor - GF - Ordenador de Despesas OPP - Nível 1
- Operador Recebedor - GF - Operador Financeiro OPP - Nível 1

Para Ente Estadual (`tipoUnidade=5`) a lista troca os perfis FaF de repassador e o Cadastrador de Fundo
por "Cadastrador de Ente Estadual/Distrital", "Gestor Repassador - Atos Preparatórios", "Gestor
Recebedor - Atos Preparatórios" e "Gestor Recebedor - Especiais". A tabela completa de perfil × tipo de
unidade está em `perfis.md`.

## Cadastro do Fundo

**Quem cadastra:** Cadastrador de Ente Federal, de Ente Estadual/Distrital, de Ente Municipal ou de
Fundo - FaF (tutorial oficial). No treinamento, o vínculo "ESTADO DE RORAIMA - G E R" via o botão
"Incluir" e podia editar os fundos ligados ao estado.

**Consulta** (`/ep-cadastro-web/cadastro/fundo/consulta`, aberta também no Acesso Livre, sem login):
filtros CNPJ do Fundo, Nome do Fundo, Situação do Cadastro, UF, Município, Esfera, Ente, CPF e Nome do
Usuário Vinculado ao Fundo. Tabela: CNPJ, Razão Social, Nome Fantasia, Ente, Ações. Detalhamento em
`/cadastro/fundo/detalhamento/<id>`, edição em `/cadastro/fundo/edicao/<id>`.

**Inclusão** ("Incluir"; passos do tutorial, telas não abertas no treinamento):

1. Pesquise antes, para não duplicar.
2. Com CNPJ: informe e clique "Buscar". Os dados da Receita vêm preenchidos e não se editam (IN002).
   Sem CNPJ: "Adicionar sem CNPJ" e preencha nome, endereço e os demais dados básicos.
3. **Vinculado a**: escolha a Esfera e o ente. O ente pode ser uma secretaria: no treinamento, o FESP/RR
   está ligado à Secretaria de Estado da Segurança Pública, e os outros fundos estaduais ao "ESTADO DE
   RORAIMA".
4. Complemento: Telefone, E-mail (e adicionais, opcionais) e **Fundamento Legal**, obrigatório, até
   4.000 caracteres.
5. Anexos, opcionais.
6. Abas **Usuários**, **Mandatos** e **Histórico**. "Salvar" fecha o cadastro.

Trocar o ente de um fundo já cadastrado dispara o aviso "Ao alterar o Ente os usuários que já foram
vinculados ao Fundo podem ficar inconsistentes. Deseja limpar os usuários deste Fundo?" (texto do
código, não visto na tela).

**Usuários do Fundo:** aba Usuários > "Incluir Usuário" abre o modal "Inclusão de Usuário" com duas
opções:

- **Usuário Vinculado ao Ente/Fundo**: um select com as pessoas que já têm vínculo no ente do fundo (no
  treinamento, 113 pessoas do Estado de Roraima).
- **Usuário Externo**: CPF e "Buscar na Receita".

Depois vêm cargo, e-mail, telefone e os perfis da lista acima, e "Confirmar". O usuário novo precisa
entrar uma vez no módulo Cadastro e aceitar o Termo de Uso para o perfil funcionar. No treinamento, o
passo seguinte ao select não foi visto: o "Confirmar" ficou desabilitado depois de escolher a pessoa
por script.

## Fundos de Roraima no treinamento

34 fundos com UF RR. Os 5 ligados ao estado, todos ativos e com Fundamento Legal preenchido:

| Fundo | Ente |
|---|---|
| FUNDO ESTADUAL DA CULTURA (FUNCULTURA), CNPJ 27.184.275/0001-89 | ESTADO DE RORAIMA |
| FUNDO ESTADUAL DO TRABALHO DE RORAIMA (FET/RR) | ESTADO DE RORAIMA |
| FUNDO PENITENCIARIO DO ESTADO DE RORAIMA (FUNPER) | ESTADO DE RORAIMA |
| FUNDO ESTADUAL DE SEGURANCA PUBLICA (FESP/RR) | SECRETARIA DE ESTADO DA SEGURANCA PUBLICA DE RORAIMA |
| SECRETARIA DE ESTADO DA EDUCAÇÃO E DESPORTO - SEED RR (cadastrada como fundo) | ESTADO DE RORAIMA |

Os usuários desses 5 fundos só têm perfis FaF. **Não há Fundo Estadual de Saúde** no treinamento. Os
outros 29 são de municípios (assistência social, saúde, cultura).

## "Fundo" em "Programa atende a"

O campo "Programa atende a" do programa usa a lista `TipoBeneficiario`, e ela tem **"Fundo"**
(código 8). Num programa de Ente Estadual a tela tira "Administração Pública Estadual ou do Distrito
Federal", mas deixa "Fundo". Como nenhum perfil recebedor da Esteira vale para Fundo, **não se viu** como
um fundo mandaria proposta. No treinamento, os 3 programas que marcam "Fundo" marcam junto quase todos
os outros tipos; nenhum é um caso real. Não marque "Fundo" num programa de emenda estadual sem o
usuário pedir.
