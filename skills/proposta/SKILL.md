---
name: proposta
description: Use when a recebedor/proponente (OSC, município, ente) must create, fill, fix or send a proposal in Transferegov.br / Esteira de Parcerias - "Incluir Proposta", Dados Básicos, Participantes, Plano de Trabalho (metas, etapas, itens, cronograma de desembolso), Classificação de Despesa, Dados Bancários, "Enviar para Análise", "Estornar Envio", ER001/ER102, or a parceria stuck "Em Elaboração".
---

# Incluir e enviar proposta (recebedor)

**REQUIRED BACKGROUND:** use `transferegov:transferegov` (login, regras de confirmação, `erros.md`). Telas
e campos desta fase: **`telas.md`** nesta pasta.

## Visão geral

Quem faz é o **recebedor/proponente** (na emenda estadual, a OSC beneficiária), com o perfil "Gestor
Recebedor - Atos Preparatórios - Nível 1" no vínculo dele. O repassador não tem "Incluir Proposta".

```
Em Elaboração ──Enviar para Análise──> Em Análise ──> Aprovada / Rejeitada ──> Assinada
  (esta skill)    (Estornar Envio volta, antes        (repassador)
                   de o repassador começar)            ──> Em Captação ──> Em Execução ──> Em Prestação de Contas
```

O programa precisa estar "Disponibilizado" com a tag "Recebendo" (skill `transferegov:programa-emenda`).

**A proposta não tem "Excluir"** (nem para o recebedor, nem para o repassador, na 2.39.2). Enquanto
ela existir, o repassador não consegue tirar linhas de emenda do programa. Por isso, confira o
programa (emenda, parlamentar, valores) antes do primeiro "Salvar Rascunho".

Os passos 1 a 4, 7, 8 e 9 foram testados no treinamento (2.39.2), inclusive o envio e o estorno. Plano de
Trabalho e Dados Bancários (passos 5 e 6) foram testados só no mínimo (uma meta, uma etapa, um item,
um desembolso, uma conta), num programa de emenda que não dispensa o plano; o resto vem do manual de
2024. Confira cada tela com `browser_snapshot`.

## Passo 0: reúna os dados

Peça, **numa pergunta só**, o que faltar:

| Dado | Observação |
|---|---|
| Vínculo (recebedor) e programa (código) | O usuário logado precisa ter vínculo com o recebedor. |
| Nome da Parceria, Norma, Normas Adicionais | |
| Categoria(s) de Despesa e Valor Total | Na emenda, conferir com os GND e o valor do beneficiário no programa. |
| Objeto, Problemas, Relação com o programa, Interesses recíprocos | Não invente. Tire do plano de trabalho ou projeto da entidade: PDF local que o usuário indicar, ou processo SEI se ele tiver acesso. Mostre o rascunho. Avise que o **objeto não muda depois de assinado**. |
| Público-Alvo, Resultados Esperados e valores dos indicadores | |
| Anexos e o Tipo de Anexo de cada um | Caminhos absolutos dos arquivos no disco, ou do SEI (`transferegov:anexos-sei`). Leia cada PDF: certidão vencida ou documento pessoal → pare e pergunte. Confira se cobre **todos** os tipos "(obrigatório)" do programa. |
| Participantes | Normalmente nenhum. |
| Plano de Trabalho, se não dispensado | Modo (Meses/Dias/Datas), metas, etapas, itens (unidade, ocorrência, valor unitário, quantidade, Classificação de Despesa), prazo de captação, desembolso. |
| Banco e agência | Se houver aba Dados Bancários. |

**Dados abertos:** nada de RG, CPF, comprovante de residência ou outro documento pessoal nos anexos.
Isso vai no Módulo Cadastro. Se o usuário mandar anexar, avise e pergunte.

Mostre o resumo e espere o "ok". Ele cobre os "Salvar Rascunho", **não** o envio.

## Passos

1. **Login e vínculo.** Login pelo usuário (`transferegov:transferegov`). Confira que a unidade ativa é a do
   recebedor.
