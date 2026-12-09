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
  Empresa/Consórcio). Um fundo de teste com usuário próprio confirmou: sem botão "Incluir" e ER021
  (seção "Teste" abaixo).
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

**Inclusão** (testada sem CNPJ no treinamento 3.2.0, em 09/12/2026; URL `/cadastro/fundo/edicao`):

1. Pesquise antes, para não duplicar.
2. A tela "Inclusão de Fundo" abre só com o campo CNPJ e os botões "Buscar dados na Receita Federal" e
   **"Incluir sem CNPJ"** (o tutorial chama de "Adicionar sem CNPJ"). Com CNPJ, os dados da Receita vêm
   preenchidos e não se editam (IN002).
3. Sem CNPJ, a aba **Dados Básicos** pede: Nome do Fundo, Logradouro, Número (opcional), Complemento
   (opcional), UF, Município (libera depois da UF), Bairro e CEP.
4. **Vinculado a**: escolha a Esfera ("Estadual/Distrital") e depois o ente. No vínculo "ESTADO DE
   RORAIMA - G E R" o select só ofereceu 3 unidades: ESTADO DE RORAIMA, SECRETARIA DE ESTADO DA
   SEGURANCA PUBLICA DE RORAIMA e SECRETARIA DE ESTADO DE CONVENIOS - SECONV. O FESP/RR do treinamento
   está ligado à secretaria de segurança; os outros fundos estaduais, ao "ESTADO DE RORAIMA".
5. Complemento: Telefone, E-mail (e adicionais, opcionais) e **Fundamento Legal**, obrigatório, até
   4.000 caracteres.
6. Anexos, opcionais. Limites: planilhas e documentos 60 MB, imagens 1 MB.
7. "Salvar". Sem usuário cadastrador vem o **AT023** do Cadastro ("Sem um usuário cadastrador
   ativo..."); "Sim" grava, com "(IN001) Inclusão realizado(a) com sucesso!", e volta para a consulta.
   O Fundo já nasce **Ativo**. Para achar o id, pesquise pelo nome.

As abas são Dados Básicos, Usuários e Mandatos na inclusão; o Histórico aparece depois de salvo.

Trocar o ente de um fundo já cadastrado dispara o aviso "Ao alterar o Ente os usuários que já foram
vinculados ao Fundo podem ficar inconsistentes. Deseja limpar os usuários deste Fundo?" (texto do
código, não visto na tela).

**Usuários do Fundo** (testado no treinamento 3.2.0):

1. Edição do Fundo > aba **Usuários** > botão **"Incluir Usuário"** (ícone ao lado da lista). Sem
   usuários, a tela mostra o AT005 ("Nenhum usuário está vinculado ao Fundo").
2. O modal "Inclusão de Usuário" tem dois rádios:
   - **Usuário Vinculado ao Ente/Fundo** (padrão): select "Usuário" com as pessoas que já têm vínculo
     no ente do fundo (no treinamento, 113 pessoas do Estado de Roraima).
   - **Usuário Externo**: CPF e "Buscar na Receita".
3. Escolha a pessoa e clique o **"Incluir Usuário" de dentro do modal**. Sem esse clique o "Confirmar"
   fica desabilitado.
4. O mesmo modal passa a mostrar CPF, Nome, Situação na Receita e do Vínculo (leitura), **Cargo/Função**
   (obrigatório), E-mail e Telefone Institucional (vêm preenchidos com os dados da pessoa) e a tabela
   **Perfis**: escolha no select "Perfil" e clique **"Adicionar"**, um perfil de cada vez.
5. "Confirmar" sem perfil dá ER013 + "(ER001) Perfil obrigatório(a)". Com perfil, abre "Confira os
   vínculos ativos do usuário: ... Deseja continuar?" > "Confirmar".
