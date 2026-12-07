---
name: analise-proposta
description: Use when a repassador/concedente must analyse a proposal received in Transferegov.br / Esteira de Parcerias - "Iniciar Análise", Número do Processo SEI (IN005), "Incluir Análise" (Habilitação, Técnica, Jurídica, Financeira, Mérito), parecer, Aprovada / Rejeitada / Complementação solicitada, "Encaminhar para Complementação", "Estornar Início", "Concluir Análise", or a parceria "Em Análise".
---

# Analisar proposta (repassador)

**REQUIRED BACKGROUND:** use `transferegov:transferegov` (login, vínculo, regras de confirmação, `erros.md`).

## Visão geral

Quem faz é o **repassador/concedente** (na emenda estadual, a secretaria dona do programa), no vínculo
dela. A proposta chega com Situação "Em Análise (Proposta Enviada para Análise)", depois de o recebedor
usar `transferegov:proposta`.

```
Enviada para Análise ──Iniciar Análise──> Proposta Em Análise ──Incluir Análise (1 ou mais)──┐
      ^ (Estornar Início volta)                                                              │
      │                                    Encaminhar para Complementação <──────────────────┤
      │                                    Concluir Análise ──> Aprovada / Rejeitada <───────┘
```

Tudo nesta skill foi testado no treinamento 2.39.2 com uma proposta fictícia: iniciar, registrar
análises, encaminhar para complementação, desfazer o encaminhamento, concluir com aprovação, concluir
com rejeição e estornar a conclusão. Perfil exigido: "Gestor Repassador - Atos Preparatórios - nível 1" (único com
"Realizar Análise"; ver `transferegov/perfis.md`).

## Passo 0: reúna os dados

Peça, **numa pergunta só**:

| Dado | Observação |
|---|---|
| Código da parceria | Formato `AAAA-NNNNNNNN`. |
| Número do processo SEI do repassador | Obrigatório para iniciar (IN005). Formato aceito no treinamento: `99999.000001/2026-01`. |
| Tipo(s) de análise | Habilitação, Técnica, Jurídica, Financeira, Mérito. Uma análise por registro ou várias marcadas juntas. |
| Resultado de cada análise | Aprovada, Rejeitada ou Complementação solicitada. Com o plano junto, há uma quarta opção: "Proposta Aprovada e Complementação do Plano de Trabalho Solicitada". **Quem decide é o usuário.** |
| Parecer (texto) | **Escrito ou aprovado pelo usuário.** Não redija parecer por conta própria; se o usuário pedir um rascunho, mostre e espere a aprovação do texto. |
| Responsáveis e anexos da análise | Normalmente o próprio usuário já vem listado como responsável. |

## Passos

1. **Login e vínculo.** O vínculo ativo tem que ser o do repassador dono do programa. Sem isso, a
   parceria dá **ER021** ("Você não tem permissão para acessar este recurso.").
2. **Abra a parceria para edição.** ☰ > Gestão da Parceria > Parceria, pesquise o código, **lápis**
   ("Editar"), ou direto `/ep-atos-prep-web/atos-prep/proposta/edicao/<id>`. O olho ("Visualizar") abre
   só leitura. Leia a aba **Proposta** (Dados Básicos, Participantes, anexos) antes de analisar.
3. **Aba "Análise" > "Iniciar Análise".** Abre o diálogo "Informe o Número do Processo SEI" com o aviso
   IN005. Preencha e "Salvar". O "Salvar" pode demorar alguns segundos: espere o banner "(IN001) Edição
   do Número do Processo SEI realizado(a) com sucesso!" antes de clicar de novo. Situação: "Em Análise
   (Proposta Em Análise)". **Depois disso o recebedor não consegue mais usar o "Estornar Envio".**
   Num segundo início (depois de um estorno ou de uma complementação), o sistema não pede o número
   SEI de novo.
4. **"Incluir Análise"** (modal "Inclusão da Análise da Parceria"): Tipo de Análise (checkboxes; clique
   no rótulo), Fase da Análise (leitura, "Proposta"), Resultado da Análise, Parecer (5000), Responsáveis
   pela Análise, Anexos (Opcional). Mostre ao usuário o que vai gravar e espere o "ok". "Salvar" →
   "(IN001) Inclusão realizado(a) com sucesso!" e a linha aparece no "Histórico de Análises".