2. **Leia o programa.** ☰ > Programa, pesquise o código, olho → Detalhamento. Anote: categorias
   autorizadas, anexos "Obrigatório" (Configuração de Anexos), se o Plano de Trabalho é dispensado,
   metas padrão, requisitos.
3. **Evite duplicata.** ☰ > Gestão da Parceria > Parceria (`/ep-atos-prep-web/atos-prep/proposta/consulta`),
   pesquise pelo programa ou nome. Se já existir em "Em Elaboração", continue nela.
4. **Incluir Proposta > Dados Básicos.**
   - Antes de clicar "Incluir Proposta", confira de novo o vínculo à direita do breadcrumb: tem que ser
     o do recebedor.
   - Escolha primeiro **Ente Repassador/Concedente**, depois **Programa**: o resto do formulário muda
     com o programa.
   - Categoria de Despesa: clique no **rótulo** do checkbox, não na caixa. Se o programa autoriza uma
     categoria só, ela já vem marcada e travada.
   - Público-Alvo, Resultados Esperados e Anexos usam "Adicionar" (modais em `telas.md`). Anexo:
     "Selecione os arquivos" + `browser_file_upload` com caminho absoluto, Tipo de Anexo, Descrição,
     "Confirmar".
   - "Salvar Rascunho" → "(IN001) Inclusão realizado(a) com sucesso!". **Anote o código da parceria e o
     `<id>`** da URL `/atos-prep/proposta/edicao/<id>`: a consulta do recebedor só tem "Visualizar".
   - Sessão de ~20 min: salve a cada bloco e sempre antes de trocar de aba ou de tela
     (`transferegov:transferegov`).
   - Participantes (sub-aba): só se o passo 0 pediu.
