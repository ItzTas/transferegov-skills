---
name: transferegov
description: Use when operating Transferegov.br / Esteira de Parcerias (parcerias.transferegov.sistema.gov.br or the training environment tre-siconv) through a browser or Playwright - logging in with gov.br, finding a menu or screen, reading an error code like ER039, ER148, ER001, AT001, AT008, asking which profile a user or a Fundo (fundo estadual, fundo a fundo) can have, or before any save, enviar, disponibilizar or autorizar action there. Covers state-level (estadual) emendas parlamentares.
---

# Transferegov: navegação e regras de operação

## Visão geral

O sistema certo é a **Esteira de Parcerias**: `https://parcerias.transferegov.sistema.gov.br`.
**Não** é o antigo SICONV/"Discricionárias" (`discricionarias.transferegov...`, `Principal.do`). Menus,
URLs e códigos de erro do SICONV não valem aqui.

Estados também usam a Esteira para as **próprias** emendas parlamentares estaduais. Roraima usa:
a SECULT está cadastrada como Ente Estadual, e o normativo do instrumento é o "Termo de Fomento / Decreto
Estadual nº 40.317-E, de 24 de março de 2026". Não questione se o estado "aderiu". Isso já está
resolvido. Esse decreto vale só para Termo de Fomento com OSC: convênio com município tem outro
instrumento e outro normativo.

Os módulos são apps separados no mesmo domínio:

| Módulo | Caminho base | O que tem |
|---|---|---|
| Atos Preparatórios | `/ep-atos-prep-web/atos-prep/` | Programa, Parceria (propostas), Parlamentar Estadual, Relatório de Execução |
| Cadastro | `/ep-cadastro-web/cadastro/` | Ente Estadual, Terceiro Setor (OSC), Usuário, Perfil |
| Gestão Financeira | `/gestaofinanceira/` | Extrato, Classificar Ingresso, OPP, Cadastro Bancário |

Telas, campos e URLs exatos: **`telas.md`**. Códigos de mensagem: **`erros.md`**. O que cada perfil de
usuário pode fazer: **`perfis.md`** (antes de dizer "não tem permissão", confira lá qual perfil tem).
Fundo (cadastro, perfis, programa com fundo repassador, diferenças entre treinamento e produção):
**`fundos.md`**.

## Ciclo de vida e qual skill usar

| Fase | Quem | Skill |
|---|---|---|
| Programa de emenda, parlamentar, beneficiário, Disponibilizar | Repassador | `transferegov:programa-emenda` |
| OSC fora da Esteira (só consultar e avisar, nunca cadastrar), usuário do ente | Repassador/administrador | `transferegov:cadastros` |
| Proposta (Em Elaboração → Em Análise) | Recebedor (OSC) | `transferegov:proposta` |
| Análise da proposta (Iniciar Análise, parecer, complementação, conclusão) | Repassador | `transferegov:analise-proposta` |
| Readequação do plano, intervenção/Obrasgov | Recebedor pede, repassador analisa | `transferegov:readequacao` |
| Extrato, ingresso, OPP | Ambos, por perfil | `transferegov:gestao-financeira` |
| Relatório de Execução | Proponente envia, concedente analisa | `transferegov:relatorio-execucao` |
| Códigos de despesa, unidades | Quem preenche o plano | `transferegov:listas` |
| Documentos vindos do SEI | Quem anexa | `transferegov:anexos-sei` |

Situações de uma parceria: Em Elaboração, Em Análise, Aprovada, Rejeitada, Assinada, Em Captação,
Em Execução, Em Prestação de Contas, Inativa.

## Login e sessão

1. Abra `https://parcerias.transferegov.sistema.gov.br/ep-atos-prep-web/home` com o Playwright.
2. Clique em "Entrar com gov.br". **Quem faz o login é o usuário**, na janela do Playwright: CPF, senha,
   2FA e **CAPTCHA** (o gov.br pode mostrar hCaptcha). Nunca tente resolver CAPTCHA. Só digite senha se
   o usuário pedir, e nunca grave senha em arquivo.
3. Espere o usuário avisar que entrou. Confira com `browser_snapshot` se o cartão "Seus Vínculos" apareceu.
4. **Vínculo:** à direita do breadcrumb aparece a unidade ativa. **Confira a cada login**: o mesmo usuário
   pode entrar num vínculo diferente do da última vez. Se não for a unidade da tarefa, troque pelo
   avatar → "Selecione outro vínculo para operar:". Vínculo errado dá **ER021** ao abrir uma parceria de
   outra unidade. Confira de novo **logo antes de criar** um programa, uma proposta ou outro cadastro
   (antes do "Incluir"). Depois de um novo login ou de uma troca, o vínculo pode ser outro. Se não for a
   unidade da tarefa, troque pelo avatar. Se ela não estiver na lista de vínculos, pare e pergunte.
5. **Sessão expira.** Ao lado da unidade há um relógio em contagem regressiva (~20 min). Se a página
   voltar a mostrar "Entrar com gov.br", peça novo login e retome do último passo salvo. Não refaça o
   que já salvou: confira antes na tela de consulta.

