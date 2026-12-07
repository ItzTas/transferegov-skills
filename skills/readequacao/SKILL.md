---
name: readequacao
description: Use when a parceria's plano de trabalho must be changed or reviewed in Transferegov.br / Esteira de Parcerias - Readequação, Iniciar Readequação, Metas e Etapas, Cronogramas, Iniciar Análise, Encaminhar para Complementação, Concluir Análise, AT012, AT023 - or when registering an obra as Intervenção (aba Intervenções, Georreferenciamento, Enviar ao Obrasgov, ID Obrasgov.br, ER400).
---

# Readequação do plano de trabalho e intervenção (Obrasgov.br)

**REQUIRED BACKGROUND:** use `transferegov:transferegov` (login, regras de confirmação, `telas.md`, `erros.md`).
Campos, abas e mensagens desta skill: **`telas.md`** nesta pasta.

## Visão geral

Três tarefas, todas na edição de uma parceria (☰ > Gestão da Parceria > Parceria,
`/ep-atos-prep-web/atos-prep/proposta/consulta`):

| Tarefa | Quem | Situação da parceria | Fonte |
|---|---|---|---|
| A. Solicitar readequação | Recebedor/Proponente | Em Captação | manual 2.4.0 (fev/2025) |
| B. Analisar readequação | Repassador/Concedente | Em Captação, readequação enviada | manual 2.4.0 |
| C. Cadastrar intervenção e gerar o ID Obrasgov | Recebedor | Em Elaboração | manual 2.37.1 (out/2026) |

Ciclo: Em Elaboração > Em Análise > Aprovada/Rejeitada > Assinada > Em Captação > Em Execução > Em
Prestação de Contas. O manual de readequação cobre projetos de renúncia fiscal em captação. Readequação em
outra situação (ex. Em Execução) não está documentada: pare e pergunte.

Perfil exigido: os manuais de readequação não informam. Os perfis aceitos para intervenção estão em
`telas.md`.

**Onde fica na versão 2.39.2 (visto no treinamento):** Detalhamento da Parceria > aba **"Alterações"**
> sub-abas **"Readequação"** (`?aba=atosAlteracoes&subaba=readequacao`) e **"Ajuste no Plano de
Trabalho"** (`&subaba=ajustePlanoTrabalho`). A lista de readequações tem as colunas Código da
Readequação, Responsável pela Inclusão, Data e Hora da Inclusão, Data e Hora da Conclusão, Situação e
Ações. O resto do fluxo (incluir, analisar) vem dos manuais antigos e **não foi visto**: confira cada
tela com `browser_snapshot` e, se não bater com `telas.md`, pare e mostre ao usuário. "Ajuste no Plano
de Trabalho" é outro tipo de alteração, com a coluna "Exige assinatura?". Não o use no lugar da
readequação sem perguntar.

**Na parceria "Assinada" (treinamento 3.1.0)**, a sub-aba Readequação não tem botão de inclusão. O
Ajuste no Plano de Trabalho tem, e o fluxo inteiro foi visto:

1. Recebedor: "Novo Ajuste no Plano de Trabalho" abre "Iniciar Ajuste no Plano de Trabalho"
   (`/proposta/edicao/<id>/reprogramacao/ajuste-plano-trabalho`). A tela explica: "O Ajuste do Plano
   de Trabalho consiste em uma alteração operacional que permite ajustar metas, etapas, itens e o
   cronograma de desembolso." Campos: Responsável (Ente Recebedor/Proponente, leitura), "Ao final dos
   ajustes será necessário realizar assinatura?" (Sim/Não), Objetivo e Justificativa (5000 cada).
2. "Salvar" → "(IN001) Início do Ajuste do Plano de Trabalho realizado(a) com sucesso!". A parceria
   abre em `/proposta/edicao/<id>/reprogramacao` com a faixa "Em Alteração", "Alteração: Em
   Elaboração" e a tag "Ajuste do Plano de Trabalho". O plano fica editável; "Salvar" e "Enviar para
   Análise" (sem diálogo) levam a "Alteração: Em Análise (Proposta Aprovada e Plano de Trabalho
   Enviado para Análise)", com "Estornar Envio".
3. Repassador: Alterações > Ajuste no Plano de Trabalho lista o ajuste com código `<parceria>-001`,
   ações Editar, Visualizar e Cancelar. O "Editar" abre **outra aba do navegador**. Lá, aba Análise:
   "Iniciar Análise" (sem SEI), "Incluir Análise" com Técnica, Jurídica, Financeira e Mérito (sem
   Habilitação), fase "Plano de Trabalho", resultados Aprovada, Rejeitada e Complementação solicitada.
4. "Concluir Análise" (AT012) com Técnica e Financeira aprovadas: o ajuste fica "Concluída", com
   ações Visualizar e Publicar, e o plano da parceria passa a mostrar a mudança. "Publicar" abre
   "Incluir Publicação" (Documento Publicado, Data, Edição, Seção, Página, Link da Publicação,
   Anexos).

## Passo 0: reúna os dados

Peça ao usuário, **numa pergunta só**, o que faltar:

