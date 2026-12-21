# ADR e PRD — governança segregada por projeto
ID ARC-GOV-001 | origem: ordem explícita de 2026-12-21.

PRD descreve necessidade e resultado do produto (o quê, para quem, comportamento e aceitação). ADR descreve decisão técnica e suas razões (como/por quê, alternativas, consequências). Roadmap organiza execução e estado; Gitflex liga os três. Nenhuma regra de negócio ou decisão relevante deve existir apenas hardcoded. Não confundir valor configurável com obrigação de criar infraestrutura desnecessária.

## ADRs universais da Arcologia (decisões formalizadas)
- ARC-ADR-001: Gitflex antes de alterações; texto não executável; roadmap existente e sub-roadmap quando necessário.
- ARC-ADR-002: separar planejamento e execução; executor sem decisões não previstas; PARE-3.
- ARC-ADR-003: Githubusto para recuperar contexto de fontes oficiais.
- ARC-ADR-004: preservar comportamento existente, menor mudança completa, gates de segurança e evidência.
- ARC-ADR-005: PRD e ADR segregados por projeto, referências universais reutilizadas; comentário de código remete à documentação.
- ARC-ADR-006: normalização por tipo na entrada e validação confiável antes da persistência; evitar restrições arbitrárias sem enfraquecer segurança.

- ARC-ADR-007: ANTI-INFINITO; derivar decisões subordinadas de referências e respostas explícitas, limitar perguntas e planejamento ao necessário; preservar contexto textual por etapa no GitHub oficial.

- ARC-ADR-008: CLIENTE-FIRST; planejadora decide engenharia no escopo delegado, documenta referências e reúso/extensão/isolamento, prepara Gitflex base antes de perguntas; executor não improvisa.

- ARC-ADR-009: GITFLEX-3C; exatamente três colunas 0 objetivo, 1 planejamento minucioso, 2 execução determinística; pré-checagem somente leitura e liberação vinculada à revisão antes da execução.

## PRDs universais da Arcologia
- ARC-PRD-001: base IA-FIRST consultável por apelidos, IDs, gatilhos, limites e critérios de pronto.
- ARC-PRD-002: UX de baixo esforço, escaneável, intuitiva, progressiva, acessível e amigável.
- ARC-PRD-003: autopreenchimento autorizado, tolerante e revisável; armazenamento correto e seguro.
- ARC-PRD-004: retomada contínua entre agentes sem decisões perdidas nem tarefas repetidas indevidamente.
- ARC-PRD-005: bloqueio visível com alternativas fundamentadas e recomendação; nenhuma decisão implícita do executor.

- ARC-PRD-006: meta de zero a três perguntas decisórias por módulo funcional, sem omitir decisões materiais; planejamento finito e referências proporcionais à maturidade do projeto.
- ARC-PRD-007: contexto de cada etapa recuperável por outro agente, incluindo decisões, fontes, evidências e próxima ação autorizada.

- ARC-PRD-008: cliente e beta-tester interage apenas em termos de necessidades, experiência, consequências materiais e homologação; não precisa decidir estruturas técnicas.

- ARC-PRD-009: Codex devolve dúvidas, divergências e parecer antes de implementar; planejadora resolve e registra revisão; executor não decide nem se autolibera.

## Organização
A Arcologia é uma skill universal de governança, não um repositório lógico de regras particulares. Fluxo obrigatório: Usuário → ADR e PRD → Gitflex → Execução → Githubusto → Homologação. ADR/PRD preliminares orientam Gitflex base; refinamentos de produto e decisões técnicas devem estar resolvidos e registrados antes da execução; somente decisões e requisitos universais pertencem a este documento. A skill referencia registros particulares sem importá-los para o seu núcleo. Consulte [isolamento](../projetos/README.md).
Cada projeto tem identificador estável e índice próprio, com ADRs e PRDs independentes (por exemplo, projetos/PROJ-ID/INDEX.md, adr/ADR-001.md, prd/PRD-001.md). Cada entrada liga fonte oficial e revisão, roadmap do projeto, regras universais aplicáveis, exceções aprovadas e estado. Não copiar conteúdo privado para Arcologia pública. Manter registros específicos em ambiente autorizado (repo privado de origem ou armazenamento privado); no índice público, apenas modelos ou dados expressamente liberados. Aprendizado transversal é abstraído sem transportar dados, segredos ou regras particulares como se fossem universais. Não inventar ADR/PRD de projetos sem fontes; marcar a lacuna, consultar documentação oficial e classificar confirmado/inferido/proposto.

Aplicar [CLIENTE-FIRST](../protocolos/CLIENTE-FIRST.md): ADR técnico é responsabilidade da planejadora; PRD traduz intenção e consequências relevantes para o cliente. Aplicar [ANTI-INFINITO](../protocolos/ANTI-INFINITO.md) ao elicitar requisitos e decisões. Registrar consequências das escolhas e referenciar o [contexto de etapa](../modelos/CONTEXTO-ETAPA.md) sem duplicar o conteúdo canônico de ADR/PRD.

## Modelo ADR
ID; projeto; título; estado (proposto/aceito/substituído/rejeitado); data e fonte; contexto; decisão; alternativas e motivos; consequências e riscos; compatibilidade; testes/evidências; PRD e roadmap relacionados; substitui/substituído por.

## Modelo PRD
ID; projeto; título; problema e público; objetivo e exclusões; jornadas e estados; requisitos funcionais e não funcionais; regras de dados e UX; critérios verificáveis; dependências; fontes; estado (proposto/aprovado/implementado/testado/homologado/publicado, com evidências separadas); ADRs e roadmap; alterações e decisão humana.

## Inventário
Catalogar projetos ativos, arquivados e desconhecidos sem presumir status; consultar fonte canônica por projeto e separar decisão de recomendação. A coleta integral dos registros particulares depende de acesso e local privado autorizado. Esta documentação não homologa nenhum produto.