## Ambiente de treinamento

Para ensaiar um fluxo ou ver uma tela antes de mexer em produção:

- Entrada: `https://tre.cadastro.transferegov.sistema.gov.br/ep-cadastro-web/home`. Depois do login, o
  domínio vira `https://tre-siconv.estaleiro.serpro.gov.br` com os **mesmos caminhos** de produção.
- Login pelo gov.br de homologação (`sso.staging.acesso.gov.br`), com hCaptcha e contas de teste que o
  usuário fornece. É instável: "Sistema indisponível no momento... (ERL0004800)" se resolve tentando de
  novo depois de alguns minutos.
- Mesmo no treinamento, pergunte antes de gravar e use nomes fictícios. Os dados são compartilhados com
  outros usuários do treinamento.
- Para usar duas contas ao mesmo tempo (repassador e recebedor), abra a segunda numa aba com
  `browser_tabs` + `isolatedContext`.
- A versão aparece ao lado do logo. Em 03/12/2026 o treinamento passou da 2.39.2 para a 3.1.0 no meio
  de uma sessão, e por um tempo cada aba mostrou uma versão. Anote a versão junto do que testar.

## Menu lateral (☰)

- **Cadastro**: Ente Federal · Ente Estadual/Distrital · Ente Municipal · Fundo · Colegiado ·
  Demais Instituições › (Empresa ou Consórcio · **Terceiro Setor** · Pessoa Física · Autocadastro) ·
  Perfil · Usuário
- **Programa** → Gerenciar Programa
- **Gestão da Parceria**: Parceria (propostas) · Publicação em Lote · Domicílio Bancário ·
  **Parlamentar Estadual**
- **Gestão Financeira**: Classificar Ingresso · Extrato Bancário · Emitir Recibo do Incentivador, e,
  conforme o perfil, Analisar Classificação · Gerar DBF · Ordenadores de Despesas - OPP · OPP ·
  Autorizar OPP GF · Autorizar OPP OD
- **Execução**: Relatório de Execução
- **Informações Gerenciais**: Processamentos em Lote
- **Administrativo**: Parlamentar Federal · Cadastro Bancário

**O menu muda com o perfil e o vínculo.** Se o item não estiver no menu, use o campo "Filtrar" do topo do
menu ou a URL direta de `telas.md`. Se a URL também não abrir, o perfil não tem permissão: diga isso ao
usuário.

## Regras de segurança (valem para todas as skills do plugin)

| Ação | Regra |
|---|---|
| Consultar, pesquisar, abrir detalhamento | Livre. |
| **Primeira vez** de uma ação de escrita (um tipo de cadastro, tela ou fluxo que ainda não foi feito com este usuário, mesmo que uma skill ensine) | Pare **antes de abrir o formulário** e peça permissão para aquela ação, dizendo o que vai gravar e onde. Um "ok"/"pode começar" da tarefa não cobre a primeira vez de uma ação nova. Na dúvida se já foi feita, trate como primeira vez. |
| **Cadastrar OSC no Terceiro Setor** | **Nunca**, nem com pedido ou "ok". A própria OSC faz o Autocadastro (`transferegov:cadastros`). |
| Incluir/Salvar/Salvar Rascunho | Siga o **modo de confirmação** combinado no início da tarefa (seção abaixo). **Exceção:** cada OPP (pagamento) tem o seu próprio "ok" antes de salvar (`transferegov:gestao-financeira`). |
| **Disponibilizar** (programa) | **Nunca clique.** Quem clica "Disponibilizar" e o "Sim" do AT008 é o usuário, nem com "ok" ou pedido direto. Deixe o programa salvo, peça que ele clique e espere ele avisar (`transferegov:programa-emenda`, passo 8). Depois do primeiro save, o rodapé do programa mostra "Disponibilizar" **ao lado** de "Salvar Rascunho": clique o save só pelo nome exato (`getByRole('button', {name: 'Salvar Rascunho', exact: true})`, conferindo que há um único botão), nunca por posição, cor, ref antiga ou "o último botão do rodapé". |
| **Enviar para Análise**, **Iniciar Análise**, **Encaminhar para Complementação**, **Concluir Análise**, aprovar/rejeitar, **Enviar ao Obrasgov**, **autorizar OPP** | **Sempre** pare e peça confirmação explícita, separada, para aquele item, mesmo com um "ok" geral. São ações que publicam, tramitam ou movem dinheiro, e várias não têm volta. "Faz rápido" ou "pode seguir" não autoriza. |
| Excluir, estornar, cancelar | Confirmação explícita, citando o item. |
| Validação do sistema | Nunca contorne com `browser_evaluate` ou JS. Erro = corrija o dado ou pare e pergunte. |

### Modo de confirmação das gravações

Se a tarefa tem **mais de uma gravação**, pergunte antes da primeira qual modo o usuário quer:

- **Item por item** (padrão, e o que vale se ele não responder): preencha o formulário, **pare antes do
  "Salvar"**, mostre a tela preenchida (`browser_take_screenshot` ou os valores lidos dos campos) e espere
  o "ok" daquele item. Só então salve e confira o IN001.