5. **Decidir o próximo passo** (confirmação **explícita e separada** para cada um):
   - **Encaminhar para Complementação**: o sistema pergunta "(AT003) A parceria <código>, será(ão)
     enviada para complementação. Deseja continuar?" → "Sim". Situação: "Em Análise (Proposta Enviada
     para Complementação)".
   - **Concluir Análise**: o sistema pergunta "(AT012) A análise será concluída. Deseja continuar?" →
     "Sim". Antes, o programa pode exigir certos tipos: sem eles dá **ER090** ("Para concluir a análise
     é necessário registrar a(s) análise(s) na(s) fase(s): Proposta (Análise Financeira) com resultado
     Aprovada ou Rejeitada."); registre o tipo pedido e conclua de novo. Com análises aprovadas, a
     situação vira "Em Análise (**Proposta Aprovada e Plano de Trabalho Enviado para Elaboração**)",
     aparecem as abas Plano de Trabalho e Dados Bancários e o rodapé passa a ter só "Estornar Conclusão
     da Análise". A vez passa ao recebedor (plano de trabalho, em `transferegov:proposta`). Se o
     plano veio junto com a proposta (programa sem dispensa), a Fase da Análise é "Proposta e Plano
     de Trabalho" e a conclusão leva direto à situação "Aprovada", com o mesmo rodapé. Com uma
     análise Rejeitada, a conclusão leva à situação "Rejeitada", também só com "Estornar Conclusão
     da Análise". A rejeição devolve a lixeira às linhas de emenda do programa, mas a emenda que a
     proposta usou continua sem poder sair (ver `transferegov:programa-emenda`).
   - **Estornar Início**: sem diálogo, volta para "... Enviada(s) para Análise". Com análise registrada
     dá ER082: antes é preciso "Excluir Análise" (botão da linha no Histórico de Análises, AT003).
     Peça confirmação ao usuário antes de cada um.
   - **Estornar Conclusão da Análise**: sem diálogo, volta para "Em Análise (... em Análise)" com os
     botões de análise de novo. Vale também para a rejeição, e aí o programa volta a ficar travado
     como programa com proposta. Se outra proposta passou a usar a mesma emenda, o estorno da
     rejeição dá ER093. Peça confirmação antes.
   - **Editar Análise** (botão da linha no Histórico de Análises): abre "Edição da Análise da
     Parceria" e permite trocar o resultado e o parecer; a data da análise continua a original.
   - **Depois de encaminhar para complementação**, o repassador só tem "Estornar Envio" (sem diálogo):
     ele desfaz o encaminhamento e volta para "Proposta Em Análise", com os botões de análise de novo.
6. **Verifique** a situação no cabeçalho e o "Histórico de Análises".

## Complementação: o que o recebedor vê

Na 2.39.2, depois do "Encaminhar para Complementação", o recebedor vê a situação "Em Análise (Proposta
Enviada para Complementação)" (com o plano junto: "Proposta e Plano de Trabalho Enviado para
Complementação") e lê o parecer na aba Análise ("Detalhar Análise" → "Detalhamento da Análise da
Proposta"). Os campos chegam **bloqueados**, e o rodapé tem "Voltar", "Salvar" e **"Iniciar
Complementação"**. Esse botão grava sem diálogo (IN001), muda a situação para "Em Análise (Proposta e
Plano de Trabalho Em Complementação)" e libera os campos, com o rodapé "Voltar", "Estornar Início",
"Salvar" e "Enviar para Análise". O reenvio também não tem diálogo e leva a "Em Análise (Proposta e
Plano de Trabalho Enviados para Análise)". Aí o repassador recomeça pelo "Iniciar Análise" (sem novo
número SEI). Testado no treinamento com o plano junto da proposta.

## Resultado "Proposta Aprovada e Complementação do Plano de Trabalho Solicitada"

Só aparece quando o plano vem junto da proposta. Visto no treinamento 3.1.0:

1. Com esse resultado, "Concluir Análise" dá ER090 pedindo análises da fase "Plano de Trabalho"
   (Técnica e Financeira) com Aprovada ou Rejeitada. O caminho é "Encaminhar para Complementação"
   (AT003), que leva a "Em Análise (Proposta Aprovada e Plano de Trabalho Enviado para
   Complementação)".
