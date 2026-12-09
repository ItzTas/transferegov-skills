# Perfis de usuário: o que cada um faz

Fonte: catálogo de perfis do ambiente de treinamento (versão 2.39.2), tela ☰ > Cadastro > Perfil
(`/ep-cadastro-web/cadastro/usuario/perfil`), lido em dezembro de 2026. São 34 perfis. Produção pode
ter outros perfis ou permissões diferentes: na dúvida, abra a mesma tela lá ("Visualizar" em cada perfil).

Como ler: cada perfil lista só as operações **além** das do "Acesso Livre", que todo usuário tem
(consultar e detalhar quase tudo). "(restrito)" = operação que exige Perfil Restrito (com processo SEI e
ofício no cadastro do usuário).

## Resumo para escolher o perfil

| Quero que a pessoa... | Perfil |
|---|---|
| Crie e disponibilize programas, cadastre parlamentar estadual, analise propostas (lado do órgão que repassa) | Gestor Repassador - Atos Preparatórios - nível 1 |
| Ajude o gestor repassador na execução, sem todas as permissões dele (só em Ente Federal ou Empresa/Consórcio; num ente estadual não aparece) | Executor Repassador - Atos Preparatórios - nível 1 |
| Crie e envie propostas e plano de trabalho (lado da OSC/ente que recebe) | Gestor Recebedor - Atos Preparatórios - nível 1 |
| Inclua e autorize pagamentos OPP como gestor financeiro | Gestor Recebedor - GF - Gestor Financeiro OPP - Nível 1 |
| Autorize pagamentos OPP como ordenador de despesas (pessoa diferente do GF) | Gestor Recebedor - GF - Ordenador de Despesas OPP - Nível 1 |
| Só inclua OPPs, sem autorizar | Operador Recebedor - GF - Operador Financeiro OPP - Nível 1 |
| Mantenha o cadastro da unidade (usuários, mandatos, dados) | Cadastrador de <tipo da unidade> - Nível 1 |

Os nomes acima estão exatamente como no catálogo (inclusive "nível" minúsculo em alguns). No combobox
do cadastro de usuário eles podem aparecer com o sufixo "( Intermediária )".

## Em que tipo de unidade cada perfil pode ser dado

Cada perfil só pode ser dado a usuários de certos tipos de unidade. O cadastro de usuário de uma
unidade só oferece os perfis do tipo dela. Fonte: campo "vínculos" do catálogo
(`GET /ep/api/cadastro/perfil`) e lista da tela de usuário
(`/ep/api/cadastro/perfil/selecionavel?tipoUnidade=<tipo>`), treinamento 3.2.0, 09/12/2026.

| Perfil | Tipos de unidade |
|---|---|
| Gestor Repassador - Atos Preparatórios - nível 1 | Ente Federal, Ente Estadual/Distrital, Empresa/Consórcio |
| Executor Repassador - Atos Preparatórios - nível 1 | Ente Federal, Empresa/Consórcio |
| Gestor Recebedor - Atos Preparatórios - nível 1 | Ente Federal, Ente Estadual/Distrital, Ente Municipal, Colegiado, Terceiro Setor, Pessoa Física, Empresa/Consórcio |
| Gestor Recebedor - GF - Gestor Financeiro OPP, Ordenador de Despesas OPP, Operador Financeiro OPP | Ente Estadual/Distrital, Ente Municipal, Fundo, Colegiado, Terceiro Setor, Pessoa Física, Empresa/Consórcio |
| Gestor Recebedor - FaF - Nível 1 e 2 | Ente Estadual/Distrital, Ente Municipal, Fundo |
| Gestor Repassador - FaF - Nível 1 e 2 | Ente Federal, Fundo |
| Gestor  Executor - Especiais - Nível 1 | Ente Estadual/Distrital, Ente Municipal, Fundo |
| Gestor Recebedor - Especiais - Nível 1 | Ente Estadual/Distrital, Ente Municipal |
| Perfis de TED e os demais de Transferências Especiais | Ente Federal |
| Cadastrador de \<tipo\> | Só o próprio tipo (Cadastrador de Fundo - FaF → Fundo) |

Consequências:

