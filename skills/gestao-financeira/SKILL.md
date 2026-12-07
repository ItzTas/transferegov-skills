---
name: gestao-financeira
description: Use when working in Transferegov.br / Esteira de Parcerias Gestão Financeira for a parceria - Extrato Bancário, Classificar Ingresso (doação, contrapartida, depositante), Analisar Classificação, Ordenadores de Despesas - OPP (OD-OPP), or OPP (Ordem de Pagamento da Parceria: incluir OPP por Pix ou boleto, Autorizar OPP GF, Autorizar OPP OD, Código do Lote, ER386).
---

# Gestão Financeira da parceria: extrato, ingressos e OPP

**REQUIRED BACKGROUND:** use `transferegov:transferegov` (login, regras de confirmação, `telas.md`, `erros.md`).

## Visão geral

Tudo fica em ☰ > Gestão Financeira. Telas, perfis, situações e mensagens: **`telas.md`** nesta pasta.

| Tarefa | Quem | Fase da parceria |
|---|---|---|
| Extrato Bancário | perfil não informado | Em Captação em diante |
| Classificar Ingresso | recebedor, pelo contexto (perfil não informado) | Em Captação |
| Analisar Classificação | repassador: Executor ou Gestor Repassador - Atos Preparatórios Nível I | Em Captação, depois da classificação |
| Ordenadores de Despesas - OPP | recebedor, perfil Cadastrador do módulo Cadastro | antes da 1ª OPP, por conta |
| Incluir OPP | recebedor: qualquer perfil OPP | Em Execução |
| Autorizar OPP GF / OD | recebedor: Gestor Financeiro - OPP / Ordenador de Despesas - OPP | depois da inclusão / do GF |

Ciclo: Em Elaboração > Em Análise > Aprovada/Rejeitada > Assinada > **Em Captação** (extrato,
classificação, análise) > **Em Execução** (OPP) > Em Prestação de Contas.

**Verificado:** só o menu e as URLs do treinamento 2.39.2. Fluxo e telas vêm de manuais antigos (v1.0
a 2.27.1): confira com `browser_snapshot`.

**OPP move dinheiro real.** Exige gov.br **nível ouro**, funciona só de segunda a sexta, das 07h00 às
19h30 de Brasília, e o OD ainda autoriza no banco até 20h de Brasília do mesmo dia. Em Roraima (UTC-4)
isso é **06h00 às 18h30** e **19h** locais. Confira com `TZ=America/Sao_Paulo date` e diga ao usuário o
horário local dele.

**GF e OD são pessoas diferentes** (o ER386 impede a mesma pessoa nos dois perfis). Um "pagar hoje"
precisa das duas: o GF autoriza, depois o OD entra com o login **dele** (outra sessão, ou outra aba com
`browser_tabs` + `isolatedContext`) e autoriza no sistema e no banco. Se o OD não estiver disponível hoje,
avise antes de incluir as OPPs.

## Passo 0: reúna os dados

Pergunte, **numa pergunta só**, o que faltar:

- Tarefa, código da parceria (`0000-00000000`) e vínculo.
- Classificar: conta, identificador e classificação de cada ingresso (Doação, Contrapartida...), valor
  se for repartir, CPF/CNPJ do depositante que o banco não informou.
- Analisar: ingressos, resultado, texto.
- OD-OPP: conta e representante legal a ativar.
- Incluir OPP: tipo (Pix Chave, Pix Copia e Cola, Pix Agência e Conta, Código de Barras), dados do
  favorecido, valor, descrição ligada ao item de despesa ou meta, anexos (NF, contrato) e onde estão
  (SEI: `transferegov:anexos-sei`).
- Autorizar: IDs das OPPs, favorecidos e valor total esperados.

CPF, chave Pix, conta e favorecido servem só para a tela: nunca grave em arquivo ou memória.

## Passos

