# Telas da proposta (lado do recebedor)

Duas fontes, com peso diferente:

- **(treinamento 2.39.2)**: visto no ambiente de treinamento em dezembro de 2026, criando um rascunho de
  teste, com a mesma versão da produção. **Vale sobre o manual** quando os dois divergem.
- **(manual, v1.34)**: tutoriais oficiais de envio de proposta, com capturas de 2024 (versão 1.34.1).
  Tudo o que só aparece no manual pode ter mudado. Confira com `browser_snapshot` antes de agir.

No treinamento, as páginas ficam dentro de um iframe: seletores CSS de página não acham os campos. Use
as refs do `browser_snapshot`.

## Índice

1. [Consulta de parcerias](#consulta-de-parcerias)
2. [Detalhamento do Programa](#detalhamento-do-programa)
3. [Inclusão: Proposta > Dados Básicos](#inclusao-proposta-dados-basicos)
4. [Edição da Parceria](#edicao-da-parceria)
5. [Participantes](#participantes)
6. [Plano de Trabalho](#plano-de-trabalho)
7. [Dados Bancários](#dados-bancarios)
8. [Envio e estorno](#envio-e-estorno)
9. [Regras do manual](#regras-do-manual)
10. [Divergências entre manual e 2.39.2](#divergencias-entre-manual-e-2392)
11. [Lacunas](#lacunas)

## Consulta de parcerias

(treinamento 2.39.2)

- ☰ > Gestão da Parceria > Parceria. URL `/ep-atos-prep-web/atos-prep/proposta/consulta`. Título "Gestão
  de Parcerias", "Lista de Parcerias".
- Botão **"Incluir Proposta"**: só aparece para o recebedor. O repassador não tem botão de inclusão.
- Filtros: Código da Parceria (`0000-00000000`), Ente Recebedor/Proponente (busca), Situação da Parceria,
  Nome da Parceria, Tags, Cadastrada Via Integração, Possui Empenho, Número Externo. Seções recolhidas
  "Programa", "Recebedor/Proponente", "Refine sua Busca".
- Situação da Parceria: Em Elaboração, Em Análise, Aprovada, Rejeitada, Assinada, Em Captação, Em Execução,
  Em Prestação de Contas, Inativa.
- Tabela: Código da Parceria / Nome da Parceria / Ente Repassador / Concedente / Ente Recebedor /
  Proponente / Situação / Ações. Para o recebedor, Ações mostra só **"Visualizar"** (e "Expandir").
- Detalhamento (Visualizar): `/atos-prep/proposta/detalhamento/<id>`, somente leitura. Abas vistas numa
  parceria em execução: Proposta · Plano de Trabalho · Dados Bancários · Análise · Publicação ·
  Instrumento · Alterações · Autorização Execução · Dados Orçamentários · Histórico.

## Detalhamento do Programa

- Visto pelo recebedor em `/atos-prep/programa/detalhamento/<id>` (olho em ☰ > Programa). Abas
  (treinamento 2.39.2): **Dados | Beneficiários e Contas | Plano de Trabalho | Contrapartida | Requisitos |
  Configuração de Anexos**.
- Tags do programa na consulta: "Recebendo" (prazo aberto), "Encerrado" (fechado). O manual mostra
  também "Inativo" (não recebe proposta) (manual, v1.34).
- O que ler antes de incluir (manual, v1.34):
  - Dados: categorias de despesa permitidas, normas, lista de resultados esperados e indicadores, e os
    **modelos de anexos obrigatórios** para baixar no fim da aba.
  - Beneficiários e Contas: categorias de conta (são as linhas da aba Dados Bancários da proposta),
    "Prazo para Captação (em dias)", período de recebimento de propostas.
  - Plano de Trabalho: se o plano é **dispensado**, se há metas padrão e se são obrigatórias.
  - Requisitos: condicionantes.
  - Configuração de Anexos: tipos de anexo, a aba em que cada um entra e quais são "Obrigatório".

## Inclusão: Proposta > Dados Básicos

(treinamento 2.39.2) URL `/ep-atos-prep-web/atos-prep/proposta/edicao?aba=atosDadosBasicos`, breadcrumb
Atos Preparatórios > Parceria > Inclusão, título "Inclusão". O formulário já vem inteiro na inclusão (no
manual de 2024 o 1º passo era só repassador + programa + "Salvar").

| Campo | Tipo | Observação |
|---|---|---|
| Ente Recebedor/Proponente | leitura | Vem do vínculo ativo. |
| Ente Repassador/Concedente | combobox | Só lista repassadores com programa aberto para este recebedor. Formato `<CNPJ> - <NOME>`. |
| Programa | combobox | Formato `AAAA-NNNNN - <nome>`. Só programas recebendo. Escolher o programa **muda** Categoria de Despesa, Público-Alvo, Resultados e Anexos. |
| Nome da Parceria | texto | |
| Número do Processo SEI | leitura | Mostra "-". |
| Norma | combobox | Opções vêm do programa. |
| Normas Adicionais | texto + "Adicionar" | Vazio: "Nenhuma norma adicional associada." Uma por vez, com número e ano (manual). |
| Unidade Gestora (Opcional) | select | Só se o programa informou UG (manual, v1.34). **Não visto** no treinamento. |
| Categoria de Despesa | checkboxes | Só as categorias que o programa autorizou. **Clique no rótulo** (`label[for=...]`): o rótulo cobre a caixa (padrão gov.br). |
| Valor Total da Parceria | moeda | |
| Objeto e Descritivos | 4 textareas (5000) | Objeto; Problemas a serem resolvidos; Relação entre os objetivos e diretrizes do programa; Caracterização dos interesses recíprocos. No manual, só "Relação..." é "(Opcional)". |
| Público-Alvo | depende do programa | Sem programa: textarea. No programa testado: combobox + "Adicionar", tabela Descrição / Ações, vazio "Nenhum público-alvo informado." |
| Resultados Esperados | depende do programa | Sem programa: textarea. No programa testado: "Adicionar", tabela Resultado Esperado / Indicadores (Valor, Unidade) / Ações. |
| Anexos | tabela + "Adicionar" | Obrigatório se o programa exigir. Colunas Descrição / Tipo de Anexo / Nome do Arquivo / Data e Hora / Incluído por / Ações; "Download dos anexos selecionados". |

Rodapé na inclusão: "Voltar", "Salvar Rascunho".

**Modal de Resultados Esperados** (manual, v1.34; título "Resultados Esperados pela Parceria"):
- Aviso: "Relacione um resultado esperado pelo programa a um ou mais indicadores que poderão ser
  observados na aplicação da sua parceria."
- "Resultados Esperados Definidos pelo Programa": radio, um resultado por vez.
- "Indicadores": checkbox + Descrição / Unidade de Medida / **Valor** (editável). Num dos programas do
  manual, o Valor é a situação atual do indicador, antes do projeto.
- "Cancelar", "Confirmar". Em outro programa do manual, Resultados Esperados era só um textarea livre.

**Modal "Anexo"** (treinamento 2.39.2, aberto por "Adicionar" em Anexos):
- "Anexo": botão "Selecione os arquivos" (abre o seletor de arquivo: use `browser_file_upload`).
- Aviso: "Tipos e tamanhos de arquivos permitidos: Planilhas (60 MB), Documentos (60 MB), Imagens (1 MB),
  Vídeos (60 MB)".
- "Tipo de Anexo": combobox com os tipos da Configuração de Anexos do programa, os obrigatórios com o
  sufixo "(obrigatório)" (ex. "Cronograma de Metas e Indicadores (obrigatório)"), mais "Outros".
- "Descrição": texto.
- "Cancelar", "Confirmar". O anexo só grava com o "Salvar Rascunho" da proposta.

**Modal "Resultados Esperados pela Parceria"** (treinamento 2.39.2): aviso "Relacione um resultado esperado
pelo programa a um ou mais indicadores que poderão ser observados na aplicação da sua parceria.";
"Resultados Esperados Definidos pelo Programa" (radio, um por vez); "Indicadores" (tabela Descrição /
Unidade de Medida / Valor, com checkbox; o campo Valor só habilita depois de marcar o checkbox);
"Cancelar", "Confirmar". Radio e checkbox: clique no rótulo.

## Edição da Parceria

(treinamento 2.39.2)

- O 1º "Salvar Rascunho" **aceitou campos incompletos** (sem Norma, público, resultados ou anexos):
  "(IN001) Inclusão realizado(a) com sucesso!". A validação completa só acontece no envio.
- URL depois de salvar: `/atos-prep/proposta/edicao/<id>`. Título "Edição da Parceria", page title
  "Parceria - Alteração".
- Cabeçalho: Parceria (código `AAAA-NNNNNNNN`, ex. `2026-00000235`), Programa, Situação "Em Elaboração",
  Recebedor/Proponente, Repassador/Concedente, botão "Gerar Relatório da Parceria".
- Abas: **Proposta | Histórico**; dentro de Proposta, **Dados Básicos | Participantes**.
- **Plano de Trabalho e Dados Bancários só aparecem se o programa não dispensa o plano.** No programa
  testado, "Dispensar envio do plano de trabalho?" = Sim e as abas não existiam; uma parceria em execução
  do mesmo programa já as tinha (o plano vem depois, nesse caso).
- Rodapé: "Voltar", "Salvar Rascunho", "Enviar para Análise". Salvar de novo: "(IN001) Alteração
  realizado(a) com sucesso!".

## Participantes

(treinamento 2.39.2)

- Ente Repassador/Concedente e Ente Recebedor/Proponente: leitura, botões "Detalhar ...".
- Executor: busca "Pesquisar".
- Terceiro Signatário: busca "Pesquisar".
- "Intervenientes(Opcional)": Nome (busca) + Valor (R$) + Tipo de Indicação (combobox) + "Adicionar";
  tabela Nome / Valor (R$) / Tipo de Indicação.
- Pelo manual, todos são opcionais e só valem se o programa permitir. O que se digita na busca (CNPJ ou
  nome): **não visto**.

## Plano de Trabalho

### Visto no treinamento 2.39.2 (plano depois da aprovação da proposta)

- Aba Plano de Trabalho, sub-abas **Metas e Etapas | Cronogramas | Quadro Resumo**. Antes de começar,
  só leitura e o botão **"Iniciar Elaboração Plano de Trabalho"** (IN001; situação "Em Análise (Proposta
  Aprovada e Plano de Trabalho em Elaboração)"). Rodapé em elaboração: "Voltar", "Estornar Início",
  "Salvar", "Enviar para Análise".
- Metas e Etapas: radio "Datas Específicas" | "Meses" | "Dias"; bloco "Produto Principal"; botões
  "Incluir Meta", "Contrair todos". Tabela Código / Nome / Período / Recurso Alocado / Valor / Ações.
  Meta padrão vem pronta, com "Excluir Meta" desabilitado e o aviso "Meta obrigatória. Alocação máxima
  permitida: 20%." no Recurso Alocado. Ações da meta: "Incluir Etapa", "Editar Meta", "Detalhar Meta",
  "Excluir Meta".
- Modal **"Inclusão de Etapa"**: cabeçalho Meta / Período de Execução / Total da Meta; Nome da Etapa;
  Período de Execução (dois campos de data `DD/MM/AAAA` com "Mostrar Calendário", no modo Datas
  Específicas); Descrição da Etapa; Anexos (Opcional); "Cancelar", "Confirmar". Na etapa: "Incluir Item".
- Modal **"Inclusão de Item"**: cabeçalho Etapa / Período / Total da Etapa; Nome do Item; Descrição do
  Item; Unidade de Medida (combobox com o **nome** da unidade, ex. "UNIDADE", 81 opções); Ocorrência;
  Valor Unitário (`R$ 0,0000`); Quantidade (`0,0000`); Total (calculado); Classificação de Despesa (tag
  da categoria, ex. "Custeio", + busca "Digite ao menos 3 caracteres para pesquisar"; opções no formato
  "339036 - OUTROS SERVIÇOS DE TERCEIROS - PESSOA FÍSICA" e "33903606 - ... => SERVIÇOS TÉCNICOS
  PROFISSIONAIS", 6 e 8 dígitos; depois de escolher, o campo trava e aparece "Excluir").
  Sem classificação: "Campo obrigatório" + ER013.
- Cronogramas: Valor Total da Parceria, Planejamento de Gastos, Saldo a Registrar, Período de Execução,
  "Regra de Contrapartida" (combobox); "Cronograma de Desembolso na Execução da Parceria": Referência
  (`00/0000`), Origem do Recurso, Valor (R$), "Adicionar"; tabela Referência / Origem do Recurso / Valor
  (R$) / % da Proposta / Ações; "Valor Total por Origem de Recurso".
- Dados Bancários: tabela Categoria da Conta / Banco / Agência / Conta / Data da Última Atualização /
  Situação / OPP / Ações ("Edição Simples"); "Contas Bancárias Arquivadas".
- O "Enviar para Análise" do plano **não foi testado**.

### Visto no treinamento 2.39.2 (plano junto com a proposta)

Num programa que não dispensa o plano, a proposta em elaboração já tem as abas Proposta, Plano de
Trabalho, Dados Bancários e Histórico. O envio só passou depois de resolver, nesta ordem, ER001
("Plano de Trabalho obrigatório(a)."), ER079, ER206 e ER126 (`transferegov/erros.md`). O mínimo aceito
foi uma meta, uma etapa e um item somando o valor da emenda (R$ 1.000,00), mais:

- **Cronograma de Desembolso:** uma parcela com Referência `01/2027`, Origem do Recurso "Repasse" (a
  única opção) e Valor igual ao total. O Saldo a Registrar precisa chegar a 0,00.
- **Distribuição dos Recursos de Repasse** (também em Cronogramas): combobox Emenda com as emendas do
  programa (`2026.9903.9902 - <parlamentar>`), combobox GND, Valor e "Adicionar". Ao escolher a
  emenda, GND e valor vieram preenchidos. A tela avisa que só entram registros com saldo maior que zero.
- **Dados Bancários:** uma linha por emenda e GND, com a conta do programa. "Edição Simples" abre
  "Editar Dados Bancários": Banco (001, 004, 104), UF, Município (opcional), Agência (lista da UF) e
  "Salvar". Antes de gravar, o "Salvar" pergunta "Confirmar Município" ("A agência informada está
  localizada no município de <município>/<UF>. Deseja continuar?"); depois vem o IN001. O Banco do
  Brasil deu ER149 porque o programa não tinha o "Programa Gestão Ágil"; a Caixa passou.

Situação depois do envio: "Em Análise (Proposta e Plano de Trabalho Enviados para Análise)". Depois
do "Estornar Envio", o rodapé ficou "Voltar", "Salvar", "Enviar para Análise". A proposta não tem
"Excluir": nem na lista do recebedor (Expandir, Editar, Visualizar), nem na edição.

### Do manual (v1.34), para o que não foi visto

Sub-abas **Metas e Etapas** | **Cronogramas**.

### Metas e Etapas

- Cartões: "Valor Total de Custeio" + "Valor Total de Investimento" = "Valor Total da Parceria";
  "Período de Execução" ou "Total de Meses para Execução".
- "Como você deseja elaborar o Plano de Trabalho?": radio "Datas Especificas" (sem acento na tela) |
  "Meses" | "Dias".
- Bloco "Produto Principal" > "Metas e Etapas", botão **"Adicionar Meta"**.
- Tabela: Código / Nome / Período / Recurso Alocado / Valor / Ações, com linha "TOTAL". Ações da meta:
  "+" verde (adicionar etapa), lápis, lixeira, lupa. Etapas com código `01.01`.
- Meta padrão obrigatória vem já incluída, com lixeira desabilitada.

**Modal "Inclusão de Meta"**: "Meta" (select pesquisável: com metas padrão, escolhe da lista; sem elas,
digita o nome), "Descrição da Meta (Opcional)" (1000). "Cancelar", "Confirmar".

**Modal "Inclusão de Etapa"**: cabeçalho com a meta; "Nome da Etapa"; "Mês de Início" e "Mês de Fim"
(com Meses ou Dias); "Descrição da Etapa (Opcional)" (1000); "Anexos (Opcional)". O mês é **relativo**:
"01" é o 1º mês de vigência, não janeiro.

**Modal "Inclusão de Item"** ("Edição de Item" ao editar):

| Campo | Tipo | Observação |
|---|---|---|
| Nome do Item | texto | |
| Descrição do Item (Opcional) | textarea 1000 | |
| Unidade de Medida | select pesquisável | |
| Ocorrência | número | Quantas vezes a compra ou contratação se repete na etapa. Ex.: locar 20 carros nos meses 2, 3 e 6 → 3. |
| Valor Unitário | moeda, 4 casas | |
| Quantidade | número, 4 casas | |
| Total | calculado | |
| Classificação de Despesa | busca (lupa) por nome ou código | Mostra a tag Custeio ou Investimento e o texto `<código> - <nome>` (ex. no manual: "444251 - OBRAS E INSTALAÇÕES"), com lixeira para trocar. Tabela de códigos: `transferegov:listas`. |

"*Caso a categoria Custeio (33) ou Investimento (44) não apareça na sua proposta, significa que esta não
foi autorizada no programa."

### Cronogramas

- Cartões: "Valor Total da Parceria" menos "Planejamento de Gastos" = "Saldo a Registrar"; "Total de Meses
  para Execução".
- Captação de Recursos: "Prazo para Captação de Recursos" (select; opções **não vistas**) e "Prazo para
  Captação (em dias)" (leitura, vem do programa).
- "Cronograma de Desembolso na Execução da Parceria (Opcional)": linha Mês (`00`) / Origem do Recurso
  (select) / Valor → "Adicionar". Tabela Mês / Origem do Recurso / Valor / % da Proposta / Ações. É
  previsão. Um dos manuais pede "saldo zerado e a cor VERDE" ao terminar.
- "Valor Total por Origem de Recurso": Origem de Recurso / Valor / Descrição.

## Dados Bancários

(manual, v1.34; não visto no treinamento)

- Tabela: Categoria da Conta / Banco / Agência / Conta / Data da Última Atualização / Situação / Ações
  (lupa, lápis = Editar, chave inglesa sem explicação).
- Uma linha por categoria de conta do programa. Repita o lápis em **todas**; o manual recomenda a mesma
  agência em todas.
- Modal "Editar Dados Bancários": leitura (Categoria da Conta, Data da Última Atualização, Situação,
  Detalhamento Situação); Banco (select); UF (Opcional); Município (Opcional); Agência (select, depende dos
  anteriores); Conta (leitura, "-"); Descrição / Justificativa (Opcional, 200). "Cancelar", "Salvar".
- Depois de salvar: Conta "-" e Situação "Aguardando Solicitação de Abertura de Conta". A conta é aberta
  pelo sistema quando a parceria é formalizada: não é preciso ir ao banco antes.

## Envio e estorno

(treinamento 2.39.2, testado com um rascunho fictício)

- O "Salvar Rascunho" aceita a proposta incompleta. A validação completa só roda no **"Enviar para
  Análise"**, e mostra todas as pendências de uma vez, em faixas vermelhas. Vistas:
  - `(ER001) Público-Alvo obrigatório(a).`
  - `(ER001) Resultado Esperado obrigatório(a).`
  - `(ER164) O anexo do tipo "Cronograma de Metas e Indicadores" foi exigido no programa e deve ser anexado na aba Dados.`
  - No manual (v1.34) também: `(ER001) Anexo tipo "<tipo>" (<aba>) obrigatório(a).` e `(ER102) Metas com
    percentuais maiores que os definidos nas metas padrão do programa.`
- **"Enviar para Análise" não pede confirmação.** Um clique e a proposta é enviada: "(IN001) Alteração
  realizado(a) com sucesso!", Situação "**Em Análise (Proposta Enviada para Análise)**" (no manual, com plano:
  "Proposta e Plano de Trabalho Enviados para Análise"). Rodapé: "Voltar", **"Estornar Envio"**, "Salvar"
  (desabilitado). A confirmação tem que ser feita pelo agente com o usuário **antes** do clique.
- **"Estornar Envio" também não pede confirmação.** Um clique: "(IN001) Alteração realizado(a) com
  sucesso!" e Situação volta a "Em Elaboração", com "Salvar Rascunho" e "Enviar para Análise" de novo. Pelo
  manual, só funciona antes de o repassador iniciar a análise.

## Regras do manual

- Sessão de 20 minutos: salve à medida que preenche.
- Objeto: "após assinado o instrumento, o objeto não poderá ser alterado."
- Metas padrão obrigatórias não podem ser excluídas; percentual acima do da meta padrão dá ER102.
- Anexo obrigatório faltando dá ER001 no envio.
- Dados abertos: "O Transferegov é uma plataforma de dados abertos. Não insira documentos e dados
  pessoais. Apresente aqui somente a documentação referente à proposta." Documentos pessoais vão no
  Módulo Cadastro.
- Prazo de captação: respeitar o máximo do programa.
- Prazo de envio: o período de recebimento do programa.
- Suporte: 0800-978-9008 (segunda a sexta, 8h às 18h).

## Divergências entre manual e 2.39.2

| Ponto | Manual (v1.34) | 2.39.2 |
|---|---|---|
| Inclusão | Aba "Dados" só com repassador + programa, botão "Salvar" | Formulário completo, sub-aba "Dados Básicos", botão "Salvar Rascunho" |
| Abas da proposta | Dados, Participantes, Plano de Trabalho, Dados Bancários | Proposta (Dados Básicos, Participantes) e Histórico; as outras só sem dispensa de plano |
| Botões de adicionar | "+" | "Adicionar" |
| Interveniente | tabela Nome / Ações + "+" | Nome + Valor (R$) + Tipo de Indicação + "Adicionar" |
| Abas do Detalhamento do Programa | inclui "Social" | inclui "Contrapartida", sem "Social" |
| Categoria de Despesa (Custeio) | Materiais, Serviços | programa 2.39.2 tem também Serviços de Reforma |

## Lacunas

- Como reabrir um rascunho pela consulta: o recebedor só tem "Visualizar". Anote o `<id>` ao salvar e use
  `/atos-prep/proposta/edicao/<id>`. Se o Detalhamento tem botão de editar: **não visto**.
- Plano de Trabalho nos modos Meses e Dias.
- Conteúdo das buscas de Executor, Terceiro Signatário e Interveniente; opções de "Tipo de Indicação".
- Opções de "Prazo para Captação de Recursos".
- Campos de data com "Datas Especificas"; função da chave inglesa e da lupa.
- Exclusão de meta, etapa, item ou anexo: diálogo (AT003?) **não visto**.
- Se, num programa de emenda parlamentar, o Valor Total da Parceria pode ficar abaixo do valor do
  beneficiário no programa: **não visto** (o teste usou o valor cheio).
- Conteúdo da aba "Contrapartida" do programa.