- **Fundo não tem perfil de Atos Preparatórios no treinamento**, e lá não cria programa nem envia
  proposta. **Em produção é diferente**: há perfis a mais para Fundo (ex. "Gestor Repassador - Fundo
  Específico - Nível 1") e o FUNDES de Roraima cria programa. Veja `fundos.md`.
- **Ente Municipal não tem Gestor Repassador de Atos Preparatórios**: município só entra como recebedor.
- Para ajudar o gestor repassador num ente estadual, não há Executor Repassador. A opção é dar outro
  "Gestor Repassador - Atos Preparatórios".

## Esteira de Parcerias (convênios, fomento, emendas)

### Gestor Repassador - Atos Preparatórios - nível 1

- **Atos Preparatórios**
  - Ajuste no Plano de Trabalho: Assinar, Cancelar, Consultar, Detalhar, Download arquivo, Inserir Anexo, Publicar, Salvar
  - Autorização de Execução: Autorizar
  - Dados Orçamentários: Consultar Documento Hábil, Consultar Empenho, Consultar Histórico da Ordem de Pagamento, Consultar Histórico do Documento Hábil, Consultar Histórico do Empenho, Consultar Ordem de Pagamento, Detalhar Documento Hábil, Detalhar Empenho, Detalhar Ordem de Pagamento, Incluir Minuta de Empenho
  - Domicílio Bancário: Consultar, Solicitar Abertura de Conta
  - Histórico da Parceria: Comparar, Consultar, Detalhar
  - Instrumento: Assinar Responsável, Assinar testemunha, Download anexo, Inserir Anexo, Salvar
  - Parlamentar Estadual: Consultar, Detalhar, Editar, Histórico, Inserir
  - Programa: Disponibilizar, Editar, Inserir, Inserir Anexo
  - Proposta: Editar, Editar Análise, Editar Conta Bancária (Simples), Extrato, Habilitar/Desabilitar OPP, Histórico da Intervenção, Inserir Anexo, Inserir Análise, Realizar Análise, Remover Análise, Solicitar Abertura de Conta
  - Publicação da Parceria: Consultar, Detalhar, Download anexo, Inserir Anexo, Registrar, Remover
  - Publicação em Lote: Inserir Anexo, Registrar
- **Cadastro**
  - Colegiado: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Empresa ou Consórcio: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Ente Estadual/Distrital: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Ente Federal: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Ente Municipal: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Fundo: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Pessoa Física: Consultar, Detalhar, Histórico
  - Terceiro Setor: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Usuário: Consultar, Detalhar, Histórico
  - Usuário / Perfil: Consultar, Detalhar
- **Gestão Financeira**
  - Banco: Consultar, Consultar Agência, Detalhar, Detalhar Agência
  - Classificar Ingresso: Consultar, Detalhar
  - Extrato Bancário: Consultar, Detalhar
- **Relatório de Execução**
  - Relatório de Execução: Download anexo, Editar, Editar Análise, Enviar para Análise, Histórico, Inserir, Inserir Anexo, Inserir Análise, Realizar Análise, Remover Análise

### Executor Repassador - Atos Preparatórios - nível 1

Só pode ser dado em Ente Federal ou Empresa/Consórcio. Num ente estadual ele não aparece na lista.

- **Atos Preparatórios**
  - Instrumento: Assinar testemunha, Download anexo, Inserir Anexo, Salvar
  - Programa: Editar, Inserir
  - Proposta: Extrato
  - Publicação da Parceria: Consultar, Detalhar, Download anexo, Inserir Anexo, Registrar
  - Publicação em Lote: Inserir Anexo, Registrar
- **Cadastro**
  - Colegiado: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Empresa ou Consórcio: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Ente Estadual/Distrital: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Ente Federal: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Ente Municipal: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Fundo: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Pessoa Física: Consultar, Detalhar, Histórico
  - Terceiro Setor: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Usuário: Consultar, Detalhar, Histórico
  - Usuário / Perfil: Consultar, Detalhar
- **Gestão Financeira**
  - Banco: Consultar, Detalhar
  - Classificar Ingresso: Consultar, Detalhar
  - Extrato Bancário: Consultar, Detalhar

### Gestor Recebedor - Atos Preparatórios - nível 1

- **Atos Preparatórios**
  - Ajuste no Plano de Trabalho: Assinar, Consultar, Detalhar, Download arquivo, Inserir Anexo, Salvar
  - Autorização de Execução: Solicitar
  - Dados Orçamentários: Consultar Documento Hábil, Consultar Empenho, Consultar Histórico da Ordem de Pagamento, Consultar Histórico do Documento Hábil, Consultar Histórico do Empenho, Detalhar Documento Hábil, Detalhar Empenho, Detalhar Ordem de Pagamento
  - Domicílio Bancário: Consultar
  - Histórico da Parceria: Comparar, Consultar, Detalhar
  - Instrumento: Assinar Responsável, Assinar testemunha, Download anexo, Inserir Anexo, Salvar
  - Parlamentar Estadual: Consultar, Detalhar
  - Proposta: Editar, Editar Conta Bancária (Simples), Enviar para Análise, Extrato, Histórico da Intervenção, Inserir, Inserir Anexo
  - Publicação da Parceria: Consultar, Detalhar, Download anexo
  - Readequação: Cancelar, Iniciar
- **Cadastro**
  - Colegiado: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Empresa ou Consórcio: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Ente Estadual/Distrital: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Ente Federal: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Ente Municipal: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Fundo: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Pessoa Física: Consultar, Detalhar, Histórico
  - Terceiro Setor: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Usuário: Consultar, Detalhar, Histórico
  - Usuário / Perfil: Consultar, Detalhar
- **Gestão Financeira**
  - Banco: Consultar, Consultar Agência, Detalhar, Detalhar Agência
  - Classificar Ingresso: Consultar, Detalhar
  - Extrato Bancário: Consultar, Detalhar
- **Relatório de Execução**
  - Relatório de Execução: Download anexo, Editar, Editar Análise, Enviar para Análise, Histórico, Inserir, Inserir Anexo, Inserir Análise

## Pagamentos (OPP) do recebedor

### Gestor Recebedor - GF - Gestor Financeiro OPP - Nível 1

- **Gestão Financeira**
  - Análise da Classificação de Ingresso: Consultar, Detalhar
  - Autorizar OPP GF: Autorizar/Rejeitar, Consultar
  - Autorizar OPP OD: Consultar
  - Banco: Consultar, Consultar Agência, Detalhar, Detalhar Agência
  - Classificar Ingresso: Consultar, Detalhar
  - Extrato Bancário: Consultar, Detalhar
  - OPP: Consultar, Detalhar, Inserir, Inserir Anexo, Remover Anexo
  - Perfil OD-OPP: Consultar

### Gestor Recebedor - GF - Ordenador de Despesas OPP - Nível 1

- **Gestão Financeira**
  - Análise da Classificação de Ingresso: Consultar, Consultar Anexo, Detalhar
  - Autorizar OPP GF: Consultar
  - Autorizar OPP OD: Autorizar/Rejeitar (restrito), Consultar
  - Banco: Consultar, Consultar Agência, Detalhar, Detalhar Agência
  - Classificar Ingresso: Consultar, Detalhar, Editar, Inserir, Remover
  - Extrato Bancário: Consultar, Detalhar
  - OPP: Consultar, Detalhar, Inserir, Inserir Anexo
  - Perfil OD-OPP: Consultar

### Operador Recebedor - GF - Operador Financeiro OPP - Nível 1

- **Gestão Financeira**
  - Análise da Classificação de Ingresso: Consultar, Consultar Anexo, Detalhar
  - Autorizar OPP GF: Consultar
  - Autorizar OPP OD: Consultar
  - Banco: Consultar, Consultar Agência, Detalhar, Detalhar Agência
  - Classificar Ingresso: Consultar, Detalhar, Editar, Inserir
  - Extrato Bancário: Consultar, Detalhar
  - OPP: Consultar, Detalhar, Inserir, Inserir Anexo, Remover, Remover Anexo
  - Perfil OD-OPP: Consultar
  - Tipos de Operação: Consultar, Detalhar

## Cadastradores

### Cadastrador de Colegiado - Nível 1

_Este perfil é fixo no sistema. Ele é utilizado para indicação dos Responsáveis pela manutenção dos Cadastros._

- **Cadastro**
  - Colegiado: Ativar/Inativar Usuário, Consultar Anexo, Consultar Anexo do Mandato, Editar, Editar Mandato, Editar Usuário, Histórico, Inserir, Inserir Anexo, Inserir Anexo do Mandato, Inserir Mandato, Inserir Usuário, Remover Mandato, Remover Usuário
  - Empresa ou Consórcio: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Ente Estadual/Distrital: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Ente Federal: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Ente Municipal: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Fundo: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Pessoa Física: Consultar, Detalhar
  - Terceiro Setor: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Usuário: Ativar/Inativar, Ativar/Inativar Vínculo Usuário, Consultar, Detalhar, Editar, Histórico, Remover Vínculo Usuário
  - Usuário / Perfil: Consultar, Detalhar
- **Fundo a Fundo**
  - Planos de Ação: Consultar Análise, Consultar Item de Despesa, Consultar Meta, Detalhar, Detalhar Análise, Listar
  - Programa: Consultar Beneficiário, Consultar Condicionantes, Consultar Meta, Detalhar, Detalhar Beneficiário, Listar
  - Solicitação de Alteração da Vigência: Detalhar, Listar
  - Termo de Adesão: Detalhar, Listar

### Cadastrador de Empresa ou Consórcio - Nível 1

_Este perfil é fixo no sistema. Ele é utilizado para indicação dos Responsáveis pela manutenção dos Cadastros._

- **Cadastro**
  - Colegiado: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Empresa ou Consórcio: Ativar/Inativar Usuário, Consultar Anexo, Consultar Anexo do Mandato, Editar, Editar Mandato, Editar Usuário, Histórico, Inserir, Inserir Anexo, Inserir Anexo do Mandato, Inserir Mandato, Inserir Usuário, Remover Mandato, Remover Usuário
  - Ente Estadual/Distrital: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Ente Federal: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Ente Municipal: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Fundo: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Pessoa Física: Consultar, Detalhar
  - Terceiro Setor: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Usuário: Ativar/Inativar, Ativar/Inativar Vínculo Usuário, Consultar, Detalhar, Editar, Histórico, Remover Vínculo Usuário
  - Usuário / Perfil: Consultar, Detalhar
- **Medição**
  - Medição: Visualizar

### Cadastrador de Ente Estadual/Distrital - Nível 1

_Este perfil é fixo no sistema. Ele é utilizado para indicação dos Responsáveis pela manutenção dos Cadastros._

- **Cadastro**
  - Colegiado: Ativar/Inativar Usuário, Consultar Anexo, Consultar Anexo do Mandato, Editar, Editar Mandato, Editar Usuário, Histórico, Inserir, Inserir Anexo, Inserir Anexo do Mandato, Inserir Mandato, Inserir Usuário, Remover Mandato, Remover Usuário
  - Empresa ou Consórcio: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Ente Estadual/Distrital: Ativar/Inativar Usuário, Consultar Anexo, Consultar Anexo do Mandato, Editar, Editar Mandato, Editar Usuário, Histórico, Inserir, Inserir Anexo, Inserir Anexo do Mandato, Inserir Mandato, Inserir Usuário, Remover Anexo, Remover Anexo do Mandato, Remover Mandato, Remover Usuário
  - Ente Federal: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Ente Municipal: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Fundo: Ativar/Inativar Usuário, Consultar Anexo, Consultar Anexo do Mandato, Editar, Editar Mandato, Editar Usuário, Histórico, Inserir, Inserir Anexo, Inserir Anexo do Mandato, Inserir Mandato, Inserir Usuário, Remover Mandato, Remover Usuário
  - Pessoa Física: Consultar, Detalhar
  - Terceiro Setor: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Usuário: Ativar/Inativar, Ativar/Inativar Vínculo Usuário, Consultar, Detalhar, Editar, Histórico, Remover Vínculo Usuário
  - Usuário / Perfil: Consultar, Detalhar

### Cadastrador de Ente Federal - Nível 1

_Este perfil é fixo no sistema. Ele é utilizado para indicação dos Responsáveis pela manutenção dos Cadastros._

- **Cadastro**
  - Colegiado: Ativar/Inativar Usuário, Consultar Anexo, Consultar Anexo do Mandato, Editar, Editar Mandato, Editar Usuário, Histórico, Inserir, Inserir Anexo, Inserir Anexo do Mandato, Inserir Mandato, Inserir Usuário, Remover Mandato, Remover Usuário
  - Empresa ou Consórcio: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Ente Estadual/Distrital: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Ente Federal: Ativar/Inativar Usuário, Consultar Anexo, Consultar Anexo do Mandato, Editar, Editar Mandato, Editar Usuário, Histórico, Inserir, Inserir Anexo, Inserir Anexo do Mandato, Inserir Mandato, Inserir Usuário, Remover Mandato, Remover Usuário
  - Ente Municipal: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Fundo: Ativar/Inativar Usuário, Consultar Anexo, Consultar Anexo do Mandato, Editar, Editar Mandato, Editar Usuário, Histórico, Inserir, Inserir Anexo, Inserir Anexo do Mandato, Inserir Mandato, Inserir Usuário, Remover Mandato, Remover Usuário
  - Pessoa Física: Consultar, Detalhar
  - Terceiro Setor: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Usuário: Ativar/Inativar, Ativar/Inativar Vínculo Usuário, Consultar, Detalhar, Editar, Histórico, Remover Vínculo Usuário
  - Usuário / Perfil: Consultar, Detalhar

### Cadastrador de Ente Municipal - Nível 1

_Este perfil é fixo no sistema. Ele é utilizado para indicação dos Responsáveis pela manutenção dos Cadastros._

- **Cadastro**
  - Colegiado: Ativar/Inativar Usuário, Consultar Anexo, Consultar Anexo do Mandato, Editar, Editar Mandato, Editar Usuário, Histórico, Inserir, Inserir Anexo, Inserir Anexo do Mandato, Inserir Mandato, Inserir Usuário, Remover Mandato, Remover Usuário
  - Empresa ou Consórcio: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Ente Estadual/Distrital: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Ente Federal: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Ente Municipal: Ativar/Inativar Usuário, Consultar Anexo, Consultar Anexo do Mandato, Editar, Editar Mandato, Editar Usuário, Histórico, Inserir, Inserir Anexo, Inserir Anexo do Mandato, Inserir Mandato, Inserir Usuário, Remover Mandato, Remover Usuário
  - Fundo: Ativar/Inativar Usuário, Consultar Anexo, Consultar Anexo do Mandato, Editar, Editar Mandato, Editar Usuário, Histórico, Inserir, Inserir Anexo, Inserir Anexo do Mandato, Inserir Mandato, Inserir Usuário, Remover Mandato, Remover Usuário
  - Pessoa Física: Consultar, Detalhar
  - Terceiro Setor: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Usuário: Ativar/Inativar, Ativar/Inativar Vínculo Usuário, Consultar, Detalhar, Editar, Histórico, Remover Vínculo Usuário
  - Usuário / Perfil: Consultar, Detalhar

### Cadastrador de Fundo - FaF - Nível 1

_Este perfil é fixo no sistema. Ele é utilizado para indicação dos Responsáveis pela manutenção dos Cadastros._

- **Cadastro**
  - Colegiado: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Empresa ou Consórcio: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Ente Estadual/Distrital: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Ente Federal: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Ente Municipal: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Fundo: Ativar/Inativar Usuário, Consultar Anexo, Consultar Anexo do Mandato, Editar, Editar Mandato, Editar Usuário, Histórico, Inserir, Inserir Anexo, Inserir Anexo do Mandato, Inserir Mandato, Inserir Usuário, Remover Mandato, Remover Usuário
  - Pessoa Física: Consultar, Detalhar
  - Terceiro Setor: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Usuário: Ativar/Inativar, Ativar/Inativar Vínculo Usuário, Consultar, Detalhar, Editar, Histórico, Remover Vínculo Usuário
  - Usuário / Perfil: Consultar, Detalhar
- **Fundo a Fundo**
  - Planos de Ação: Consultar Análise, Consultar Item de Despesa, Consultar Meta, Detalhar, Detalhar Análise, Listar
  - Programa: Consultar Beneficiário, Consultar Condicionantes, Consultar Meta, Detalhar, Detalhar Beneficiário, Listar
  - Solicitação de Alteração da Vigência: Detalhar, Listar
  - Termo de Adesão: Detalhar, Listar

### Cadastrador de Pessoa Física

_Este perfil é fixo no sistema. Ele é utilizado para indicação dos Responsáveis pela manutenção dos Cadastros._

- **Cadastro**
  - Pessoa Física: Ativar/Inativar, Ativar/Inativar Usuário, Consultar, Detalhar, Editar, Editar Usuário, Histórico, Inserir Usuário, Remover Usuário
  - Usuário: Ativar/Inativar, Ativar/Inativar Vínculo Usuário, Consultar, Detalhar, Editar, Histórico, Remover Vínculo Usuário
  - Usuário / Perfil: Consultar, Detalhar

### Cadastrador de Terceiro Setor - Nível 1

_Este perfil é fixo no sistema. Ele é utilizado para indicação dos Responsáveis pela manutenção dos Cadastros._

- **Cadastro**
  - Colegiado: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Empresa ou Consórcio: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Ente Estadual/Distrital: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Ente Federal: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Ente Municipal: Consultar Anexo, Histórico
  - Fundo: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Pessoa Física: Consultar, Detalhar
  - Terceiro Setor: Ativar/Inativar Usuário, Consultar Anexo, Consultar Anexo do Mandato, Editar, Editar Mandato, Editar Usuário, Histórico, Inserir, Inserir Anexo, Inserir Anexo do Mandato, Inserir Mandato, Inserir Usuário, Remover Mandato, Remover Usuário
  - Usuário: Ativar/Inativar, Ativar/Inativar Vínculo Usuário, Consultar, Detalhar, Editar, Histórico, Remover Vínculo Usuário
  - Usuário / Perfil: Consultar, Detalhar

## Outros módulos (TED, Fundo a Fundo, Transferência Especial, Medição)

### Cadastrador de Fundo - FaF - Nível 1

_Este perfil é fixo no sistema. Ele é utilizado para indicação dos Responsáveis pela manutenção dos Cadastros._

- **Cadastro**
  - Colegiado: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Empresa ou Consórcio: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Ente Estadual/Distrital: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Ente Federal: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Ente Municipal: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Fundo: Ativar/Inativar Usuário, Consultar Anexo, Consultar Anexo do Mandato, Editar, Editar Mandato, Editar Usuário, Histórico, Inserir, Inserir Anexo, Inserir Anexo do Mandato, Inserir Mandato, Inserir Usuário, Remover Mandato, Remover Usuário
  - Pessoa Física: Consultar, Detalhar
  - Terceiro Setor: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Usuário: Ativar/Inativar, Ativar/Inativar Vínculo Usuário, Consultar, Detalhar, Editar, Histórico, Remover Vínculo Usuário
  - Usuário / Perfil: Consultar, Detalhar
- **Fundo a Fundo**
  - Planos de Ação: Consultar Análise, Consultar Item de Despesa, Consultar Meta, Detalhar, Detalhar Análise, Listar
  - Programa: Consultar Beneficiário, Consultar Condicionantes, Consultar Meta, Detalhar, Detalhar Beneficiário, Listar
  - Solicitação de Alteração da Vigência: Detalhar, Listar
  - Termo de Adesão: Detalhar, Listar

### Executor Empresa - Medição - Nível 1

- **Cadastro**
  - Colegiado: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Empresa ou Consórcio: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Ente Estadual/Distrital: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Ente Federal: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Ente Municipal: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Fundo: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Pessoa Física: Consultar, Detalhar
  - Terceiro Setor: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Usuário: Consultar, Detalhar, Histórico
  - Usuário / Perfil: Consultar, Detalhar
- **Medição**
  - Medição: Assinar Submeta, Cancelar Envio Para Convenente, Editar, Editar Observação, Editar Rascunho da Submeta, Enviar Para Convenente, Inserir, Inserir Observação, Remover, Remover Observação, Remover Rascunho da Submeta, Visualizar

### Executor Repassador - TED - Nível 1

- **Cadastro**
  - Colegiado: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Empresa ou Consórcio: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Ente Estadual/Distrital: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Ente Federal: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Ente Municipal: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Fundo: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Pessoa Física: Consultar, Detalhar
  - Terceiro Setor: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Usuário: Consultar, Detalhar, Histórico
  - Usuário / Perfil: Consultar, Detalhar
- **Termo de Execução Descentralizada**
  - Evento Contábil: Editar, Enviar, Excluir, Incluir
  - Nota Credito Siafi Web: Editar pelo Repassador, Enviar pelo Repassador, Excluir pelo Repassador, Incluir pelo Repassador
  - Notas de Créditos: Excluir, Listar
  - Planos de Ação: Alterar UG, Concluir Análise do Ente Repassador, Consultar Análise, Consultar Plano de Trabalho, Detalhar, Detalhar Análise, Editar Análise, Gerar PDF, Inserir Análise, Listar, Remover Análise, Sub-rogar, Vincular Responsável Análise
  - Programa: Adicionar, Alterar, Consultar Beneficiário, Detalhar, Detalhar Beneficiário, Editar Beneficiário, Excluir, Inserir Beneficiário, Listar, Remover Beneficiário
  - Programação Financeira: Adicionar, Alterar, Enviar para SIAFI, Excluir
  - Termos de Execução: Adicionar, Alterar, Detalhar, Enviar, Gerar PDF, Listar

### Executor Repassador - TED - Nível 2

- **Termo de Execução Descentralizada**
  - Cumprimento do Objeto: Estor Solic Complem Anál de Cumpr Obj Impug/Rejei, Iniciar Análise de Cumprimento do Objeto, Salvar Análise de Cumprimento do Objeto, Solic Complem Análise de Cumpr Objeto Impug/Rejei
  - Evento Contábil: Editar, Excluir, Incluir
  - Nota Credito Siafi Web: Editar pelo Repassador, Excluir pelo Repassador, Incluir pelo Repassador
  - Notas de Créditos: Excluir pelo Recebedor, Listar
  - Planos de Ação: Consultar Análise, Consultar Plano de Trabalho, Detalhar, Detalhar Análise, Gerar PDF, Listar
  - Programa: Consultar Beneficiário, Detalhar, Detalhar Beneficiário, Listar
  - Termos de Execução: Detalhar, Gerar PDF, Listar

### Gestor  Executor - Especiais - Nível 1

- **Transferência Especial**
  - Devolução Recurso: Detalhar, Editar, Excluir, Incluir, Pagar
  - Plano Trabalho: Editar
  - Relatório de Gestão: Adicionar, Concluir, Detalhar, Editar, Excluir

### Gestor Recebedor - Especiais - Nível 1

- **Cadastro**
  - Colegiado: Consultar Anexo do Mandato, Histórico
  - Empresa ou Consórcio: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Ente Estadual/Distrital: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Ente Federal: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Ente Municipal: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Fundo: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Pessoa Física: Consultar, Detalhar
  - Terceiro Setor: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Usuário: Consultar, Detalhar, Histórico
  - Usuário / Perfil: Consultar, Detalhar
- **Gestão Financeira - Módulo FaF**
  - Relatório de Gestão: Adicionar, Alterar, Detalhar
- **Transferência Especial**
  - Devolução Recurso: Detalhar, Editar, Excluir, Incluir, Pagar
  - Plano Trabalho: Adicionar, Concluir, Detalhar, Editar
  - Plano ação Especial: Adicionar, Editar
  - Programa Especial: Registrar Ciência
  - Relatório de Gestão: Adicionar, Concluir, Detalhar, Editar, Excluir

### Gestor Recebedor - FaF - Nível 1

- **Cadastro**
  - Colegiado: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Empresa ou Consórcio: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Ente Estadual/Distrital: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Ente Federal: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Ente Municipal: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Fundo: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Pessoa Física: Consultar, Detalhar
  - Terceiro Setor: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Usuário: Consultar, Detalhar, Histórico
  - Usuário / Perfil: Consultar, Detalhar
- **Fundo a Fundo**
  - Dado Bancário: Adicionar, Alterar, Excluir
  - Planos de Ação: Adicionar, Alterar, Cancelar Replanejamento ou Aditivação, Consultar Análise, Consultar Item de Despesa, Consultar Meta, Detalhar, Detalhar Análise, Editar Item de Despesa, Editar Meta, Enviar para Analise do Colegiado Recebedor, Enviar para Análise do Ente Repassador, Iniciar Replanejamento, Inserir Item de Despesa, Inserir Meta, Listar, Remover Item de Despesa, Remover Meta, Solicitar Aditivação, Solicitar Subrogação
  - Programa: Consultar Beneficiário, Consultar Condicionantes, Consultar Meta, Desvincular Meta, Detalhar, Detalhar Beneficiário, Listar
  - Solicitação de Alteração da Vigência: Detalhar, Listar
  - Termo de Adesão: Assinar, Detalhar, Listar
- **Gestão Financeira - Módulo FaF**
  - Análise de Relatório de Gestão: Detalhar, Listar
  - Relatório de Gestão: Adicionar, Alterar, Detalhar
  - Relatório de Gestão para Análise do Conselho Local: Enviar
  - Relatório de Gestão para Análise do Repassador: Enviar

### Gestor Recebedor - FaF - Nível 2

- **Cadastro**
  - Pessoa Física: Consultar, Detalhar
  - Usuário: Consultar, Detalhar, Histórico
  - Usuário / Perfil: Consultar, Detalhar
- **Fundo a Fundo**
  - Planos de Ação: Adicionar, Alterar, Cancelar Replanejamento ou Aditivação, Consultar Análise, Consultar Item de Despesa, Consultar Meta, Detalhar, Detalhar Análise, Editar Item de Despesa, Editar Meta, Iniciar Replanejamento, Inserir Item de Despesa, Inserir Meta, Listar, Remover Item de Despesa, Remover Meta, Solicitar Aditivação, Solicitar Subrogação
  - Programa: Consultar Beneficiário, Consultar Condicionantes, Consultar Meta, Detalhar, Detalhar Beneficiário, Listar
  - Solicitação de Alteração da Vigência: Detalhar, Listar
  - Termo de Adesão: Detalhar, Listar
- **Gestão Financeira - Módulo FaF**
  - Análise de Relatório de Gestão: Detalhar, Listar
  - Relatório de Gestão: Adicionar, Alterar, Detalhar
  - Relatório de Gestão para Análise do Conselho Local: Enviar
  - Relatório de Gestão para Análise do Repassador: Enviar

### Gestor Recebedor - TED - Nível 1

- **Cadastro**
  - Colegiado: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Empresa ou Consórcio: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Ente Estadual/Distrital: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Ente Federal: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Ente Municipal: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Fundo: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Pessoa Física: Consultar, Detalhar
  - Terceiro Setor: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Usuário: Consultar, Detalhar, Histórico
  - Usuário / Perfil: Consultar, Detalhar
- **Termo de Execução Descentralizada**
  - Cumprimento do Objeto: Adicionar Cumprimento do Objeto, Alterar Cumprimento do Objeto, Antecipar Fase de Cumprimento do Objeto, Enviar Cumprimento do Objeto, Estornar Antecipação de Cumprimento do Objeto
  - Nota Credito Siafi Web: Editar pelo Recebedor, Enviar pelo Recebedor, Excluir pelo Recebedor, Incluir pelo Recebedor
  - Notas de Créditos: Excluir pelo Recebedor, Listar
  - Planos de Ação: Adicionar, Alterar, Consultar Análise, Consultar Plano de Trabalho, Detalhar, Detalhar Análise, Editar Plano de Trabalho, Enviar para Análise do Ente Repassador, Excluir, Gerar PDF, Listar, Remover Plano de Trabalho, Sub-rogar
  - Programa: Consultar Beneficiário, Detalhar, Detalhar Beneficiário, Listar
  - Termos de Execução: Alterar, Assinar, Detalhar, Gerar PDF, Listar

### Gestor Recebedor - TED - Nível 2

- **Termo de Execução Descentralizada**
  - Cumprimento do Objeto: Adicionar Cumprimento do Objeto, Alterar Cumprimento do Objeto, Antecipar Fase de Cumprimento do Objeto, Enviar Cumprimento do Objeto, Estornar Antecipação de Cumprimento do Objeto
  - Nota Credito Siafi Web: Editar pelo Recebedor, Enviar pelo Recebedor, Excluir pelo Recebedor, Incluir pelo Recebedor
  - Notas de Créditos: Excluir pelo Recebedor, Listar
  - Planos de Ação: Consultar Análise, Consultar Plano de Trabalho, Detalhar, Detalhar Análise, Gerar PDF, Listar
  - Programa: Consultar Beneficiário, Detalhar, Detalhar Beneficiário, Listar
  - Termos de Execução: Detalhar, Gerar PDF, Listar

### Gestor Repassador - Especiais - Nível 1

- **Cadastro**
  - Colegiado: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Empresa ou Consórcio: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Ente Estadual/Distrital: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Ente Federal: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Ente Municipal: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Fundo: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Pessoa Física: Consultar, Detalhar
  - Terceiro Setor: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Usuário: Consultar, Detalhar, Histórico
  - Usuário / Perfil: Consultar, Detalhar
- **Gestão Financeira - Módulo FaF**
  - Relatório de Gestão: Detalhar
- **Transferência Especial**
  - Envio para o SIAFI: Autorizar Nota de Empenho, Gerar Documento Hábil, Gerar Ordem de Pagamento
  - Programa Especial: Editar, Incluir

### Gestor Repassador - Especiais - Nível 2

- **Cadastro**
  - Colegiado: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Empresa ou Consórcio: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Ente Estadual/Distrital: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Ente Federal: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Ente Municipal: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Fundo: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Pessoa Física: Consultar, Detalhar
  - Terceiro Setor: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Usuário: Consultar, Detalhar, Histórico
  - Usuário / Perfil: Consultar, Detalhar
- **Gestão Financeira - Módulo FaF**
  - Relatório de Gestão: Detalhar
- **Transferência Especial**
  - Plano Trabalho: Concluir, Detalhar
  - Programa Especial: Disponibilizar Recurso Financeiro
  - Relatório de Gestão: Adicionar Análise, Concluir Análise, Detalhar Análise, Editar Análise, Excluir Análise

### Gestor Repassador - FaF - Nível 1

- **Cadastro**
  - Colegiado: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Empresa ou Consórcio: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Ente Estadual/Distrital: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Ente Federal: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Ente Municipal: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Fundo: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Pessoa Física: Consultar, Detalhar
  - Terceiro Setor: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Usuário: Consultar, Detalhar, Histórico
  - Usuário / Perfil: Consultar, Detalhar
- **Fundo a Fundo**
  - Dado Bancário: Permitir Alteração do Banco
  - Planos de Ação: Alterar, Alterar Plano de Ação Repassador, Analisar Solicitação de Aditivação, Autorizar, Cancelar Replanejamento ou Aditivação, Concluir Análise do Ente Repassador, Consultar Análise, Consultar Item de Despesa, Consultar Meta, Detalhar, Detalhar Análise, Editar Análise, Iniciar Replanejamento, Inserir Análise, Listar, Permitir Aditivação, Remover Análise, Remover Responsável Análise, Solicitar Aditivação, Solicitar Subrogação, Vincular Responsável Análise
  - Programa: Adicionar, Alterar, Consultar Beneficiário, Consultar Condicionantes, Consultar Meta, Desvincular Meta, Detalhar, Detalhar Beneficiário, Editar Beneficiário, Editar Condicionantes, Editar Meta, Inserir Beneficiário, Listar, Remover Beneficiário, Remover Condicionantes, Remover Meta
  - Programa Ágil: Adicionar Programa Ágil, Alterar Programa Ágil
  - Solicitação de Alteração da Vigência: Adicionar, Alterar, Concluir, Detalhar, Excluir, Listar
  - Termo de Adesão: Adicionar, Alterar, Detalhar, Enviar para Recebedor, Listar
- **Gestão Financeira - Módulo FaF**
  - Análise de Relatório de Gestão: Adicionar, Alterar, Detalhar, Excluir, Listar
  - Análise do Relatório de Gestão pelo Conselho Local: Concluir
  - Análise do Relatório de Gestão pelo Repassador: Concluir
  - Relatório de Gestão: Detalhar
  - Responsável por Análise de Relatório de Gestão: Excluir, Vincular

### Gestor Repassador - FaF - Nível 2

- **Cadastro**
  - Pessoa Física: Consultar, Detalhar
  - Usuário: Consultar, Detalhar, Histórico
  - Usuário / Perfil: Consultar, Detalhar
- **Fundo a Fundo**
  - Planos de Ação: Alterar, Alterar Plano de Ação Repassador, Analisar Solicitação de Aditivação, Autorizar, Cancelar Replanejamento ou Aditivação, Consultar Análise, Consultar Item de Despesa, Consultar Meta, Detalhar, Detalhar Análise, Editar Análise, Inserir Análise, Listar, Permitir Aditivação, Remover Análise, Remover Responsável Análise, Solicitar Aditivação, Solicitar Subrogação, Vincular Responsável Análise
  - Programa: Adicionar, Alterar, Consultar Beneficiário, Consultar Condicionantes, Consultar Meta, Detalhar, Detalhar Beneficiário, Editar Beneficiário, Editar Condicionantes, Editar Meta, Inserir Beneficiário, Listar, Remover Beneficiário, Remover Condicionantes, Remover Meta
  - Programa Ágil: Adicionar Programa Ágil, Alterar Programa Ágil
  - Solicitação de Alteração da Vigência: Detalhar, Listar
  - Termo de Adesão: Adicionar, Alterar, Detalhar, Enviar para Recebedor, Listar
- **Gestão Financeira - Módulo FaF**
  - Análise de Relatório de Gestão: Detalhar, Listar
  - Análise do Relatório de Gestão pelo Repassador: Concluir
  - Relatório de Gestão: Detalhar
  - Responsável por Análise de Relatório de Gestão: Excluir, Vincular

### Gestor Repassador Órgão - Especiais - Nível 1

- **Transferência Especial**
  - Plano Trabalho: Adicionar Análise, Concluir Análise, Detalhar Análise, Editar Análise, Excluir Análise
  - Relatório de Gestão: Adicionar Análise, Concluir Análise, Detalhar, Detalhar Análise, Editar Análise, Excluir Análise

### Gestor Repassador - TED - Nível 1

- **Cadastro**
  - Colegiado: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Empresa ou Consórcio: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Ente Estadual/Distrital: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Ente Federal: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Ente Municipal: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Fundo: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Pessoa Física: Consultar, Detalhar
  - Terceiro Setor: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Usuário: Consultar, Detalhar, Histórico
  - Usuário / Perfil: Consultar, Detalhar
- **Termo de Execução Descentralizada**
  - Cumprimento do Objeto: Concluir Análise do Cumprimento do Objeto, Estor Solic Complem Anál de Cumpr Obj Impug/Rejei, Estornar Concluir Análise do Cumprimento do Objeto, Iniciar Análise de Cumprimento do Objeto, Salvar Análise de Cumprimento do Objeto, Solic Complem Análise de Cumpr Objeto Impug/Rejei
  - Evento Contábil: Editar, Enviar, Excluir, Incluir
  - Nota Credito Siafi Web: Editar pelo Repassador, Enviar pelo Repassador, Excluir pelo Repassador, Incluir pelo Repassador
  - Notas de Créditos: Excluir, Listar
  - Planos de Ação: Alterar UG, Concluir Análise do Ente Repassador, Consultar Análise, Consultar Plano de Trabalho, Detalhar, Detalhar Análise, Editar Análise, Gerar PDF, Inserir Análise, Listar, Remover Análise, Sub-rogar
  - Programa: Adicionar, Alterar, Consultar Beneficiário, Detalhar, Detalhar Beneficiário, Editar Beneficiário, Excluir, Inserir Beneficiário, Listar, Remover Beneficiário
  - Programação Financeira: Adicionar, Alterar, Enviar para SIAFI, Excluir
  - Termos de Execução: Adicionar, Alterar, Detalhar, Enviar, Gerar PDF, Listar

### Gestor Repassador - TED - Nível 2

- **Cadastro**
  - Colegiado: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Empresa ou Consórcio: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Ente Estadual/Distrital: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Ente Federal: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Ente Municipal: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Fundo: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Pessoa Física: Consultar, Detalhar
  - Terceiro Setor: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Usuário: Consultar, Detalhar, Histórico
  - Usuário / Perfil: Consultar, Detalhar
- **Termo de Execução Descentralizada**
  - Cumprimento do Objeto: Estor Solic Complem Anál de Cumpr Obj Impug/Rejei, Iniciar Análise de Cumprimento do Objeto, Salvar Análise de Cumprimento do Objeto, Solic Complem Análise de Cumpr Objeto Impug/Rejei
  - Notas de Créditos: Excluir, Listar
  - Planos de Ação: Consultar Análise, Consultar Plano de Trabalho, Detalhar, Detalhar Análise, Editar Análise, Enviar para Análise do Ente Repassador, Gerar PDF, Inserir Análise, Listar, Remover Análise, Vincular Responsável Análise
  - Programa: Adicionar, Alterar, Consultar Beneficiário, Detalhar, Detalhar Beneficiário, Editar Beneficiário, Inserir Beneficiário, Listar, Remover Beneficiário
  - Programação Financeira: Adicionar, Alterar, Enviar para SIAFI, Excluir
  - Termos de Execução: Adicionar, Alterar, Detalhar, Enviar, Gerar PDF, Listar

### Membro Colegiado Recebedor - FaF - Nível 1

- **Cadastro**
  - Colegiado: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Empresa ou Consórcio: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Ente Estadual/Distrital: Consultar Anexo, Consultar Anexo do Mandato
  - Ente Federal: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Ente Municipal: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Fundo: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Pessoa Física: Consultar, Detalhar
  - Terceiro Setor: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Usuário: Consultar, Detalhar, Histórico
  - Usuário / Perfil: Consultar, Detalhar
- **Fundo a Fundo**
  - Planos de Ação: Concluir Análise do Colegiado Recebedor, Consultar Análise, Consultar Item de Despesa, Consultar Meta, Detalhar, Detalhar Análise, Editar Análise, Inserir Análise, Listar, Remover Análise, Remover Responsável Análise, Vincular Responsável Análise
  - Programa: Consultar Beneficiário, Consultar Condicionantes, Consultar Meta, Detalhar, Detalhar Beneficiário, Listar
  - Solicitação de Alteração da Vigência: Detalhar, Listar
  - Termo de Adesão: Detalhar, Listar
- **Gestão Financeira - Módulo FaF**
  - Análise de Relatório de Gestão: Adicionar, Alterar, Detalhar, Excluir, Listar
  - Análise do Relatório de Gestão pelo Conselho Local: Concluir
  - Análise do Relatório de Gestão pelo Repassador: Concluir
  - Relatório de Gestão: Adicionar, Alterar, Detalhar
  - Relatório de Gestão para Análise do Conselho Local: Enviar
  - Relatório de Gestão para Análise do Repassador: Enviar
  - Responsável por Análise de Relatório de Gestão: Excluir, Vincular

### Membro Colegiado Recebedor - FaF - Nível 2

- **Cadastro**
  - Colegiado: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Empresa ou Consórcio: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Ente Estadual/Distrital: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Ente Federal: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Ente Municipal: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Fundo: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Pessoa Física: Consultar, Detalhar
  - Terceiro Setor: Consultar Anexo, Consultar Anexo do Mandato, Histórico
  - Usuário: Consultar, Detalhar, Histórico
  - Usuário / Perfil: Consultar, Detalhar
- **Fundo a Fundo**
  - Planos de Ação: Concluir Análise do Colegiado Recebedor, Consultar Análise, Consultar Item de Despesa, Consultar Meta, Detalhar, Detalhar Análise, Editar Análise, Inserir Análise, Listar, Remover Análise, Remover Responsável Análise, Vincular Responsável Análise
  - Programa: Consultar Beneficiário, Consultar Condicionantes, Consultar Meta, Detalhar, Detalhar Beneficiário, Listar
  - Solicitação de Alteração da Vigência: Detalhar, Listar
  - Termo de Adesão: Detalhar, Listar
- **Gestão Financeira - Módulo FaF**
  - Análise de Relatório de Gestão: Detalhar, Listar
  - Relatório de Gestão: Adicionar, Alterar, Detalhar
  - Relatório de Gestão para Análise do Conselho Local: Enviar
  - Relatório de Gestão para Análise do Repassador: Enviar
  - Responsável por Análise de Relatório de Gestão: Excluir, Vincular

## Fixos

### Acesso Livre

_Este perfil é fixo no sistema. Ele é utilizado para vinculação automática a todos os usuários._

Nenhuma operação além do Acesso Livre.

### Parlamentar

- **Cadastro**
  - Parlamentar: Ativar/Inativar Usuário, Consultar, Detalhar

## Acesso Livre (base de todos)

- **Atos Preparatórios**
  - Autorização de Execução: Detalhar
  - Instrumento: Detalhar, Download arquivo
  - Programa: Consultar, Detalhar, Download anexo, Histórico
  - Proposta: Consultar, Consultar Análise, Detalhar, Detalhar Análise, Download anexo
  - Readequação: Consultar, Detalhar
- **Cadastro**
  - Autocadastro de Entidade: Inserir, Inserir Anexo, Inserir Anexo do Mandato
  - Colegiado: Consultar, Detalhar
  - Empresa ou Consórcio: Consultar, Detalhar
  - Ente Estadual/Distrital: Consultar, Detalhar
  - Ente Federal: Consultar, Detalhar
  - Ente Municipal: Consultar, Detalhar
  - Fundo: Consultar, Detalhar
  - Terceiro Setor: Consultar, Detalhar
- **Gestão Financeira**
  - Recibo do Incentivador: Consultar
- **Gestão de Emendas Parlamentares**
  - Consultar Emendas: Consultar, Detalhar
- **Informações Gerenciais**
  - Processamentos em Lote (Informação Gerencial): Consultar
- **Relatório de Execução**
  - Relatório de Execução: Consultar, Consultar Anexo, Consultar Análise, Detalhar, Detalhar Análise