5. **Plano de Trabalho.** Pode vir em dois momentos: junto com a proposta (manual de 2024) ou **depois
   de a proposta ser aprovada** (visto no treinamento: situação "Proposta Aprovada e Plano de Trabalho
   Enviado para Elaboração"). No segundo caso, aba Plano de Trabalho > "Iniciar Elaboração Plano de
   Trabalho" (situação: "Plano de Trabalho em Elaboração"). Telas em `telas.md`.
   - Metas e Etapas: modo (Datas Específicas, Meses, Dias); metas padrão já vêm listadas, com a alocação
     máxima no rótulo (ex. "Meta obrigatória. Alocação máxima permitida: 20%."). "Incluir Etapa" na
     meta, "Incluir Item" na etapa.
   - Classificação de Despesa do item: busca **digitando devagar** (`slowly`), por nome; escolha a
     opção pelo papel (`role=option[name=/^33903606/]`), porque a lista se redesenha a cada tecla.
     Códigos: `transferegov:listas`.
   - Cronogramas e Quadro Resumo: confira Valor Total, Planejamento de Gastos e Saldo a Registrar.
   - Valor Unitário e Quantidade do item têm máscara de 4 casas decimais: digite os centavos e as
     casas extras (R$ 1.000 = "10000000"; quantidade 1 = "10000") e confira o Total.
   - Cronogramas também tem "Distribuição dos Recursos de Repasse": escolha a emenda do programa e
     "Adicionar". Sem ela o envio dá ER206; sem desembolso até o Saldo a Registrar zerar, ER079. A
     seção só aparece depois que o desembolso entra. O GND mostra o saldo livre da emenda (ex.
     "GND3 - Custeio (R$ 1.000,00)").
   - Rodapé: "Estornar Início", "Salvar", "Enviar para Análise" (mesma regra de confirmação do passo 8).
6. **Dados Bancários:** uma linha por emenda e categoria de conta, com coluna OPP e botão "Edição
   Simples": Banco, UF, Agência, "Salvar" e "Sim" no "Confirmar Município". Banco e agência vêm do
   usuário. Sem eles o envio dá ER126. Escolher a agência preenche o Município. Depois do IN001 a linha
   fica "Aguardando Solicitação de Abertura de Conta" e OPP "Sim". No Playwright, as etapas no topo do
   modal (Solicitação de Abertura, Abertura, Regularização, Encerramento) também têm papel `option`:
   escolha opções só dentro de `ng-dropdown-panel`.
7. **Conferência.** "Salvar Rascunho" e mostre um resumo (valores, categorias, anexos obrigatórios,
   totais do plano).
8. **Enviar para Análise.** O sistema **não pede confirmação**: o clique já envia. Por isso, antes de
   clicar, peça confirmação **explícita e separada** para esta parceria ("Confirma enviar a parceria
   2026-XXXXXXXX, R$ X, para análise?"). "Pode enviar" dado no começo da tarefa não vale.
   - Pendências aparecem todas juntas (ER001, ER164, ER102): corrija, salve, peça confirmação de novo e
     reenvie.
   - Sucesso: IN001 e Situação "Em Análise (Proposta Enviada para Análise)", botão "Estornar Envio".
9. **Estornar Envio** (se precisar corrigir): também sem diálogo do sistema, então peça confirmação antes.
   Volta para "Em Elaboração". Só funciona antes de o repassador iniciar a análise.
10. **Complementação solicitada pelo repassador**: a situação fica "Em Análise (Proposta Enviada para
    Complementação)" (com o plano junto, "Proposta e Plano de Trabalho Enviado para Complementação") e
    o parecer está em aba Análise > "Detalhar Análise". Leia o parecer para o usuário. Os campos chegam
    bloqueados; para responder, use **"Iniciar Complementação"** no rodapé (sem diálogo, IN001). A
    situação vira "Em Análise (Proposta e Plano de Trabalho Em Complementação)", os campos abrem e o
    rodapé fica "Voltar", "Estornar Início", "Salvar" e "Enviar para Análise". Corrija o que o
    parecer pede, salve e reenvie com a mesma regra de confirmação do passo 8. Situação depois do
    reenvio: "Em Análise (Proposta e Plano de Trabalho Enviados para Análise)". Se o resultado foi
    "Proposta Aprovada e Complementação do Plano de Trabalho Solicitada", só o Plano de Trabalho abre (a
    aba Proposta fica bloqueada) e as situações dizem "Proposta Aprovada e Plano de Trabalho ...".
11. **Rejeitada**: para o recebedor fica tudo bloqueado, só com "Voltar". Não há recurso nem botão
    para inativar. Uma proposta nova no mesmo programa recebe de volta o saldo da emenda.

## Ao terminar, informe

- Código e nome da parceria, programa
- Situação final ("Em Elaboração" ou "Em Análise")
- Valor e categorias
- Anexos enviados
- Pendências e telas que divergiram do manual

## Erros comuns

| Sintoma | Causa e correção |
|---|---|
| Programa não aparece no combobox | Programa sem tag "Recebendo", fora do período, ou vínculo errado. Confira o vínculo e o programa. |
| Checkbox de Categoria não marca | Clique no rótulo (`label[for=...]`). Nunca force com JS. |
| Categoria ou classificação faltando | O programa não autorizou. Pare e fale com o usuário; não troque por outra. |
| ER001 no envio | Campo obrigatório vazio (ex. "Público-Alvo obrigatório(a).") ou anexo obrigatório faltando. Preencha o item citado. |
| ER164 no envio | Falta o anexo do tipo citado, na aba citada. Anexe com esse Tipo de Anexo. |
| ER102 no envio | Meta acima do percentual da meta padrão. Ajuste os valores. |
| ER079 ou ER206 no envio | Cronograma incompleto: desembolso abaixo do total, ou falta a Distribuição dos Recursos de Repasse. Complete em Plano de Trabalho > Cronogramas. |
| ER126 no envio | Falta banco e agência numa linha de Dados Bancários ("Edição Simples"). |
| ER149 ao salvar o banco | Banco do Brasil exige o "Programa Gestão Ágil" no programa. Pergunte ao usuário por outro banco ou fale com o repassador. |
| Plano de Trabalho sumiu | O programa dispensa o plano: normal, siga sem ele. |
| ER021 ao abrir a própria proposta | O login entrou noutro vínculo. Troque pelo avatar para o vínculo dono da proposta. |
| Sessão caiu | Novo login (usuário). Abra `/atos-prep/proposta/edicao/<id>`; não inclua outra. |