- **Lista única:** mostre a lista completa do que vai gravar, espere um "ok" e grave tudo.
- **Rascunho livre:** o usuário pode dizer que "Salvar Rascunho" não precisa de "ok" (rascunho não
  publica nada e pode ser editado depois). Aí salve o rascunho sempre que terminar uma aba ou antes de
  sair da tela, sem perguntar, e mostre o que foi salvo para ele validar. Continua proibido clicar
  "Disponibilizar", e as ações da linha "Enviar para Análise..." da tabela acima continuam pedindo
  confirmação.

"Pode fazer", "adiciona os outros" e parecidos aprovam **o conteúdo**, não trocam o modo. Se o usuário
disse que quer confirmar antes de gravar, é item por item, com a tela preenchida, mesmo que a lista já
tenha sido aprovada.

**Gravação sem volta para o perfil → só item por item.** Antes de gravar, veja se a lista tem
"Editar"/excluir para o perfil ativo. Se não tem (ex.: Parlamentar Estadual, em que nenhum perfil exclui
e alguns nem editam), não ofereça a lista única.

**Script de gravação em lote** (`browser_run_code_unsafe` preenchendo e salvando vários registros): só
no modo lista única, só com os itens já aprovados e nunca com um item que tenha pergunta pendente ao
usuário. O script roda até o fim sem esperar resposta. Uma pergunta feita no chat durante a execução
chega tarde demais.

## Trabalhando com o Playwright aqui

- Use `browser_snapshot` antes de cada clique. Os rótulos de `telas.md` são os nomes acessíveis.
- **Salve o rascunho antes de sair da tela.** Em qualquer cadastro (programa, proposta, plano de
  trabalho, OSC, relatório), antes de trocar de aba, clicar "Voltar", abrir outro item do menu ☰ ou
  navegar por URL, clique "Salvar Rascunho" (ou "Salvar", se a tela só tiver esse botão) e espere o
  IN001. Não conte com o sistema para avisar que há dados não salvos. Essa gravação segue o modo de
  confirmação: se o usuário ainda não deu o "ok", peça antes de sair. Nunca saia da tela com dados
  preenchidos e não salvos.
- **Salve cedo, por causa da sessão.** A sessão cai em ~20 minutos e, ao clicar "Salvar Rascunho"
  depois disso, a página vai para o login do gov.br e **tudo o que estava preenchido se perde**. Em
  04/12/2026 a aba Dados de um programa, com 6 anexos, se perdeu assim. Olhe o relógio ao lado da
  unidade antes de começar uma aba longa, e salve assim que os campos obrigatórios estiverem
  preenchidos.
- **Carregamento:** muitas telas mostram "Carregando" depois de abrir. Use
  `browser_wait_for` com `textGone: "Carregando"` antes de ler a tela.
- **Checkbox:** o rótulo cobre a caixa (padrão visual gov.br). Clique no rótulo (`label[for=...]`) ou
  no texto; clicar na caixa dá timeout.
- **Iframe:** algumas páginas rodam dentro de iframe e seletores CSS de página não acham os elementos.
  Use as refs do snapshot.
- Campos com **lupa** (Código do Parlamentar, CNPJ) só valem depois de clicar na lupa e o sistema
  carregar o resultado.
- Selects pesquisáveis: clique no combobox, depois na `option`. Antes de escolher, leia as opções: elas
  mostram o que o programa ou o perfil permite.
- Toda gravação em Atos Preparatórios e Cadastro mostra um banner "(IN001) ... realizado(a) com
  sucesso!". Sem esse banner, **não** considere salvo. Na Gestão Financeira os sucessos vêm sem código:
  leia o texto e confira a situação na lista. Mensagens com código: procure em `erros.md`.
- **Nem toda ação irreversível tem diálogo do sistema.** "Disponibilizar" (que só o usuário clica) mostra
  o AT008, mas "Enviar para Análise" e "Estornar Envio" da proposta executam no primeiro clique. A confirmação com o usuário
  é sempre do agente, **antes** do clique; não conte com o sistema para perguntar.

## Erros comuns

- Inventar menus do SICONV ("Programas > Consultar Programas", "Beneficiários Específicos"). Use `telas.md`.
- Procurar o beneficiário antes de a OSC existir em Cadastro > Terceiro Setor (dá ER039). Veja
  `transferegov:cadastros`.
- Cadastrar OSC no Terceiro Setor. Nunca: quem se cadastra é a própria OSC, pelo Autocadastro.
- Trocar de aba ou de tela com dados preenchidos e não salvos. Salve o rascunho antes (seção do
  Playwright acima).
- Tratar "Salvar Rascunho" como fim do trabalho. Programa só recebe propostas depois de Disponibilizar;
  proposta só tramita depois de "Enviar para Análise".
- Seguir um manual oficial antigo ao pé da letra. Os manuais publicados são de versões de 2024-2025; a
  tela da versão atual pode ser diferente. Na dúvida, vale o que a tela mostra.
