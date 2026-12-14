# transferegov

Skills para operar a Esteira de Parcerias do Transferegov.br
(`parcerias.transferegov.sistema.gov.br`) pelo navegador, com o Playwright. Cobrem o ciclo de uma
parceria, do programa de emenda parlamentar estadual até o relatório de execução. Instalam como
plugin do Claude Code e também funcionam em outros agentes que leem `SKILL.md`, como o Antigravity.

| Skill | Para que serve |
|---|---|
| `transferegov:transferegov` | Login gov.br, menus, URLs, ambiente de treinamento, códigos de mensagem e as regras de quando pedir confirmação. As outras skills partem desta. |
| `transferegov:programa-emenda` | Programa de emenda, do parlamentar até o Disponibilizar (repassador). |
| `transferegov:cadastros` | OSC fora da Esteira (ER039: consultar e avisar, nunca cadastrar) e usuário num ente estadual. |
| `transferegov:proposta` | Incluir e enviar a proposta (recebedor). |
| `transferegov:analise-proposta` | Analisar a proposta recebida: iniciar, parecer, complementação, conclusão (repassador). |
| `transferegov:readequacao` | Readequação do plano de trabalho (pedido e análise) e intervenção/ID Obrasgov. |
| `transferegov:gestao-financeira` | Extrato, classificação de ingresso, ordenadores de despesa e OPP. |
| `transferegov:relatorio-execucao` | Relatório de Execução (envio pelo proponente e análise pelo concedente). |
| `transferegov:listas` | Classificação da despesa (3.669 códigos), unidades de medida e modelos de declaração. |
| `transferegov:anexos-sei` | Escolher documentos de um processo SEI e anexá-los no Transferegov. |

As telas vêm de três fontes, e cada arquivo diz de qual veio cada informação:

- uma sessão real de cadastro na versão 2.39.2 (dezembro de 2026);
- o ambiente de treinamento do Transferegov, na mesma versão;
- os [manuais oficiais da Gestão de Parcerias](https://www.gov.br/transferegov/pt-br/manuais/transferegov/gestao-de-parcerias),
  com prints de versões de 2024 e 2025.

O que nenhuma fonte mostrou está marcado como "não visto". Quando o sistema mudar, os arquivos
`telas.md` de cada skill são os que precisam de revisão.

## Requisitos

- MCP do Playwright (`@playwright/mcp`) para controlar o navegador.
- MCP do SEI, opcional, para ler processos e escolher documentos.
- Uma conta gov.br com vínculo na unidade que vai operar. O login é sempre feito pela pessoa, na
  janela do navegador; as skills não pedem nem digitam senha.

## Segurança

O agente pede confirmação antes da primeira gravação de cada tarefa. Pede de novo, à parte, antes de
cada ação que publica, tramita ou movimenta dinheiro: Disponibilizar, Enviar para Análise, Concluir
Análise, Enviar ao Obrasgov e autorizar OPP. Várias dessas ações não têm volta.

Para ensaiar um fluxo sem risco, use o ambiente de treinamento do Transferegov; a skill `transferegov`
explica como.

## Instalação

### Claude Code

Este repositório é ao mesmo tempo o plugin e o marketplace dele. Num checkout local:

```
/plugin marketplace add /caminho/para/transferegov
/plugin install transferegov@transferegov
```

Pelo GitHub, troque o caminho por `ItzTas/transferegov-skills`.

### Antigravity (Gemini)

O Antigravity não instala plugins do Claude Code. Ele lê as pastas de skill direto do disco, então
copie cada pasta de `skills/` para a pasta de skills dele:

```
mkdir -p ~/.gemini/config/skills
cp -r skills/* ~/.gemini/config/skills/
```

Essa é a pasta global do app. Para valer só num projeto, use `.agents/skills/` dentro dele; na
Antigravity CLI, a pasta global é `~/.gemini/antigravity-cli/skills/`. O `SKILL.md` tem de ficar logo
abaixo da pasta da skill (`skills/transferegov/SKILL.md`, por exemplo), senão o Antigravity não acha.

Depois de copiar, abra uma sessão nova: as skills só são lidas quando a sessão começa. Os MCPs do
Playwright e do SEI também precisam estar configurados no Antigravity.

Os arquivos citam as skills com o prefixo do plugin, como `transferegov:transferegov`. No Antigravity
o nome é só `transferegov`.
