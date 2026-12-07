# Diretrizes de IA do LAJE – skill para assistentes de IA

Skill que leva as **Diretrizes para o uso da inteligência artificial (2026)** do [Laboratório de Jornalismo Experimental (LAJE)](https://www.instagram.com/lab.laje/), da Universidade Salvador (Unifacs), para dentro dos assistentes de IA usados pela equipe.

Instalada, ela faz duas coisas:

- **Orienta o comportamento do próprio assistente** – ele passa a sugerir e rascunhar em vez de entregar versões finais, pergunta o plano da ferramenta antes de receber dados de fontes, lembra o selo em mídia sintética e não esconde o uso de IA.
- **Interage com as produções do LAJE** – revisa pautas, textos, roteiros, peças e fluxos contra as diretrizes, diz se uma tarefa pode usar IA, indica que ferramenta pode receber que tipo de dado, redige a declaração de uso e o selo, registra testes de ferramentas e ajuda a equipe a definir prazos de guarda de dados.

A skill segue o padrão aberto [Agent Skills](https://agentskills.io/specification) (`SKILL.md` com *frontmatter* YAML e pasta `references/`), suportado por Claude, Codex, Gemini CLI, GitHub Copilot, Cursor e outros. Para serviços sem suporte a skills – como GPTs personalizados e Gems –, há uma versão condensada em texto.

## O que tem neste repositório

```
laje-diretrizes-ia/
├── diretrizes-ia-laje/              # a skill (pasta que se instala)
│   ├── SKILL.md                     # instruções principais e resumo das diretrizes
│   └── references/
│       ├── diretrizes.md            # texto integral das diretrizes
│       ├── laje.md                  # contexto do laboratório e das frentes
│       ├── revisao-de-producoes.md  # checklists e formato do relatório de revisão
│       ├── dados-e-ferramentas.md   # árvore de decisão, registro de ferramentas, prazo de dados
│       └── declaracao-e-selo.md     # modelos de declaração, indicação e selo
├── instrucoes/
│   └── instrucoes-personalizadas.md # versão condensada para GPTs, Gems e projetos
├── docs/
│   ├── instalacao.md                # passo a passo por serviço
│   └── exemplos.md                  # pedidos de exemplo e respostas esperadas
├── scripts/
│   └── empacotar.sh                 # gera o .zip para upload
├── CHANGELOG.md
├── CONTRIBUTING.md
├── CITATION.cff
└── LICENSE                          # CC BY 4.0
```

## Instalação rápida

O guia completo, serviço a serviço, está em [docs/instalacao.md](docs/instalacao.md).

| Serviço | Como instalar |
| - | - |
| **Claude** (web, desktop) | *Customize* › *Skills* › **+** › *Upload a skill*, com o `.zip` da página de [*Releases*](../../releases) |
| **Claude Code** | copiar `diretrizes-ia-laje/` para `~/.claude/skills/` |
| **Codex** (CLI, app) | copiar `diretrizes-ia-laje/` para `~/.agents/skills/` |
| **Gemini CLI** | `gemini skills install https://github.com/labjornalismoexperimental-laje/laje-diretrizes-ia.git --path diretrizes-ia-laje` |
| **GitHub Copilot, Cursor, OpenCode** | copiar `diretrizes-ia-laje/` para `.agents/skills/` do projeto |
| **Qualquer agente compatível** | `npx skills add labjornalismoexperimental-laje/laje-diretrizes-ia` |
| **ChatGPT (GPTs), Gemini (Gems), projetos** | colar [instrucoes-personalizadas.md](instrucoes/instrucoes-personalizadas.md) nas instruções e anexar [diretrizes.md](diretrizes-ia-laje/references/diretrizes.md) como conhecimento |

## Como usar

Depois de instalada, a skill é ativada quando o assunto for o LAJE ou o uso de IA nas produções. Você também pode chamá-la pelo nome. Exemplos:

- "Revise esta pauta conforme as diretrizes de IA do LAJE."
- "Posso usar o Gemini gratuito para organizar os relatos dos moradores de Cachoeira?"
- "Escreva o selo para esta foto de arquivo colorida com IA."
- "Quero registrar o teste que fizemos com duas ferramentas de transcrição."
- "Quanto tempo devemos guardar os contatos das fontes do especial?"

Mais exemplos, com o que esperar de cada resposta, em [docs/exemplos.md](docs/exemplos.md).

## Limites

- A skill verifica **conformidade com as diretrizes**. Não substitui a edição, a checagem de fatos nem a decisão editorial da equipe.
- O assistente não consegue ver o plano ou as configurações da ferramenta em que está rodando – por isso pergunta. A resposta é de responsabilidade de quem usa.
- A skill **não torna uma ferramenta autorizada** para dados pessoais. Instalada num plano gratuito, ela vai pedir que você não envie dados de fontes.
- Dois pontos seguem em aberto no documento: o prazo de guarda e exclusão de dados (a skill ajuda a equipe a decidir, sem fixar um número) e o desenho do selo visual (a skill usa um selo provisório em texto).

## Créditos

**Diretrizes:** Júlia Ma, Gustavo Barreto, Lucas Cruz e Alexandro Mota – LAJE, Unifacs, 2026.

**Skill:** adaptação das diretrizes ao padrão Agent Skills, a partir de uma primeira proposta dos estudantes autores do documento.

**Uso de IA:** a estrutura da skill e a documentação foram redigidas com Claude Opus 5.5 (Anthropic) a partir do texto aprovado das diretrizes, e revisadas pela coordenação do LAJE.

## Licença

[Creative Commons Atribuição 4.0 Internacional (CC BY 4.0)](LICENSE). Outros laboratórios e redações podem copiar e adaptar a skill, desde que citem o LAJE. Ao adaptar, troque as referências ao LAJE pelas da sua organização – as regras de um laboratório não valem automaticamente para outro.

Para citar, use o arquivo [CITATION.cff](CITATION.cff) ou:

> LAJE – LABORATÓRIO DE JORNALISMO EXPERIMENTAL. *Diretrizes de IA do LAJE*: skill para assistentes de IA. Versão 1.0.0. Salvador: Unifacs, 2026. Disponível em: https://github.com/labjornalismoexperimental-laje/laje-diretrizes-ia.