- Código da parceria (`AAAA-NNNNNNNN`), a tarefa (A, B ou C) e o vínculo certo (recebedor ou repassador).
- **A:** Objetivo e Justificativa; o que muda em Metas e Etapas (campos do item em `telas.md`) e em
  Cronogramas (referência `MM/AAAA`, origem, valor).
- **B:** resultado e parecer das análises Técnica e Financeira, responsáveis, anexos, e se a decisão é
  complementação ou conclusão.
- **C:** Nome do Projeto, datas previstas (cabem na duração do plano de trabalho), Investimento
  Previsto, Espécie, Meta Global, Eixo/Tipo/Subtipo, respostas Sim/Não com justificativas, coordenadas.

Não redija justificativa nem parecer por conta própria: leia o processo SEI indicado e mostre o
rascunho. O resultado da análise é decisão do usuário.

Mostre o resumo e espere o "ok". Ele cobre os "Salvar", "Confirmar", "Salvar Rascunho" e o "Iniciar
Análise". **Não** cobre os passos marcados **[confirmação separada]**.

## A. Solicitar readequação (recebedor)

1. ☰ > Gestão da Parceria > Parceria. "Código da Parceria" > "Pesquisar" > lápis "Editar". Na 2.39.2 o
   recebedor só viu "Visualizar": sem lápis, relate e pergunte.
2. Confira "Situação: Em Captação" e abra a aba "Readequação".
3. Avise que a parceria fica **bloqueada** para outros comandos até a readequação terminar (AT023).
   "Iniciar Readequação" > Objetivo, Justificativa > "Salvar" > "(IN001) Iniciar Readequação
   realizado(a) com sucesso!".
4. Plano de Trabalho > "Metas e Etapas": "Adicionar Meta"; pasta verde na meta adiciona etapa; "+"
   verde na etapa adiciona item. Cada modal fecha com "Confirmar". Depois, "Salvar" no rodapé.
5. "Cronogramas", se mudar o desembolso: Referência, Origem do Recurso, Valor > "Adicionar" > "Salvar".
6. Mostre as duas subabas ao usuário.
7. **[confirmação separada]** "Enviar para Análise". A mensagem de sucesso não está no manual: leia a tela.

## B. Analisar readequação (repassador)

1. Mesma consulta, lápis "Editar". O cabeçalho mostra "Readequação: Em Análise (Proposta Aprovada e
   Plano de Trabalho Enviado para Análise)".
2. Aba "Análise" > "Iniciar Análise". Enquanto não concluir, "Estornar Início" desfaz.
3. "+" (tooltip "Adicionar") > "Inclusão da Análise da Parceria": Tipo "Técnica", Resultado, Parecer,
   Responsáveis + "+" > "Salvar". Repita com "Financeira". As duas são obrigatórias.
4. Mostre a tabela de análises ao usuário.
5. **[confirmação separada]**, conforme a decisão do usuário:
   - "Encaminhar para Complementação" (diálogo **não visto**);
   - "Concluir Análise" > AT012 > "Sim" > "(IN001) Alteração realizado(a) com sucesso!". Trate como
     irreversível.
6. Confira na aba "Readequação": Situação "Aprovada".

## C. Intervenção e ID Obrasgov (recebedor)

1. Parceria "Em Elaboração" > lápis > aba "Intervenções" > "+".
2. "Dados Gerais": preencha; Eixo > Tipo > Subtipo > "+". Cada "Sim" pede justificativa.
3. "Georreferenciamento": Latitude e Longitude com vírgula e 5 casas (ex. `-15,62308`) > "+".
4. "Salvar Rascunho" **primeiro** (IN001).
5. **[confirmação separada]** "Enviar ao Obrasgov" > "(IN001) Envio ao Obrasgov da intervenção <Nome do
   Projeto> realizado(a) com sucesso!". "Identificador no Obrasgov" vira link com o ID.

"Cancelar Readequação" e qualquer lixeira (meta, etapa, item, análise, coordenada): confirmação
explícita citando o item.

## Ao terminar, informe

- Parceria e tarefa
- A: código da readequação (`<parceria>-NNN`) e situação
- B: análises (tipo, resultado) e a ação final
- C: Nome do Projeto e Identificador no Obrasgov
- Pendências e telas diferentes de `telas.md`

## Erros comuns

| Sintoma | Causa e correção |
|---|---|
| Sem aba "Readequação" | Na 2.39.2 ela é sub-aba de "Alterações". Se nem lá aparecer: situação errada ou perfil. Relate o que aparece; não improvise. |
| AT023 ao editar a parceria | Readequação em andamento. Termine ou cancele (com confirmação). |
| Sem "+" na aba Análise | Falta "Iniciar Análise". |
| "Concluir Análise" falha | Provável: falta a análise Técnica ou a Financeira (mensagem **não vista**). Leia a tela. |
| ER400 no envio ao Obrasgov | Datas da intervenção passam da duração do plano. Peça novas datas ao usuário. |
| "Enviar ao Obrasgov" desabilitado | Lista vazia ou rascunho não salvo. |
| Checkbox não marca | O `<label>` cobre a caixa: clique no rótulo. |
