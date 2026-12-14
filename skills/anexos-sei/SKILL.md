---
name: anexos-sei
description: Use when files from an SEI process (estatuto, ata, certidões, checklist, plano de trabalho) must be attached in Transferegov.br / Esteira de Parcerias - programa anexos, Terceiro Setor anexos, or any "Selecione os arquivos" upload there - or when choosing which SEI documents to send.
---

# Anexar documentos do SEI no Transferegov

**REQUIRED BACKGROUND:** use `transferegov:transferegov` (regras de confirmação, `telas.md`).

## Visão geral

O fluxo tem três etapas: escolher os documentos no SEI, conseguir os arquivos **em disco** e subir com
o Playwright. O MCP do SEI não grava arquivo direto: o PDF sai do `sei_baixar_anexo` em base64 e é
decodificado para o disco (etapa 2).

## 1. Escolher os documentos (MCP do SEI)

- `sei_arvore_processo(protocolo_formatado)` lista os documentos. Mostre a tabela ao usuário e confirme
  **quais** vão para o Transferegov e com qual Descrição/Tipo do Anexo.
- Para conferir o conteúdo (ex. validade de uma certidão), use `sei_ler_documento`, que extrai o
  texto. Se uma certidão estiver vencida, **pare e pergunte** antes de anexar. Quem decide se isso
  bloqueia é o usuário.

## Onde cada documento vai: pergunte, não decida

| Destino | O que foi visto |
|---|---|
| Anexos do programa (Dados ou Beneficiários e Contas) | Documento do **concedente** sobre o programa. Na referência, o PDF do checklist do decreto. |
| Terceiro Setor > Anexos | Existe na **inclusão** da OSC (Anexo + Tipo do Anexo). As opções de Tipo do Anexo e uma seção de anexos na edição de OSC já cadastrada **não foram vistas**. |
| Proposta (recebedor/OSC) | Os tipos configurados em "Configuração de Anexos" do programa (ex. "Check List do Decreto nº 40.317/2026") aparecem no combobox "Tipo de Anexo" da proposta, os obrigatórios com "(obrigatório)". Faltando um, o envio dá ER164. Fluxo em `transferegov:proposta`. |

Para "documentos de habilitação da entidade", mostre essas opções e pergunte ao usuário onde anexar.

**Antes de subir, pergunte também os nomes.** Mostre uma tabela com uma linha por arquivo (destino,
Descrição, nome do arquivo), pergunte uma vez só e espere a resposta. Não invente a Descrição nem o
nome do arquivo, nem quando parecer óbvio.

## 2. Conseguir os arquivos em disco

| Caminho | Quando |
|---|---|
| `sei_baixar_anexo` + `jq` | **Padrão** para documentos externos (📎), até 10 MB. Testado em 11 e 14/12/2026. |
| **Usuário baixa** do SEI e passa os caminhos absolutos | Documentos internos (📄) ou acima de 10 MB. |
| Playwright abre o SEI web, logado pelo usuário, e baixa o documento | Alternativa **não testada**. Confira o caminho do arquivo baixado antes de usar. |

Com um PDF comum, o resultado do `sei_baixar_anexo` passa do limite da conversa e o Claude Code o grava
num arquivo (o aviso traz o caminho). Não leia esse arquivo: decodifique direto para o disco, numa
pasta nova só para isso:

```bash
jq -r '.result|fromjson|.base64' ARQUIVO_DO_AVISO | base64 -d > "PASTA/Nome combinado.pdf"
```

Confira o tamanho em bytes contra o `tamanho` do documento em `sei_arvore_processo`. Se o
`sei_baixar_anexo` não achar o documento pelo id interno, passe o número SEI (protocoloFormatado).

Documentos **internos** do SEI (📄: despacho, parecer, nota técnica) não são PDF prontos: o usuário
gera o PDF no SEI ("Gerar PDF") e passa o arquivo.

Antes de subir, confira os limites da tela: Documentos e Planilhas até **60 MB**, Imagens até
**1 MB**. Uma imagem maior que isso deve ser convertida para PDF pelo usuário. Não comprima nem altere
documento oficial por conta própria.

## 3. Subir no Transferegov (Playwright)

Os arquivos podem vir do SEI (etapas 1 e 2) ou já estar no disco do usuário: nesse caso, peça os
caminhos absolutos e leia cada PDF antes (certidão vencida ou documento pessoal: pare e pergunte).

1. Abra a seção de anexos certa:

   | Onde | Botão | Campos do modal | Grava com |
   |---|---|---|---|
   | Programa: Dados ou Beneficiários e Contas > Anexos (Opcional) | "+" | Anexo, Descrição (Opcional) | "Confirmar" e depois "Salvar Rascunho" |
   | Proposta: Dados Básicos > Anexos | "Adicionar" | Anexo, Tipo de Anexo, Descrição | "Confirmar" e depois "Salvar Rascunho" |
   | OSC: Terceiro Setor > Anexos | "Incluir" (na própria tela) | Anexo, Tipo do Anexo (Opcional) | "Salvar" da OSC |

2. Clique em "Selecione os arquivos" e use `browser_file_upload` com os **caminhos absolutos**.
3. Preencha Tipo e Descrição e use o nome de arquivo combinados com o usuário (seção "Onde cada
   documento vai"). Confirme.
4. **Grave a tela.** No programa, a tabela mostra "Será gerado após salvar" até você clicar em
   "Salvar Rascunho". Sem isso, o anexo se perde. Espere o IN001.
5. Confira a tabela: cada arquivo do passo 1 tem que aparecer com Nome do Arquivo e Data e Hora.

**A descrição não se edita depois de salva.** No programa, o "Detalhar" do anexo só mostra os dados.
Para trocar o nome, anexe o arquivo de novo com a descrição nova (testado em 14/12/2026, programa
disponibilizado no FUNDES). O arquivo precisa ter **outro nome**: com o mesmo nome de um anexo que já
está no programa, ele é descartado sem aviso e o salvamento devolve IN001 mesmo assim. **Pergunte ao
usuário o nome novo**; não renomeie por conta própria. Depois de salvar, confira pela API ou pela
tabela, não só pelo IN001.

## Ao terminar

Informe a lista de arquivos anexados (nome, descrição e onde ficaram) e os que ficaram de fora, com o
motivo.