2. O recebedor usa "Iniciar Complementação". A aba Proposta continua bloqueada; só o Plano de
   Trabalho abre ("... Plano de Trabalho Em Complementação"). O "Estornar Início" dele volta para
   "Enviado para Complementação". O reenvio leva a "Em Análise (Proposta Aprovada e Plano de Trabalho
   Enviado para Análise)". Nada disso tem diálogo.
3. O repassador recomeça pelo "Iniciar Análise" (sem SEI), registra Técnica e Financeira e conclui.
   Com as duas aprovadas, a situação vai direto a "Aprovada".

## Depois da aprovação: instrumento e execução

Visto no treinamento 3.1.0, pelo repassador. Cada passo abaixo pede **confirmação separada** do
usuário: registram documento oficial, abrem conta em banco ou não têm volta.

- A parceria Aprovada ganha as abas Publicação, Instrumento, Alterações, Dados Orçamentários (Empenhos,
  Documento Hábil, Pagamento (OB)) e Gestão Financeira (abre o módulo `/gestaofinanceira/`).
- **Instrumento**: "Assinatura do instrumento será feita pelo sistema?" com "Sim (Assinatura Digital)"
  (pede Responsável do Ente Repassador, Responsável do Ente Recebedor e testemunhas) ou "Não (Será
  feito registro de um documento assinado)" (pede Data de Assinatura do Instrumento e o Arquivo com o
  Instrumento). Trocar a opção mostra o AT015. Os dois pedem "Liminar Judicial" (Sim/Não); o Período
  de Vigência vem do plano. O "Salvar" mostra o AT030 (pede a abertura da conta ao banco) e depois
  dois IN001 ("Inclusão" e "Solicitação de Abertura de Conta"). A situação vira **"Assinada"**.
  No treinamento a conta abriu na hora, com número e situação "Bloqueada".
- **Autorização Execução** (aba nova depois de assinada): Responsável, Justificativa (5000) e
  "Autorizar Execução", que mostra o AT025 ("não poderá ser desfeita"). Depois, a aba mostra data,
  hora e justificativa, mas a situação continuou "Assinada". O que leva a "Em Execução" não foi
  visto.
- "Gerar Relatório da Parceria" (cabeçalho) baixa na hora o PDF "Extrato da Parceria - <código sem
  hífen> - <ddmmaaaa_hhmm>.pdf", sem diálogo.

## Ao terminar, informe

- Código da parceria e situação final
- Análises registradas (tipo, resultado, data)
- Número do processo SEI informado
- O que o recebedor precisa fazer agora, se houver

## Erros comuns

| Sintoma | Causa e correção |
|---|---|
| ER021 ao abrir a parceria | Vínculo errado (o login pode cair em outro vínculo). Troque pelo avatar. |
| ER090 ao concluir | Falta análise de um tipo exigido (a mensagem diz qual). Inclua e conclua de novo. |
| Sem botões de análise, só "Estornar Envio" | A proposta está encaminhada para complementação. "Estornar Envio" desfaz (pergunte antes). |
| Situação "Rejeitada", só "Estornar Conclusão da Análise" | A análise foi concluída com rejeição. O estorno (sem diálogo) volta para "em Análise" e trava o programa de novo. Pergunte antes. |
| ER093 no "Estornar Conclusão da Análise" | Outra proposta (até rascunho) já usa o saldo da mesma emenda. Não há o que corrigir na análise; fale com o usuário. |
| ER090 pedindo a fase "Plano de Trabalho" | O resultado foi "Proposta Aprovada e Complementação do Plano de Trabalho Solicitada". Encaminhe para complementação em vez de concluir. |
| ER082 no "Estornar Início" | Há análise registrada depois do início. Exclua a análise (AT003) só se o usuário pedir; depois estorne. |
| Sem botão "Iniciar Análise" | Aberta pelo olho (leitura) em vez do lápis, ou proposta ainda não enviada. |
| Diálogo do processo SEI não fecha | O "Salvar" ainda está processando. Espere o IN001; não clique de novo nem troque o número. |
| Checkbox de Tipo de Análise não marca | Clique no rótulo. |
| Resultado ou parecer não informados pelo usuário | Pare e pergunte. Nunca escolha o resultado. |
