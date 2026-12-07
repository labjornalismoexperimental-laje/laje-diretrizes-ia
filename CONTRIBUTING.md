# Como contribuir

Esta skill traduz para assistentes de IA as diretrizes aprovadas pelo LAJE. Por isso há dois tipos de mudança, com caminhos diferentes.

## Mudança de regra

Uma regra nova, alterada ou retirada precisa antes passar pela revisão das diretrizes, que acontece **a cada semestre** ou quando houver mudança relevante em ferramentas, parceiros ou legislação (seção 4.2).

1. Abra uma *issue* com o rótulo `regra`, descrevendo o caso concreto vivido no laboratório – os erros e casos registrados pela equipe alimentam a revisão.
2. A coordenação do LAJE leva a proposta à revisão do documento.
3. Aprovada a nova versão das diretrizes, atualize `references/diretrizes.md` e, se necessário, o resumo no `SKILL.md`, as referências e `instrucoes/instrucoes-personalizadas.md`.
4. Suba a versão maior no `CHANGELOG.md` e em `metadata.version` do `SKILL.md`.

## Melhoria na skill

Modelos, *checklists*, exemplos, instruções de instalação e correções de texto podem ser propostos a qualquer momento por *pull request*:

- mantenha o texto em português brasileiro, termos técnicos em inglês em itálico, "estudante" (nunca "aluno") e meia risca (–);
- não crie regra que não esteja nas diretrizes – se faltar, sinalize como ponto em aberto;
- mantenha `SKILL.md` com menos de 500 linhas e o campo `description` com menos de 1.024 caracteres;
- teste com pelo menos três pedidos de [docs/exemplos.md](docs/exemplos.md) em um serviço compatível e descreva o resultado no *pull request*;
- se usou IA na contribuição, declare no *pull request* (ferramenta, modelo, empresa, plano e finalidade), como pedem as diretrizes.

## Para outras organizações

Quer adaptar a skill para o seu laboratório ou redação? Faça um *fork*, troque o contexto do LAJE pelo da sua organização e ajuste as regras ao seu documento. Mantenha o crédito ao LAJE, conforme a licença CC BY 4.0.
