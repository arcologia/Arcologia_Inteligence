# Roadmap oficial — Arcologia Intelligence

Versão documental 0.2.4 | 2026-12-21.
Fonte: diretrizes explícitas do responsável pelo projeto. Este plano autoriza somente documentação textual da Arcologia, não alterações de produtos, instalação de ferramentas, publicação de dados privados ou execução de scripts.

## GF-001 — Fundação Gitflex e Githubusto
Estado: oito arquivos criados e relidos no GitHub; homologação prática pendente. Objetivo finito: tornar a metodologia consultável por agentes executores, sem depender de contexto oral.
Escopo: criar, nesta ordem:
1. `AGENTS.md`: contrato de execução, travas, fontes e precedência.
2. `protocolos/GITFLEX.md`: planejamento antecipado e plano de tarefa, gates, evidências, riscos e contrato de parada.
3. `protocolos/GITHUBUSTO.md`: recuperação de contexto e retomada.
4. `padroes/UX.md`: interação intuitiva, dados e autopreenchimento.
5. `governanca/ADR-PRD.md`: decisões universais e modelos segregados por projeto.
6. `referencias/SKILLS.md`: adaptação seletiva de Superpowers/Ponytail, com fontes e limites.
7. `README.md`: índice da biblioteca.
8. Ler os documentos do remoto e verificar escopo, links, arquivos exclusivamente textuais e ausência de dados privados; registrar estado real neste roadmap.

Baseline: repositório remoto vazio, branch padrão main; não há conteúdo anterior remoto a substituir. A documentação v0.1.0 entregue separadamente não será apagada ou declarada homologada. Não publicar suas evidências históricas brutas em repositório público.
Critérios: protocolos com apelidos e gatilhos; executor sem decisões implícitas; preservação de comportamento existente; parada com três opções; requisitos de UX e dados; ADR/PRD rastreáveis; fontes externas identificadas. Nenhum executável.
Se acesso, autorização ou evidência falhar, interromper a etapa afetada e registrar a causa. Não improvisar novas tarefas. Homologação de aplicação em projetos não faz parte deste escopo.

## Futuras atividades (não autorizadas para execução por este plano)
- GF-002: reconciliar catálogo v0.1.0 e inventário de projetos; confirmar visibilidade e fontes oficiais antes de inserir conteúdo particular.
- GF-003: aplicar um Gitflex piloto a uma alteração real, em ambiente isolado, mediante autorização.
- GF-004: consolidar técnicas comprovadas e lições aprendidas, sem converter hipóteses em regras.

## GF-005 — Arcologia como skill universal
Estado: documentação concluída e relida no GitHub; homologação prática pendente. Ordem explícita de 2026-12-21.
Objetivo: separar a skill universal da documentação particular e fixar a sequência Usuário → ADR e PRD → Gitflex → Execução → Githubusto → Homologação.
Baseline: oito documentos da GF-001 verificados; manter conteúdo compatível e histórico Git. Escopo: criar SKILL.md portátil na raiz; ajustar README, AGENTS, governança e protocolos; criar índice de isolamento de projetos sem conteúdo particular; reler arquivos e atualizar estado. Não alterar projetos consumidores, permissões, executar scripts ou instalar a skill.
Critérios: ponto de entrada universal; fluxo obrigatório e gates explícitos; Githubusto após execução para reconciliar evidências e também quando houver perda de contexto; ADR/PRD e regras específicas somente no contexto do projeto; referências universais por ID e versão, sem incorporar regras particulares; nenhum dado privado no repositório público; preservação das travas existentes. Homologação em agente real permanece pendente.

Evidência GF-005: SKILL.md e projetos/README.md criados; README, AGENTS, ADR/PRD, Gitflex e Githubusto atualizados e relidos; sequência oficial e isolamento confirmados por inspeção textual. Nenhuma instalação ou alteração em projeto consumidor. Commit anterior à atualização de encerramento: 37b2d469abf637d814aa541e7b8e32a2b949ba54.

## GF-006 — Anti-Infinito e continuidade por etapa
Estado: documentação concluída e verificada por releitura; piloto e homologação prática pendentes. Origem: ordem explícita de 2026-12-21. Baseline: encerramento GF-005, commit 8c8c350637dc88576542aa38867b7f279a4d8938.
Objetivo finito: reduzir perguntas, planejamento e etapas desnecessárias, priorizar referências completas e persistir contexto de cada etapa no GitHub. Escopo: criar protocolo ANTI-INFINITO e modelo textual de contexto; atualizar SKILL, AGENTS, Gitflex, Githubusto, governança ADR/PRD, índice e isolamento de projetos; reler e registrar evidência. Preservar PARE-3, segurança, autorização, isolamento e fluxo oficial. Não alterar projetos consumidores nem executar piloto.
Critérios: meta de até três perguntas decisórias por módulo coeso, sem perguntas artificiais ou multiplicação de módulos para contornar a meta; derivação rastreável de decisões subordinadas; referências externas no início e internas como fonte de produto em maturidade; riscos proporcionais, critério de parada e contexto versionado por etapa. Bloqueio genuíno não autoriza improvisação; se três perguntas não bastarem, interromper e explicar exceção ou replanejamento, sem abrir questionário infinito. Sem dados particulares no núcleo público.