1. **Selecionar a parceria.** ☰ > Gestão Financeira > item (ou URL de `telas.md`). Código da Parceria >
   "Pesquisar" > ícone em "Ações" (olho; pasta em versões antigas). Confira a faixa "Parcería
   selecionada: <código>".
2. **Extrato Bancário** (só consulta). Preencha ao menos um filtro (a conta já vem) > "Pesquisar". A
   lupa abre o lançamento e os sublançamentos.
3. **Classificar Ingresso.** Resumo (ingresso, valor, classificação) e "ok" antes do primeiro.
   - Depositante informado: "Classificação" no select da linha, marque as linhas, "Classificar
     selecionados".
   - Depositante "- -": lápis da linha > lápis do Depositante > CPF/CNPJ + **lupa** > "Confirmar";
     Classificação + Valor (R$) > "Adicionar Classificação" > "Salvar".
4. **Analisar Classificação** (repassador). Marque os ingressos > "Analisar Selecionados". No modal,
   confira o total e o alerta de depositante manual, escolha o resultado, preencha o texto.
   **Confirmação separada** antes de "Concluir Análise".
5. **Ordenadores de Despesas - OPP.** Conta > "Pesquisar" > toggle "OD-OPP" do representante. Ativar dá
   a alguém o poder de autorizar pagamentos: **confirmação explícita** citando conta e pessoa. Máximo 2
   por parceria; repita em cada conta.
6. **Incluir OPP.** Confira a hora (`TZ=America/Sao_Paulo date`); fora da janela, pare. "Incluir" > tipo > dados >
   "Próximo". Na etapa 3, compare o favorecido devolvido pelo sistema com o do usuário. Antes de
   "Salvar", mostre favorecido, valor e conta de débito e espere o "ok" **desta OPP**. Anote o ID
   (situação "Incluída").
7. **Autorizar OPP GF ou OD.** O gate mais forte do plugin:
   - Confira perfil e horário. Confira **quem** está logado: GF e OD são pessoas diferentes. O OD
     precisa autorizar no banco até 20h de Brasília hoje.
   - Marque **só** as OPPs combinadas. Nunca "selecionar todas". "Avançar".
   - Leia na conferência ID, favorecido, valor e "Valor Total". Divergiu do Passo 0: pare.
   - Peça confirmação **escrita** com IDs e total, ex. "autorizo as OPPs 101 e 102, total R$ 3.500,00".
     "ok", "pode seguir" ou confirmação anterior não valem. O mesmo para "Rejeitar" (final).
   - "Autorizar". OD: anote o "Código do Lote" do modal "Autorização Registrada" > "Fechar".
     A autorização no banco é **do usuário**, no app ou internet banking.

Excluir OPP (só em "Incluída") ou cancelar classificação ou análise: confirmação explícita citando o
item.

## Ao terminar, informe

- Parceria e tarefa
- Itens tratados (identificador ou ID, valor, situação final)
- Código do Lote e o prazo de 20h no banco
- Pendências

## Erros comuns

| Sintoma | Causa e correção |
|---|---|
| Item ausente do menu | Perfil ou vínculo sem acesso. Tente a URL; se não abrir, avise o usuário. |
| A URL abre e cai em "Gestão Financeira" (`/gestaofinanceira/home`) sem mensagem | Sem permissão: a API responde 403 e o sistema redireciona em silêncio (visto no treinamento com um vínculo de repassador em `/gestaofinanceira/extrato/consulta`). Diga ao usuário que o perfil não tem acesso; não repita. |
| ER386 ao ativar OD-OPP | O usuário já é GF-OPP. Escolha outro representante. |
| OPP "Recusada Banco// Motivo: expirada por tempo" | OD não autorizou no banco até 20h. Refaça desde a inclusão. |
| OPP rejeitada pelo banco por chave Pix | Favorecido mudou a chave. Inclua nova OPP. |
| Sem banner IN001 | Normal aqui: os sucessos vêm sem código. Confira a lista. |
