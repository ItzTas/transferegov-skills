---
name: cadastros
description: Use when Transferegov.br / Esteira de Parcerias returns ER039 ("CNPJ não consta no cadastro de Unidades da Esteira de Parcerias"), when an OSC / entidade do Terceiro Setor must be registered there, or when a user (usuário, perfil, vínculo) must be added to an Ente Estadual such as a secretaria.
---

# Cadastros na Esteira: OSC (Terceiro Setor) e usuários do ente

**REQUIRED BACKGROUND:** use `transferegov:transferegov` (login, regras de confirmação, `telas.md`, `erros.md`).

Cadastro de **Fundo** (ex.: fundo estadual) e os perfis que um usuário de fundo pode ter:
`transferegov/fundos.md`.

## Cadastrar OSC no Terceiro Setor (resolve ER039)

O ER039 significa que o CNPJ não existe **dentro da Esteira**. Estar ativo na Receita não basta.
Consultar Receita, SEI ou painéis não muda nada: o que resolve é este cadastro.

1. Confira se o vínculo ativo tem permissão de cadastro. No catálogo de perfis do treinamento, **só o
   "Cadastrador de Terceiro Setor - Nível 1" tem "Inserir" em Terceiro Setor**; o Gestor Repassador não
   tem (`transferegov/perfis.md`). Na reunião de referência, quem cadastrou era administrador. A própria OSC
   também pode se cadastrar pelo "Autocadastro". Se faltar permissão, pare e diga isso ao usuário.
   O módulo de Cadastro (`/ep-cadastro-web/`) é outro app. Se ele pedir login de novo, o usuário
   entra pelo gov.br como antes.
2. Menu ☰ > Cadastro > Demais Instituições > Terceiro Setor
   (`/ep-cadastro-web/cadastro/terceiro-setor/consulta`). Pesquise pelo CNPJ. Se já existir, **não**
   cadastre de novo: volte e pesquise o CNPJ outra vez no modal do beneficiário.
3. "Incluir" e informe o CNPJ. Esse passo não foi visto em detalhe, então use `browser_snapshot`. Os
   dados da Receita (razão social, CNAE, endereço) vêm preenchidos e não são editáveis (IN002).
4. Peça ao usuário o que o sistema não traz. Mostre o resumo e espere um "ok" **específico para a OSC**
   antes de salvar, mesmo que já exista um "ok" geral da tarefa: o Objeto do Estatuto só é lido aqui.
   Itens a pedir:
   - Telefone e E-mail (obrigatórios no Complemento)
   - **Área(s) de Atuação**: select com busca e múltipla seleção, ex. "08.2 - Difusão Cultural", e
     depois "+"
   - **Objeto do Estatuto Social** (obrigatório): copie do estatuto. Se estiver no SEI, leia de lá com o
     MCP do SEI. Não resuma nem invente.
   - Anexo (ex. estatuto), opcional: veja `transferegov:anexos-sei`. Imagens têm limite de **1 MB**.
5. "Salvar" → "(IN001) Inclusão realizado(a) com sucesso!".
6. Volte ao modal "Incluir Beneficiário Parlamentar" e clique de novo na lupa do CNPJ. Não precisa
   fechar o modal: o resultado aparece na hora.

Depois de salvar, é normal aparecer:
- **AT018**: mandato da OSC não cadastrado.
- Representante com vínculo **"Pendente"** na aba Usuários.

Nenhum dos dois impediu incluir o beneficiário nem disponibilizar o programa. Registre como pendência
para o usuário e não tente resolver sem pedido.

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
