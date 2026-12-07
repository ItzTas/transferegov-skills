# Telas do Relatório de Execução

Fontes:
- **(manual, v2.27.1)**: tutoriais "Relatório de Execução" do concedente/repassador (C) e do
  proponente/recebedor (P), capturas da versão 2.27.1. Nenhuma captura mostra a barra de endereço.
- **(treinamento 2.39.2)**: ambiente de treinamento, dezembro de 2026. Só o menu e a URL da consulta
  foram vistos; nenhuma tela desta fase foi aberta.

Onde o manual e a versão atual podem divergir, a tela atual vale. Confira com `browser_snapshot`. As
páginas da Esteira ficam dentro de iframe: use as refs do snapshot, não seletores CSS de página
(treinamento 2.39.2).

## Índice

1. [Menu e URLs](#menu-e-urls)
2. [Programa: aba Configuração de Anexos](#programa-aba-configuracao-de-anexos)
3. [Lista de Parcerias](#lista-de-parcerias)
4. [Relatórios de Execução da parceria](#relatorios-de-execucao-da-parceria)
5. [Relatório: aba Dados (proponente)](#relatorio-aba-dados-proponente)
6. [Modal Anexo](#modal-anexo)
7. [Relatório: aba Dados (concedente)](#relatorio-aba-dados-concedente)
8. [Relatório: aba Análise](#relatorio-aba-analise)
9. [Mensagens](#mensagens)
10. [Divergências](#divergencias)
11. [Lacunas](#lacunas)

## Menu e URLs

| Tela | Caminho | URL | Fonte |
|---|---|---|---|
| Consulta do Relatório de Execução | ☰ > Execução > Relatório de Execução | `/ep-atos-prep-web/atos-prep/relatorio-execucao/consulta` | treinamento 2.39.2 (href do menu) |
| Gerenciar Programa | ☰ > Programa | `/ep-atos-prep-web/atos-prep/programa/consulta` | treinamento 2.39.2 |
| Edição do relatório, aba Análise | lápis na lista | **não visto** | |

O menu muda com o perfil. Perfis citados no manual (p. 2 de cada um):
- "Gestor Repassador - Relatório de Execução - nível 1" (C)
- "Gestor Recebedor - Relatório de Execução - nível 1" (P)

Os perfis vistos em Cadastro na 2.39.2 seguem o formato "... - Nível 1 ( Intermediária )". O rótulo
atual destes dois **não foi visto**.

## Programa: aba Configuração de Anexos

(manual, v2.27.1, C p. 10-14). Feito **uma vez por programa**, não a cada parceria.

- Acesso: ☰ > Programa > "Código do Programa (Opcional)" (`0000-00000`) > "Pesquisar" > lápis em
  "Ações". No exemplo o programa estava "Disponibilizado", com tag "Recebendo".
- "Permitir inclusão de anexos do tipo 'Outros'?" radio Sim/Não (Sim, aparentemente desabilitado).
- "Tipos de Anexo":
  - "Tipo": texto, placeholder "Informe o tipo de anexo". Ex. do manual: "Relatório
    fotográfico/Declaração de recebimento de bem/Nota Fiscal".
  - Funcionalidade: select, placeholder "Selecione a funcionalidade".
  - "+" adiciona a linha. A tabela tem a coluna "Obrigatório" (checkbox) (`transferegov/telas.md`).
- Funcionalidades vistas na 2.39.2 (`transferegov/telas.md`): Análise Relatório de Execução, Análises,
  Dados, Instrumento, Intervenções, Outros, Plano de Trabalho, Publicações, Relatório de Execução,
  Subrogação.
- Rodapé: "Voltar" | **"Salvar"** (programa disponibilizado, manual). Mensagem de sucesso **não
  vista**.

## Lista de Parcerias

(manual, v2.27.1, C p. 17, P p. 11). Mesma tela para os dois perfis. Título "Lista de Parcerias".

| Campo | Tipo | Observação |
|---|---|---|
| Código da Parceria (Opcional) | texto, `0000-00000000` | Use este. |
| Ente Recebedor/Proponente | busca + lupa | "Pesquise e selecione um Ente Recebedor/Proponente" |
| Situação da Parceria (Opcional) | select | Valores da 2.39.2 em Gestão da Parceria: Em Elaboração, Em Análise, Aprovada, Rejeitada, Assinada, Em Captação, Em Execução, Em Prestação de Contas, Inativa. Se valem aqui, **não visto**. |
| Situação da Análise da Proposta (Opcional) | select | |
| Período de Envio da Proposta para Análise | 2 datas (Início, Fim) | |
| Tags (Opcional) | radio | "Parcerias Aguardando o Repassador/Concedente" / "Parcerias Aguardando o Recebedor/Proponente" |
| Cadastrada Via Integração, Situação da Readequação, Número Externo, Possui Empenho, Possui Anexo | opcionais | "Possui Anexo" aparece desabilitado. |
| Programa / Recebedor/Proponente / Prestação de Contas | seções recolhíveis | Conteúdo **não visto**. |

Botões "Limpar", "Pesquisar". Tabela: Código da Parceria / Ente Repassador / Concedente / Ente
Recebedor / Proponente / Situação da Parceria / Situação da Análise / Ações (lápis, olho).

## Relatórios de Execução da parceria

(manual, v2.27.1, C p. 18, P p. 13)

- Cabeçalho: Parceria, Programa, Situação, Recebedor/Proponente, Repassador/Concedente (com links).
- Aba "Relatórios de Execução". Filtro "Tipo (Opcional)" com valor "Todos"; outras opções **não
  vistas**.
- "+" à direita, só para o proponente: inclui um novo relatório.
- Colunas: Sequencial / Período de Referência / Responsável pela Inclusão / Data e Hora da Inclusão /
  Tipo / Data e Hora da Conclusão / Situação / Ação (lápis, olho).
- Exemplo: "001", "01/12/2025 a 31/12/2025", Tipo "Parcial", Situação "Enviada para Análise".
- Cada envio ganha um Sequencial novo. Relatórios parciais não precisam cobrir toda a vigência (P p. 14).

## Relatório: aba Dados (proponente)

(manual, v2.27.1, P p. 14-17)

| Campo | Tipo | Observação |
|---|---|---|
| Período de Referência | 2 date pickers | Sem "(Opcional)". |
| Situação | leitura | "Em Elaboração" |
| Anexos (Opcional) | tabela + "+" + download em lote | Colunas: checkbox / Descrição / Tipo de Anexo / Nome do Arquivo / Data e Hora / Incluído por / Ações. |

- Não há campo "Tipo" (Parcial/Final) no formulário, embora a lista mostre essa coluna.
- Ações do anexo: lixeira enquanto o relatório não foi enviado; depois de salvo, aparece download. "Os
  anexos podem ser excluídos" só enquanto o relatório não é enviado (P p. 16).
- Rodapé na inclusão: "Voltar" | "Salvar Rascunho". Depois de salvo: "Salvar Rascunho" | "Enviar para
  Análise".

## Modal Anexo

(manual, v2.27.1, P p. 15)

| Campo | Tipo | Obrigatório |
|---|---|---|
| Anexo | upload, "Selecione os arquivos" | sim |
| Tipo de Anexo | select, "Selecione o Tipo de Anexo" | sim |
| Descrição (Opcional) | texto | não |

- Faixa: "Tipos e tamanhos de arquivos permitidos: Planilhas (60 MB), Documentos (60 MB), Imagens
  (1 MB), Vídeos (60 MB)".
- Botões "Cancelar" / "Confirmar". Os tipos listados vêm da Configuração de Anexos do programa; quais
  funcionalidades alimentam este select **não foi visto**.

## Relatório: aba Dados (concedente)

(manual, v2.27.1, C p. 19-20)

- Abas de 1º nível: "Relatório(s) de Execução" | "Histórico". Sub-abas: "Dados" | "Análise".
- Leitura: Sequencial, Data e Hora da Inclusão, Responsável pela Inclusão, Período de Referência, Tipo,
  Situação ("Enviada para Análise"), Data e Hora da Conclusão.
- Anexos: mesma tabela do proponente, com download na coluna Ações.

## Relatório: aba Análise

(manual, v2.27.1, C p. 21-26)

- Antes de iniciar: rodapé com **"Iniciar Análise"**.
- Depois: blocos "Relatório de Execução" (selos "Análise Física", "Análise Financeira") e "Resultado
  Geral Após Conclusão" (selo "Em Análise"); "+" à direita; lista de análises abaixo (título cortado).
- Modal **"Inclusão da Análise do Relatório de Execução"**:

| Campo | Tipo | Observação |
|---|---|---|
| Tipo de Análise | checkboxes "Física", "Financeira" | Pode marcar as duas. |
| Resultado da Análise | select | "Aprovada", "Rejeitada", "Complementação solicitada", "Aprovada com Ressalvas". Parece obrigatório. |
| Parecer | textarea | Limite **não visto**. |
| Responsáveis pela Análise | select + "+" | Tabela CPF / Nome / Cargo/Função / Ações. O usuário logado entra sozinho; outros usuários cadastrados entram como coautores. |
| Anexos (Opcional) | tabela + "+" | Vazio: "Nenhum anexo informado." O manual sugere anexar o documento do SEI. |

  Botões "Cancelar" / "Salvar".
- Rodapé depois de registrar o parecer: "Estornar Análise" | "Enviar para Complementação" | "Concluir
  Análise".
- Rodapé depois de concluir: "Estornar Conclusão" ("Mesmo após parecer conclusivo, é possível estornar
  análise.", C p. 26).

## Mensagens

| Código | Texto | Onde | Fonte |
|---|---|---|---|
| IN001 | "(IN001) Enviar para Análise realizado(a) com sucesso!" | Proponente, após "Enviar para Análise" | manual, v2.27.1 (P p. 18) |

Nenhuma mensagem AT ou ER desta fase aparece nos manuais. Se surgir uma, anote código e texto exatos.

## Divergências

- **Funcionalidade do tipo de anexo:** o aviso do manual pede "tipologia 'Relatório de Execução'" (C p.
  3); o passo a passo manda escolher "Análise Relatório de Execução" (C p. 14). O nome sugere que
  "Relatório de Execução" serve aos anexos do proponente e "Análise Relatório de Execução" aos do
  parecer. Não confirmado: a escolha é do usuário.
- **Lápis em programa "Disponibilizado":** o manual mostra lápis e edição da Configuração de Anexos num
  programa disponibilizado; `transferegov/telas.md` (2.39.2) diz que o lápis só aparece em "Em
  Elaboração". Se não houver lápis, pare e pergunte.
- **Botão de gravação do programa:** "Salvar" no manual (programa disponibilizado); `transferegov/telas.md`
  só registra "Salvar Rascunho" e "Disponibilizar" (programa em elaboração).
- **Abas do programa:** o manual mostra "Contrapartida" e uma aba cortada ("So..."). A aba
  Contrapartida também apareceu no Detalhamento do Programa no treinamento 2.39.2.

## Lacunas

- Nenhuma tela desta fase foi aberta no treinamento: rótulos, botões e URLs de edição são da 2.27.1.
- Como se define o Tipo do relatório (Parcial/Final) e as opções do filtro "Tipo".
- Mensagens de "Salvar" na Configuração de Anexos, "Salvar Rascunho" do relatório, "Iniciar Análise",
  "Salvar" do parecer, "Enviar para Complementação", "Concluir Análise" e dos estornos; se há diálogo
  AT de confirmação em algum deles.
- Validações: anexo obrigatório faltando, período inválido ou fora da vigência.
- Fluxo do proponente após "Complementação solicitada" (reabrir, editar, reenviar).
- Situações do relatório além de "Em Elaboração" e "Enviada para Análise".
- Efeito da conclusão sobre a Situação da Parceria (ex. passagem para "Em Prestação de Contas").
- Conteúdo da aba "Histórico" e da lista de análises.
- Valores dos selects e das seções recolhíveis da Lista de Parcerias.
- Função do terceiro ícone de ação em Gerenciar Programa e do marcador amarelo na tabela de anexos.
- Limites de caracteres do Parecer e da Descrição do anexo.
