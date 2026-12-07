---
name: listas
description: Use when filling a Transferegov.br plano de trabalho item or proposta field that needs a code or list value - classificação da despesa / natureza de despesa (339030, 449052, Custeio 33, Investimento 44, GND), unidade de medida, resultados esperados e indicadores, or the declaration templates (capacidade técnica, sobreposição de recursos, responsabilidade).
---

# Listas de consulta do Transferegov

**REQUIRED BACKGROUND:** use `transferegov:transferegov`.

## Visão geral

São as tabelas oficiais publicadas junto dos manuais da Gestão de Parcerias. Elas alimentam campos do
plano de trabalho (classificação da despesa e unidade de cada item) e da proposta (resultados esperados).
Detalhes, regras e a lista de unidades completa: **`referencia.md`** nesta pasta.

| Arquivo | Conteúdo | Escopo |
|---|---|---|
| `classificacao-despesa.tsv` | 3.669 códigos de natureza da despesa (6 e 8 dígitos) | Genérico |
| `referencia.md` §4 | 85 unidades de medida (sigla e nome) | Genérico |
| `referencia.md` §3 | Como montar o código e 15 códigos recomendados | Lei de Incentivo à Reciclagem (MMA) |
| `referencia.md` §5 | 19 resultados esperados com indicador | Lei de Incentivo à Reciclagem (MMA) |
| `referencia.md` §6 | Modelos de declaração | Lei de Incentivo à Reciclagem (MMA) |

O que é da Lei de Incentivo à Reciclagem vale como **exemplo**. Para outro programa (ex. emenda estadual),
as regras são as do próprio programa: confira o Detalhamento do Programa.

## Classificação da despesa

O código tem 6 dígitos: categoria econômica (3 corrente, 4 capital), GND (2º dígito), modalidade (3º e 4º),
elemento (5º e 6º). Os de 8 dígitos são subelementos. Colunas do TSV:
`codigo  descricao  categoria_lista  cat_economica  gnd  modalidade  elemento  subelemento  pagina`.

Busca:

```bash
grep -i 'material de consumo' classificacao-despesa.tsv   # por nome
grep -P '^3390' classificacao-despesa.tsv                 # custeio, aplicação direta
grep -P '^4490' classificacao-despesa.tsv                 # investimento, aplicação direta
```

- **GND é o 2º dígito do código**, não a coluna `categoria_lista`: a lista chama de "Investimento" também
  GND 5 e 6. Isso importa para o ER148 (GND4 sem categoria de Investimento).
- Na tela do item, a classificação é uma busca por nome ou código. Se Custeio (33) ou Investimento (44)
  não aparece, o programa não autorizou essa categoria.
- Na tela do item (treinamento 2.39.2) a busca lista **os dois níveis**: "339036 - OUTROS SERVIÇOS DE
  TERCEIROS - PESSOA FÍSICA" (6 dígitos) e "33903606 - ... => SERVIÇOS TÉCNICOS PROFISSIONAIS" (8). Busca
  por nome funcionou; digite devagar (a busca reage a teclas, não a `fill`). Escolha da lista que o
  sistema mostrar; não digite um código que a busca não retornou.

## Unidades de medida

Na tela do item, o combobox mostra **só o nome** ("UNIDADE", "AMPOLA", 81 opções), não a sigla. Use o
nome exatamente como em `referencia.md` §4. Cuidado com acento e símbolo no select
pesquisável (`MÊS`, `CÓPIA`, `T/KM²`). Não há "População", "Pessoas", "Serviço" nem "Diária": se o item
pedir uma unidade que não existe, pergunte ao usuário qual usar.

## Erros comuns

| Sintoma | Correção |
|---|---|
| Código de despesa não aparece na busca do item | Categoria não autorizada no programa, ou modalidade diferente. Mostre ao usuário as opções que a busca retornou. |
| ER148 por causa de um código 45/46 | Esses são GND 5/6, não Investimento (GND 4). Confira o 2º dígito. |
| Unidade "não encontrada" | Busque pela sigla e pelo nome; sem correspondência, pergunte. |
