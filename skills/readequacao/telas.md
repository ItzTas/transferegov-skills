# Telas: readequação e intervenção

Fontes:

- **(manual RS, 2.4.0)**: "Readequação do Plano de Trabalho (Solicitação, Recebedor)", DTPAR/MGI. Telas de
  fevereiro de 2025, versões 2.3.4 (consulta) e 2.4.0 (demais telas).
- **(manual RA, 2.4.0)**: "Readequação do Plano de Trabalho (Análise, Repassador)", mesma época.
- **(manual CI, 2.37.1)**: "Cadastro de Intervenção e ID Obrasgov.br", telas de outubro de 2026.
- **(treinamento 2.39.2)**: observado no ambiente de treinamento em dezembro de 2026. Vale sobre os
  manuais quando houver conflito.

As telas de readequação são de versões bem anteriores à atual. Nenhuma tela de readequação ou de
intervenção foi vista no treinamento. O que não aparece em nenhuma fonte está marcado como **não visto**.

As páginas ficam dentro de um iframe: use as refs do `browser_snapshot`, não seletores CSS da página
(treinamento 2.39.2).

## Índice

1. [Consulta de parcerias](#consulta-de-parcerias)
2. [Edição da Parceria](#edicao-da-parceria)
3. [Aba Readequação](#aba-readequacao)
4. [Plano de Trabalho em readequação](#plano-de-trabalho-em-readequacao)
5. [Aba Análise (repassador)](#aba-analise-repassador)
6. [Bloqueio durante a readequação](#bloqueio-durante-a-readequacao)
7. [Intervenção e ID Obrasgov.br](#intervencao-e-id-obrasgovbr)
8. [Mensagens](#mensagens)
9. [Lacunas](#lacunas)

## Consulta de parcerias

- Menu ☰ > Gestão da Parceria > Parceria. URL `/ep-atos-prep-web/atos-prep/proposta/consulta`
  (treinamento 2.39.2). Breadcrumb Início > Atos Preparatórios > Parceria > Consulta.
- Na 2.37.1 o submenu Gestão da Parceria mostrava Parceria, Domicílio Bancário e Parlamentar Estadual
  para um recebedor municipal (manual CI). Já está refletido em `transferegov`.
- **2.39.2** (treinamento): filtros Código da Parceria (`0000-00000000`), Ente Recebedor/Proponente,
  Situação da Parceria, Nome da Parceria, Tags, Cadastrada Via Integração, Possui Empenho, Número
  Externo; seções recolhidas "Programa", "Recebedor/Proponente", "Refine sua Busca". Recebedor tem o
  botão "Incluir Proposta"; repassador não.
- Ações na tabela (treinamento 2.39.2): repassador "Editar" e "Visualizar"; recebedor só "Visualizar"
  (e "Expandir"). Os manuais mandam o recebedor usar o lápis "Editar": em qual situação o recebedor
  ainda tem o lápis na 2.39.2 **não foi visto**.
- **2.3.4** (manual RS/RA), só para referência: filtros "Situação da Análise da Proposta", "Período de
  Envio da Proposta para Análise", checkboxes "Parcerias Aguardando o Repassador/Concedente" e
  "Parcerias Aguardando o Recebedor/Proponente", "Situação da Readequação". Se "Situação da
  Readequação" ainda existe (talvez em "Refine sua Busca") **não foi visto**.
- O manual CI digitou o código sem traço (`202600000075`).

## Edição da Parceria

- URL de edição `/ep-atos-prep-web/atos-prep/proposta/edicao/<id>`; detalhamento
  `/atos-prep/proposta/detalhamento/<id>` (treinamento 2.39.2).
- Cabeçalho: Parceria (código), Programa, Situação, Recebedor/Proponente, Repassador/Concedente (links)
  e botão "Gerar Relatório da Parceria" (treinamento 2.39.2). Durante a readequação aparecem a linha
  "Readequação: <situação>" e uma tag verde "Readequação" ao lado do título (manual RS, 2.4.0).
- Abas, por versão:

  | Versão e contexto | Abas |
  |---|---|
  | 2.4.0, Em Captação (manual RS) | Dados, Participantes, Plano de Trabalho, Dados Bancários, Análise, Publicação, Instrumento, **Readequação**, Histórico, Gestão Financeira (com readequação em andamento aparece também Autorização Execução) |
  | 2.37.1, Em Elaboração, recebedor (manual CI) | Proposta (subabas Dados Básicos, Participantes), Plano de Trabalho, **Intervenções**, Dados Bancários, Histórico |
  | 2.39.2, detalhamento do repassador (treinamento) | Proposta, Plano de Trabalho, Dados Bancários, Análise, Publicação, Instrumento, **Alterações**, Autorização Execução, Dados Orçamentários, Histórico |
  | 2.39.2, rascunho do recebedor (treinamento) | Proposta (Dados Básicos, Participantes), Histórico. Programa com plano de trabalho dispensado. |

- Se "Alterações" substituiu "Readequação" na 2.39.2 **não foi visto**. Também não se sabe quando a aba
  "Intervenções" aparece; a hipótese é que dependa de o programa ter plano de trabalho e categoria de
  investimento (Obra).

## Aba Readequação

(manual RS e RA, 2.4.0)

- Botão "Iniciar Readequação" acima da tabela, à direita.
- Tabela: Código da Readequação, Responsável, Data e Hora da Solicitação, Data e Hora da Conclusão,
  Situação, Ações. Vazia: "Nenhuma readequação associada."
- Código: `<código da parceria>-NNN` (ex. de formato `2025-00000044-001`).
- Depois de aprovada: Situação "Aprovada", ação lupa (consultar).

**Modal "Incluir Readequação"**:

| Campo | Tipo | Observação |
|---|---|---|
| Data de Solicitação | leitura | Data do dia. |
| Responsável pela Solicitação | leitura | Usuário logado. |
| Objetivo | textarea (5000) | Sem "(Opcional)". |
| Justificativa | textarea (5000) | Sem "(Opcional)". |

Botões "Cancelar", "Salvar". Sucesso: "(IN001) Iniciar Readequação realizado(a) com sucesso!" e o
sistema abre a aba Plano de Trabalho.

## Plano de Trabalho em readequação

(manual RS, 2.4.0)

**Subaba "Metas e Etapas"**:

- Cartões Valor Total de Custeio, Valor Total de Investimento, Valor Total da Parceria e Período de
  Execução.
- Radio "Como você deseja elaborar o Plano de Trabalho?": "Datas Específicas", "Meses", "Dias".
- "Produto Principal" > "Metas e Etapas", botão "Adicionar Meta".
- Árvore: Código, Nome, Período, Recurso Alocado, Valor, Ações; linha TOTAL.
  - Meta (`01`): pasta verde (adicionar etapa), lápis, lixeira, lupa.
  - Etapa (`01.01`): "+" verde (adicionar item), lápis, lixeira, lupa. Sem item: "Nenhum item informado."
  - Item: lápis, lixeira, lupa.
- "Anexos (Opcional)" no fim.
- Rodapé durante a readequação: "Voltar", "Cancelar Readequação", "Salvar", "Enviar para Análise".

**Modal "Inclusão de Meta"**: Nome da Meta (texto); Descrição da Meta (Opcional) (textarea 1000).
"Cancelar", "Confirmar". A meta nova entra com o próximo código e R$ 0,00. A legenda do manual diz que
nome e descrição são necessários, mas a tela marca a descrição como opcional.

**Modal "Inclusão de Etapa"**: cabeçalho Meta, Período de Execução, Total da Meta. Campos Nome da Etapa;
Período de Execução (início e fim); Descrição da Etapa (Opcional) (1000); Anexos (Opcional).
"Cancelar", "Confirmar".

**Modal "Inclusão de Item"**: cabeçalho Etapa, Período de Execução, Total da Etapa.

| Campo | Tipo | Observação |
|---|---|---|
| Nome do Item | texto | |
| Descrição do Item (Opcional) | textarea (1000) | |
| Unidade de Medida | select pesquisável | Opções **não vistas**. |
| Ocorrência | número | Padrão 1. |
| Valor Unitário | número | "R$ 0,0000" (4 casas). |
| Quantidade | número | "0,0000". |
| Total | leitura | Calculado. |
| Classificação de Despesa | busca + lupa, "?" | Valores **não vistos**. Clique na lupa (regra de `transferegov`). |

**Subaba "Cronogramas"**:

- Cartões Valor Total da Parceria, Planejamento de Gastos, Saldo a Registrar, Período de Execução.
- "Captação de Recursos": Prazo para Captação de Recursos (select; visto "Prazo Máximo Previsto");
  Prazo Limite para Captação Calculado (leitura).
- "Cronograma de Desembolso na Execução da Parceria (Opcional)": tabela Referência, Origem do Recurso,
  Valor, % da Proposta, Ações (lixeira). Linha de inclusão: Referência (`MM/AAAA`), Origem do Recurso
  (ex. "Repasse"), Valor, botão "Adicionar". Referência errada: "Formato inválido".
- Rodapé igual ao de Metas e Etapas.

Confirmação e mensagem depois de "Enviar para Análise" e de "Cancelar Readequação": **não vistas**.

## Aba Análise (repassador)

(manual RA, 2.4.0)

- Cabeçalho antes de iniciar: "Readequação: Em Análise (Proposta Aprovada e Plano de Trabalho Enviado
  para Análise)"; depois: "... Plano de Trabalho Em Análise)".
- Painel em três blocos: "Proposta Aprovada" (Técnica, Financeira em verde); "Plano de Trabalho em
  Análise" (vira "Plano de Trabalho Aprovado"); "Resultado Geral" "Em Análise" (vira "Resultado Geral
  Após Conclusão": "Aprovada").
- Tabela "Análises da Readequação <código>": Tipo de Análise, Fase, Resultado da Análise, Data e Hora
  da Análise, Responsável, Ações (lápis, lupa, lixeira). Vazia: "Nenhuma análise associada." Expansor
  "Histórico de Análises".
- "+" (tooltip "Adicionar") só aparece depois de "Iniciar Análise".
- Rodapé antes: "Voltar", "Iniciar Análise". Depois: "Voltar", "Estornar Início", "Encaminhar para
  Complementação", "Concluir Análise".

**Modal "Inclusão da Análise da Parceria"**:

| Campo | Tipo | Observação |
|---|---|---|
| Tipo de Análise | checkboxes | "Técnica", "Jurídica", "Financeira", "Mérito". Técnica e Financeira são obrigatórias. Quando usar Jurídica e Mérito: **não visto**. |
| Fase da Análise | leitura | "Plano de Trabalho". |
| Resultado da Análise | select pesquisável | Só "Aprovada" foi visto. |
| Parecer | textarea (5000) | |
| Responsáveis pela Análise | select + "+" | Tabela CPF, Nome, Cargo/Função, Ações. Vazia: "Nenhum Responsável associado." |
| Anexos (Opcional) | tabela + "+" | |

Botões "Cancelar", "Salvar".

**"Concluir Análise"**: diálogo "(AT012) A análise será concluída. Deseja continuar?" ("Não", "Sim").
Depois: "(IN001) Alteração realizado(a) com sucesso!". A linha "Readequação" some do cabeçalho, a
Situação da parceria segue "Em Captação" e a aba Readequação mostra "Aprovada". O manual não diz se dá
para desfazer.

Diálogos de "Encaminhar para Complementação" e "Estornar Início": **não vistos**.

## Bloqueio durante a readequação

(manual RA, 2.4.0) "Durante o processo de Readequação a parceria fica bloqueada para realização de
outros comandos." Na Edição da Parceria aparecem as mensagens AT023 (ver [Mensagens](#mensagens)) e o
"Salvar" do rodapé fica desabilitado.

## Intervenção e ID Obrasgov.br

(manual CI, 2.37.1) Parceria "Em Elaboração", Edição da Parceria > aba "Intervenções". A Situação "Em
Elaboração" e o rodapé "Voltar", "Salvar Rascunho", "Enviar para Análise" são da proposta. O manual não
diz se a intervenção é exigida antes de enviar a proposta para análise.

Perfis aceitos (manual CI), basta um: "Gestor Executor - Especiais - Nível 1 ( Intermediária )", "Gestor
Recebedor - Atos Preparatórios - nível 1", "Cadastrador de Ente Municipal - Nível 1 (Intermediária)". "O
Cadastrador de Usuário do Ente/Entidade poderá dar o perfil para os usuários."

**Lista**: botão "Enviar ao Obrasgov" (desabilitado com a lista vazia) e "+" circular à direita.
Tabela: Identificador no Obrasgov, (colunas do meio **não vistas**), Situação, Ação.

**Intervenção**: abas "Dados Gerais", "Georreferenciamento"; depois do envio, também "Histórico".
Título depois de salvo: "Edição da Intervenção".

**Dados Gerais**:

| Campo | Tipo | Observação |
|---|---|---|
| Identificador no Obrasgov | leitura | "-" até o envio; depois, link com o ID. |
| Situação | leitura | "Em Elaboração". |
| Nome do Projeto | texto | |
| Data Inicial Prevista / Data Final Prevista | datas | O intervalo, em meses, não pode passar da duração do plano de trabalho (ER400). |
| Investimento Previsto (R$) | número | |
| Espécie da Intervenção | select pesquisável | Vistos "Construção", "Ampliação", "Reforma", "Recuperação"; a lista tem mais. |
| Meta Global | textarea (5000) | Resultados ou dimensões finais da intervenção. |

**Classificação de Intervenção**: Eixo (Opcional), Tipo (Opcional), Subtipo (Opcional), em cascata
(cada um habilita o seguinte). "+" adiciona a linha; tabela Eixo, Tipo, Subtipo, Ações. Vazia: "Nenhum
item encontrado". Ex.: "Social" / "Infraestrutura Urbana e Mobilidade" / "Urbanização".

**Perguntas** (Sim/Não, padrão Não). Cada "Sim" exige justificativa:

- "Este projeto de investimento em infraestrutura é estruturante?"
- "A intervenção está em operação?"
- "A intervenção tem relação com o Plano Nacional de Política Pública?" (Sim abre "Plano Nacional de
  Política Pública Vinculado", 2000)
- "A intervenção está vinculada ao PPA?"
- "Possui estudo de viabilidade?"

Os campos que os outros "Sim" abrem: **não vistos**.

**Outras Informações Relevantes** (todos opcionais): Quantidade de Empregos Gerados, População
Beneficiada, Descrição da População Beneficiada (500), "A obra foi modelada em BIM?", Observações sobre a
Intervenção (2000).

**Georreferenciamento**: "Coordenadas". Aviso: "O formato do dado (latitude / longitude) é numérico,
positivo ou negativo, com 1 ou 2 digitos antes da virgula e 5 digitos após a virgula. Ex.: -15,62308".
Campos Latitude e Longitude + "+". Tabela Latitude, Longitude, Restrições, Ações. O texto do manual
fala em ponto ("DD.DDDDD"), mas a tela usa vírgula: siga a tela.

**Rodapé da intervenção**: antes do envio "Voltar", "Salvar Rascunho", "Enviar ao Obrasgov"; depois
"Voltar", "Salvar". Ordem obrigatória: "Salvar Rascunho" e só depois "Enviar ao Obrasgov". Pendências
impedem o envio e aparecem como mensagem.

## Mensagens

Códigos vistos só nos manuais (não estão em `transferegov/erros.md`):

| Código | Texto | Onde | O que fazer |
|---|---|---|---|
| IN001 | "(IN001) Iniciar Readequação realizado(a) com sucesso!" | Modal Incluir Readequação | Readequação criada; parceria bloqueada. |
| IN001 | "(IN001) Envio ao Obrasgov da intervenção <Nome do Projeto> realizado(a) com sucesso!" | Enviar ao Obrasgov | Anote o Identificador no Obrasgov. |
| AT012 | "(AT012) A análise será concluída. Deseja continuar?" | Concluir Análise | "Sim" só com confirmação separada do usuário. |
| AT023 | "(AT023) Não é possível incluir ou assinar instrumento enquanto existir uma readequação "Em Andamento"." | Edição da Parceria | Termine ou cancele a readequação antes. |
| AT023 | "(AT023) Não é possível editar a Parceria enquanto existir uma readequação "Em Andamento"." | Edição da Parceria | Idem. |
| ER400 | "(ER400) O período compreendido entre a Data Inicial e Data Final previstas para a Intervenção, em "meses", na intervenção com Nome do Projeto "<nome>", não pode ser superior à duração do Plano de Trabalho." | Enviar ao Obrasgov | Encurte as datas previstas com o usuário, salve o rascunho e envie de novo. |

## Lacunas

- Nada desta skill foi visto no treinamento 2.39.2. A aba "Readequação" pode ter virado "Alterações".
- Perfis exigidos para solicitar e analisar readequação.
- Readequação fora da captação (ex. termo de fomento Em Execução) e alteração de outras abas.
- Confirmação e mensagem de "Enviar para Análise", "Cancelar Readequação", "Encaminhar para
  Complementação", "Estornar Início"; exclusão de meta, etapa e item.
- O que o recebedor vê numa complementação e como reenvia.
- Se o "Concluir Análise" é bloqueado sem as análises Técnica e Financeira, e com que mensagem.
- Como registrar um resultado diferente de "Aprovada" e o efeito disso.
- Opções de Resultado da Análise, Unidade de Medida, Classificação de Despesa, Origem do Recurso,
  Prazo para Captação, Eixo/Tipo/Subtipo e Espécie da Intervenção.
- Quando a aba Intervenções aparece; colunas do meio da lista e mensagem de lista vazia; significado de
  "Restrições"; quantas coordenadas; edição, reenvio ou exclusão depois do ID.
- Limites de arquivo dos anexos de etapa e de análise.
- Conteúdo das abas Autorização Execução e Gestão Financeira.