Evidência GF-006: dois arquivos novos, sete documentos integrados, nove arquivos relidos no remoto e presença dos requisitos confirmada por inspeção textual. Commit anterior ao encerramento: 4c6933ed24f8acb1f0f29911af3df77365316012. Nenhum projeto consumidor alterado; sem teste prático com agente executor.

## GF-007 — Cliente e beta-tester, nunca DEV
Estado: documentação concluída e relida no GitHub; piloto e homologação prática pendentes. Origem: ordem explícita de 2026-12-21. Baseline: GF-006 encerrado no commit 831ae6c48c9f09d93977e95f55558d613e3a3327.
Objetivo: transferir decisões estruturais para a IA planejadora, consultar o cliente somente após investigar e preparar Gitflex base, promover reaproveitamento e referências. Escopo: criar protocolo CLIENTE-FIRST; alinhar SKILL, AGENTS, Gitflex, Anti-Infinito, ADR/PRD, modelo de contexto, README e Githubusto; verificar e registrar. Preservar fluxo, separação de papéis, limites, PARE-3, autorização e privacidade. Nenhum projeto consumidor alterado.
Critérios: cliente decide necessidades, experiência e consequências materiais, nunca detalhes de engenharia; planejador resolve decisões técnicas dentro do escopo delegado, documenta ADR e Gitflex, compara reaproveitamento versus isolamento e pesquisa referências proporcionais à maturidade; Gitflex base preliminar antes de perguntas, finalizado após respostas; executor continua estritamente limitado ao plano; bloqueio técnico retorna ao planejador, não ao cliente como DEV. Contexto e evidências persistidos. Homologação prática pendente.

Evidência GF-007: protocolo CLIENTE-FIRST criado; oito documentos integrados; nove arquivos relidos e requisitos confirmados por inspeção textual. Commit anterior ao encerramento: 8ed7d8f3b3fe8a66210dac09d5f6736fd7af071d. Nenhum projeto consumidor alterado, sem piloto prático.

## GF-008 — Gitflex 3 colunas e pré-checagem do executor
Estado: documentação concluída e relida; piloto e homologação prática pendentes. Origem: ordem explícita do cliente de 2026-12-21. Baseline: GF-007, commit c5ae2050d656d4415184361c06038adcde4cd4fc. Escopo exclusivamente documental da skill universal.

| Coluna 0 — Objetivo | Coluna 1 — Planejamento | Coluna 2 — Execução |
|---|---|---|
| GF-008.1 Formalizar três colunas e pré-checagem | Preservar CLIENTE-FIRST, ANTI-INFINITO, PARE-3 e fluxo oficial. Criar modelo Markdown de exatamente três colunas; separar objetivo, raciocínio técnico e comandos de execução; registrar critérios e portão de pré-checagem somente leitura. | Criar modelos/GITFLEX-3-COLUNAS.md com tabela 0/1/2 e contrato de pré-checagem; atualizar protocolos/GITFLEX.md; conferir formato e ausência de autorização implícita. |
| GF-008.2 Integrar regra universal | Alinhar pontos de entrada, ADR/PRD, continuidade e contexto sem alterar regras particulares. A planejadora resolve dúvidas técnicas; o cliente decide somente consequências de produto e autorizações. | Atualizar SKILL.md, AGENTS.md, protocolos/CLIENTE-FIRST.md, protocolos/GITHUBUSTO.md, governanca/ADR-PRD.md, modelos/CONTEXTO-ETAPA.md e README.md; registrar contexto da etapa. |
| GF-008.3 Verificar e encerrar | Reler arquivos e confirmar três colunas, pré-checagem antes de alterações, retorno de dúvidas, revisão e autorização vinculadas à versão do plano. Não declarar teste Codex real. | Consultar arquivos no GitHub, registrar resultado no contexto e ROADMAP.md, encerrar documentação. |

Critério de pronto: modelo e regra integrados, contexto versionado e verificação textual concluída. Nenhum projeto consumidor alterado; piloto pendente. A pré-checagem documental desta atualização cabe ao agente presente, não equivale a execução/teste pelo Codex. Não executar código nem instalar ferramentas.

Evidência GF-008: modelo de três colunas e oito documentos integrados verificados por releitura; [contexto da etapa](contextos/GF-008/01-documentacao.md) registrado. Sem execução real do Codex, sem alterações em projeto consumidor. Commit anterior ao registro de contexto: 697bc695fb3c2c453d205c13848fe4796fc5c599.
