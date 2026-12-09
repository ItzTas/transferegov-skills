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

1. Cadastro > Ente Estadual/Distrital. Filtre por UF e abra a unidade (lápis) → aba **Usuários** → "+".
2. O modal "Inclusão de Usuário" mostra CPF e Nome em modo leitura. Como o CPF é informado antes do
   modal não foi visto: use `browser_snapshot`.
3. Preencha:
   - Cargo/Função
   - **E-mail Institucional** (obrigatório)
   - Telefone Institucional (`(99) 99999-9999`)
   - Perfil (digite parte do nome e clique "+" para cada perfil)
4. Perfis vistos: "Gestor Repassador - Atos Preparatórios - Nível 1 ( Intermediária )",
   "Gestor Recebedor - Atos Preparatórios - Nível 1 ( Intermediária )",
   "Cadastrador de Ente Estadual/Distrital...". **Pergunte qual perfil dar.** Não escolha pela
   semelhança do nome, porque perfil é permissão.
5. "Confirmar" → diálogo com os vínculos ativos do usuário → "Confirmar" → IN001.

CPF e e-mail são dados pessoais: use no formulário, mas não repita no relatório final além do
necessário.
