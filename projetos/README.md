# Espaço segregado de documentação de projetos
Este diretório é um índice de organização, não parte do conhecimento universal da skill. Nenhum ADR, PRD, roadmap ou regra de negócio de um projeto deve entrar no núcleo da Arcologia.

Estrutura recomendada por projeto, no repositório oficial de preferência ou em área exclusiva autorizada:
- INDEX.md: identificação, fonte canônica e revisão da skill adotada.
- adr/: decisões específicas e suas fontes.
- prd/: requisitos específicos e critérios de aceitação.
- ROADMAP.md: planejamento geral.
- gitflex/: sub-roadmaps específicos quando necessários.
- registros/: evidências, Githubusto e homologações.
- contextos/<modulo>/<etapa>.md: contexto textual de cada etapa, com índice no roadmap; use estrutura equivalente existente e [modelo universal](../modelos/CONTEXTO-ETAPA.md). Atualizar em transições, decisões, bloqueios e passagem entre agentes. Não duplicar ADR/PRD nem guardar dados privados no núcleo público.

Cada projeto referencia a skill universal por URL, versão/revisão e IDs aplicáveis; não copie indiscriminadamente regras de outros projetos. Não duplique fontes canônicas. Como este repositório é público, somente conteúdo explicitamente autorizado para divulgação pode ser armazenado aqui; dados particulares ficam no ambiente apropriado. Este índice não contém documentação de nenhum projeto real.
