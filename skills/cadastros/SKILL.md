---
name: cadastros
description: Use when Transferegov.br / Esteira de Parcerias returns ER039 ("CNPJ não consta no cadastro de Unidades da Esteira de Parcerias") or an OSC / entidade do Terceiro Setor seems missing there (never register it: the OSC must self-register), or when a user (usuário, perfil, vínculo) must be added to an Ente Estadual such as a secretaria.
---

# Cadastros na Esteira: OSC fora da Esteira e usuários do ente

**REQUIRED BACKGROUND:** use `transferegov:transferegov` (login, regras de confirmação, `telas.md`, `erros.md`).

Cadastro de **Fundo** (ex.: fundo estadual) e os perfis que um usuário de fundo pode ter:
`transferegov/fundos.md`.

## OSC fora da Esteira (ER039 ou AT001): NÃO cadastre

**Nunca cadastre OSC no Terceiro Setor**, nem com o "ok" do usuário, nem se o vínculo tiver o perfil de
cadastrador. Quem se cadastra é a **própria OSC**, pelo "Autocadastro" (Cadastro > Demais Instituições >
Autocadastro). O cadastro feito pelo concedente põe na Esteira dados que só a OSC pode declarar (contato,
representante, Objeto do Estatuto), e o usuário considera isso um perigo.

O ER039 significa que o CNPJ não existe **dentro da Esteira**. Estar ativo na Receita não basta, e
consultar Receita, SEI ou painéis não muda nada.

O que fazer:

1. **Confirme** que a OSC não está na Esteira: Cadastro > Demais Instituições > Terceiro Setor
   (`/ep-cadastro-web/cadastro/terceiro-setor/consulta`). "Filtrar" abre os filtros; preencha "CNPJ do
   Terceiro Setor" e clique "Pesquisar". Sem cadastro, aparece "(AT001) Nenhum resultado encontrado". Só
   consulte: **não clique em "Incluir"**.
2. **Confira o CNPJ** no Cartão CNPJ da Receita que está no processo SEI (razão social e situação), para
   não pedir o cadastro de um CNPJ errado.
3. **Pare e avise o usuário**: CNPJ, razão social e que a OSC precisa fazer o Autocadastro.
4. **O programa pode seguir em rascunho sem o beneficiário** (abas Dados, contas, requisitos, anexos).
   Quando a OSC aparecer na consulta, inclua o beneficiário pela lupa do CNPJ e salve o rascunho.

## Incluir usuário num Ente Estadual

Testado no treinamento (versão 3.2.0, 11/12/2026), incluindo a própria conta numa secretaria:

1. Cadastro > Ente Estadual/Distrital. Filtre por UF e abra a unidade (lápis) → aba **Usuários** →
   "+" ("Incluir Usuário").
2. O modal "Inclusão de Usuário" começa só com o campo **CPF** e uma lupa ("Buscar informações na
   Receita Federal"). A lupa preenche Nome e Situação do Vínculo e abre o resto do formulário.
3. Preencha os três campos, que são **todos obrigatórios** (sem eles a validação devolve ER001 para
   cada um):
   - Cargo/Função
   - E-mail Institucional
   - Telefone Institucional (`(99) 99999-9999`)
4. Perfis: escolha no select "Perfil" e clique **"Adicionar"**, um perfil por vez. No treinamento o
   select ofereceu 9 perfis, todos com o sufixo "( Intermediária )":
   - Cadastrador de Ente Estadual/Distrital - Nível 1
   - Gestor Executor - Especiais - Nível 1
   - Gestor Recebedor - Atos Preparatórios - nível 1
   - Gestor Recebedor - Especiais - Nível 1
   - Gestor Recebedor - FaF - Nível 1 e Nível 2
   - Gestor Recebedor - GF - Gestor Financeiro OPP - Nível 1
   - Gestor Repassador - Atos Preparatórios - nível 1
   - Operador Recebedor - GF - Operador Financeiro OPP - Nível 1

   **Pergunte qual perfil dar.** Não escolha pela semelhança do nome, porque perfil é permissão.
5. "Confirmar" → diálogo "Confira os vínculos ativos do usuário: ... Deseja continuar?" → "Confirmar".
6. **Isso ainda não grava.** Só valida (`POST /usuariovinculo/validar`) e põe a pessoa na lista. Grave
   com o **"Salvar"** da página: "(IN001) Alteração realizado(a) com sucesso!" (`PUT
   /enteestadual/<id>`). Junto pode vir o aviso **AT016**, que fala de usuários antigos da unidade sem
   cargo, e-mail ou telefone. Ele não impede a gravação.
7. O vínculo novo aparece na hora no avatar ("Selecione outro vínculo para operar:"), sem novo login.

### Quem consegue incluir usuário em qual unidade

O perfil "Cadastrador de Ente Estadual/Distrital" vale para o **Estado e todas as unidades filhas
dele**, e não só para a unidade do próprio vínculo. Isso foi testado no treinamento em 11/12/2026:

- **Na lista:** no vínculo "ESTADO DE RORAIMA - G E R", a consulta (`GET /ep/api/cadastro/enteestadual`,
  campo `permissoesOperacoes`) trouxe `EDITAR` e `EDITAR_USUARIO` para as 3 unidades de RR: o
  Estado, a SECONV e a SESP. Para as unidades de outros estados trouxe só `DETALHAR`.
- **Na inclusão:** a conta se incluiu na SESP, onde não tinha vínculo, como Gestor Repassador. Depois
  trocou para o vínculo novo e teve o botão "Incluir" de programa (`PROGRAMA_ATOS_INSERIR`).
- **Também sai cadastrador:** o select de perfis inclui o "Cadastrador de Ente Estadual/Distrital".

Então quem é cadastrador no vínculo do Estado pode se cadastrar sozinho numa secretaria dele. Isso
não foi confirmado em produção.

A conta repassadora de teste ficou no treinamento com esse vínculo na SESP (id 5802, Gestor
Repassador, cargo "Teste de treinamento"). Pode ser reaproveitado em outros testes.

Ter o vínculo **não basta para lançar um programa**. A unidade também precisa estar parametrizada
para o tipo de instrumento. No treinamento, `tipos-instrumento?idUnidade=5802` (SESP) veio vazio, e o
do Estado (401) trouxe Convênio, Termo de Fomento e Transferências Especiais.

CPF e e-mail são dados pessoais: use no formulário, mas não repita no relatório final além do
necessário.
