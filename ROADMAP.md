# Roadmap oficial — Arcologia Intelligence

Versão documental 0.2.1 | 2026-12-21.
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