6. **Isso ainda não grava**: só valida (`POST /usuariovinculo/validar`) e põe a pessoa na lista. Grave
   com o **"Salvar"** da página: "(IN001) Alteração realizado(a) com sucesso!" (`PUT /fundo/<id>`).
   Diferente do Ente Estadual, em que o último "Confirmar" já grava (`cadastros/SKILL.md`).

O select de Perfil ofereceu 8 opções (todas com o sufixo "( Intermediária )"): Cadastrador de Fundo -
FaF, Gestor Executor - Especiais, Gestor Recebedor - FaF Nível 1 e 2, Gestor Recebedor - GF - Gestor
Financeiro OPP, Gestor Repassador - FaF Nível 1 e 2, Operador Recebedor - GF - Operador Financeiro OPP.
O "Ordenador de Despesas OPP", que está na lista da API, não aparece: ele é atribuído por conta bancária
(`gestao-financeira`).

O vínculo novo aparece na hora no avatar ("Selecione outro vínculo para operar:"), sem novo login. O
cartão "Seus Vínculos" da home é só uma lista; a troca é pelo avatar.

## Teste: o que um vínculo de Fundo faz na Esteira (treinamento)

Feito em 09/12/2026, versão 3.2.0, com o fundo fictício **"FUNDO DE TESTE TREINAMENTO"** (id 34026,
ligado ao ESTADO DE RORAIMA) e a conta repassadora de teste incluída nele como Cadastrador de Fundo -
FaF e Gestor Repassador - FaF - Nível 1. Ele continua lá e pode ser reusado em outros testes.

| O quê | Resultado no vínculo do Fundo |
|---|---|
| Menu ☰ | Cadastro (todos os itens), Programa, Gestão da Parceria > Parceria, Gestão Financeira > Analisar Classificação e Emitir Recibo do Incentivador, Execução > Relatório de Execução, Informações Gerenciais > Processamentos em Lote |
| Gerenciar Programa | Abre para consulta, **sem o botão "Incluir"** |
| URL direta `/atos-prep/programa/edicao` | Volta para a home com ER021 |
| `GET /ep/api/seguranca/auth/authorization/PROGRAMA_ATOS_INSERIR` | 403, ER021 |
| `GET /ep/api/seguranca/auth/authorization/PROPOSTA_ATOS_INSERIR` | 403, ER021 |
| `GET /ep/api/atos-prep/cadastros/tipos-instrumento?idUnidade=34026` | Lista vazia. Para o ESTADO DE RORAIMA (401): Convênio, Termo de Fomento, Transferências Especiais |

Conclusão: no treinamento, um Fundo não inclui programa por dois motivos, cada um suficiente sozinho:
nenhum perfil que ele pode receber tem `PROGRAMA_ATOS_INSERIR`, e não há parametrização de parceria
habilitada para ele. Em produção o FUNDES passou pelos dois (ver "Resposta curta"). O treinamento não
reproduz esse caso: não tem os perfis novos, e a conta de teste não pode habilitar parametrização (isso é
do Administrador da plataforma, `telas.md`).

Ao terminar um teste assim, volte a conta ao vínculo do estado pelo avatar.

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

Desde 09/12/2026 há também o **FUNDO DE TESTE TREINAMENTO** (id 34026, sem CNPJ, ligado ao ESTADO DE
RORAIMA), criado para os testes desta página. Ele não conta nos 34 acima.

## "Fundo" em "Programa atende a"

O campo "Programa atende a" do programa usa a lista `TipoBeneficiario`, e ela tem **"Fundo"**
(código 8). Num programa de Ente Estadual a tela tira "Administração Pública Estadual ou do Distrito
Federal", mas deixa "Fundo". Como nenhum perfil recebedor da Esteira vale para Fundo, **não se viu** como
um fundo mandaria proposta. No treinamento, os 3 programas que marcam "Fundo" marcam junto quase todos
os outros tipos; nenhum é um caso real. Não marque "Fundo" num programa de emenda estadual sem o
usuário pedir.
