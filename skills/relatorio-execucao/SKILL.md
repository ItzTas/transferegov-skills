---
name: relatorio-execucao
description: Use when a Relatório de Execução must be sent or analyzed in Transferegov.br / Esteira de Parcerias - parceria "Em Execução", ☰ Execução > Relatório de Execução, Período de Referência, anexos, "Enviar para Análise", "Iniciar Análise", parecer, "Concluir Análise", "Enviar para Complementação" - or when a programa needs tipos de anexo for Relatório de Execução in Configuração de Anexos.
---

# Relatório de Execução: envio (proponente) e análise (concedente)

**REQUIRED BACKGROUND:** use `transferegov:transferegov` (login, regras de confirmação, `telas.md`, `erros.md`).

## Visão geral

O recebedor envia conjuntos de documentos (cada um é um "Relatório de Execução") e o repassador
analisa cada envio e registra parecer. No ciclo (Em Elaboração > Em Análise > Aprovada/Rejeitada >
Assinada > Em Captação > **Em Execução** > Em Prestação de Contas), isso acontece em Em Execução.

| Quem | Perfil (texto do manual) | Faz |
|---|---|---|
| Repassador/concedente | "Gestor Repassador - Relatório de Execução - nível 1" | A: tipos de anexo no programa (uma vez). C: análise. |
| Recebedor/proponente (OSC) | "Gestor Recebedor - Relatório de Execução - nível 1" | B: inclui e envia os relatórios. |

Pré-condições: parceria "Em Execução" e programa com tipos de anexo de Relatório de Execução (passo A).
Pode haver vários relatórios parciais, cada um com seu Sequencial (001, 002...).

**Verificado no treinamento (2.39.2):** só o menu e a URL da consulta. As telas vêm dos manuais
(v2.27.1): confira com `browser_snapshot` e relate diferenças em relação a `telas.md` desta pasta.

## Passo 0: reúna os dados

Peça ao usuário, **numa pergunta só**, o que faltar:

| Tarefa | Dados |
|---|---|
| A. Configurar programa | Código do Programa (`0000-00000`); para cada tipo: nome, funcionalidade e se é obrigatório. |
| B. Enviar relatório | Código da Parceria (`0000-00000000`); Período de Referência (início e fim); parcial ou final; arquivos (em disco ou no SEI) com Tipo de Anexo e Descrição de cada um. |
| C. Analisar | Código da Parceria e Sequencial; Tipo de Análise (Física, Financeira ou as duas); Resultado da Análise; texto do Parecer (ou o processo SEI de onde tirar); coautores; anexos do parecer; desfecho (concluir ou pedir complementação). |

- **Resultado e parecer são decisão do usuário.** Não escolha o resultado nem redija parecer por conta
  própria; texto tirado do SEI, mostre antes de usar.
- Arquivos no SEI: `transferegov:anexos-sei`. Imagens até 1 MB; demais tipos até 60 MB.

Mostre o resumo e espere o "ok". Ele cobre os "Salvar"/"Salvar Rascunho" da tarefa, **não** os botões
de envio, conclusão ou estorno.

## A. Concedente: configurar o programa (uma vez por programa)

1. ☰ > Programa (`/ep-atos-prep-web/atos-prep/programa/consulta`): Código do Programa > "Pesquisar" >
   lápis. Sem lápis (programa "Disponibilizado"): pare e avise.
2. Aba "Configuração de Anexos" > "Tipos de Anexo": "Tipo" + funcionalidade + "+", um por documento;
   "Obrigatório" só se combinado. **Funcionalidade:** o manual se contradiz entre "Relatório de
   Execução" e "Análise Relatório de Execução"; use a que o usuário escolher.
3. "Salvar" (ou "Salvar Rascunho", se for esse o botão) e espere o IN001.

## B. Proponente: incluir e enviar

1. ☰ > Execução > Relatório de Execução (`/ep-atos-prep-web/atos-prep/relatorio-execucao/consulta`):
   "Código da Parceria" > "Pesquisar" > lápis. No treinamento (2.39.2), com uma só parceria em execução
   no vínculo, a consulta pulou direto para a tela da parceria:
   `/relatorio-execucao/parceria/<código sem hífen>` (ex. `202600000234`), título "Relatórios de Execução
   da Parceria", aba "Relatórios de Execução", filtro "Tipo" e colunas Sequencial / Período de Referência
   / Responsável pela Inclusão / Data e Hora da Inclusão / Tipo / Data e Hora da Conclusão / Situação /
   Ação. Confira em qual das duas telas você caiu.
2. Se a lista já tem um relatório "Em Elaboração" do mesmo período, edite esse (lápis).
3. "+" à direita > aba "Dados": "Período de Referência" (início e fim).
4. "Anexos (Opcional)" > "+" > modal "Anexo": arquivo, "Tipo de Anexo", "Descrição (Opcional)" >
   "Confirmar". Repita para cada arquivo.
5. "Salvar Rascunho" > IN001. Anote o Sequencial.
6. Mostre a tabela de anexos ao usuário e peça **confirmação explícita e separada** para enviar. Depois
   do envio os anexos não podem mais ser excluídos.
7. "Enviar para Análise" > "(IN001) Enviar para Análise realizado(a) com sucesso!". Diálogo AT: leia e
   relate antes de responder.

## C. Concedente: analisar

1. Mesma consulta do B: Código da Parceria > "Pesquisar" > lápis da parceria > lápis do Sequencial.
2. Aba "Dados": confira período e anexos (download só se o usuário pedir).
3. Aba "Análise" > "Iniciar Análise".
4. "+" > modal "Inclusão da Análise do Relatório de Execução": Tipo de Análise, Resultado da Análise,
   Parecer, Responsáveis pela Análise, Anexos > "Salvar".
5. Desfecho, sempre com **confirmação explícita e separada** citando parceria, Sequencial e resultado:
   - "Enviar para Complementação": devolve ao proponente.
   - "Concluir Análise": parecer conclusivo.
   - "Estornar Análise" e "Estornar Conclusão" desfazem etapas. Use só se o usuário pedir.

## Ao terminar, informe

- Código da parceria (ou do programa, no A), Sequencial, período e situação final
- Anexos incluídos ou tipos configurados; resultado e desfecho da análise (C)
- Mensagens novas (código e texto exatos), diferenças em relação a `telas.md` e pendências

## Erros comuns

| Sintoma | Causa e correção |
|---|---|
| "Execução > Relatório de Execução" não aparece | Tente a URL; se não abrir, falta o perfil. |
| Parceria não aparece ou não há "+" | Parceria fora de "Em Execução", ou programa sem tipo de anexo de Relatório de Execução. Só o concedente resolve (passo A). |
| "Tipo de Anexo" não lista o documento | Tipo não configurado no programa, ou com outra funcionalidade. Use "Outros" só se o usuário aceitar. |
| Sessão caiu antes do envio | Reabra o relatório "Em Elaboração" pelo lápis. Não inclua outro. |
| Relatório voltou com "Complementação solicitada" | Fluxo do proponente não documentado. Abra o relatório, tire `browser_snapshot` e relate antes de mexer. |
| Anexo errado depois do envio | Não dá para excluir. Avise o usuário; a correção passa pelo concedente. |
