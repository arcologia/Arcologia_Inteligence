# Githubusto — renovação de contexto
ID ARC-GH-001 | apelido oficial: Githubusto | origem: ordem explícita de 2026-12-21

Gatilhos: conclusão da execução antes da homologação (etapa obrigatória do fluxo Usuário → ADR e PRD → Gitflex → Execução → Githubusto → Homologação), perda de contexto, compactação de conversa, troca de agente/modelo, retomada após interrupção, versão divergente ou dúvidas sobre o estado atual. Pode ser invocado pelo usuário ou detectado pelo agente.

1. Suspenda alterações até recuperar contexto. Identifique objetivo atual e últimas ordens válidas da conversa; separe decisões confirmadas de sugestões.
2. Leia GitHub oficial: AGENTS, roadmap geral, sub-roadmap ativo, ADRs e PRDs relevantes, commits/PRs, registros de contexto de cada etapa e diário de execução. Verifique também estado local e ambiente efetivo quando acessíveis, sem confundir local, remoto e publicado.
3. Concilie estado observado: concluído, em execução, pendente, bloqueado; preserve histórico e mudanças alheias. Não refaça atividade validada sem motivo (mudança, falha ou risco novo).
4. Recupere autorização, gates, objetivo finito, regras preservadas, passo atual, evidências e próximo passo previsto. Prepare resumo de continuidade compacto com links e IDs, baseline e limitações.
5. Se faltar informação ou houver conflito, acione PARE-3; se GitHub obrigatório inacessível, não execute edição. Nunca invente histórico nem prossiga apenas pela memória.
6. Quando a execução estiver concluída, prepare evidências e pendências para homologação humana, sem confundir revisão de contexto com aprovação. Caso contrário, retome a partir do primeiro passo autorizado e não concluído. Antecipe os próximos passos já planejados, sem autorizar tarefas futuras por conta própria. Registre nova evidência no roadmap e encerre quando atingir o critério de pronto.

Saída mínima: objetivo, fonte e commit, decisões vigentes, estado real, último passo verificado, próxima ação autorizada, bloqueios e evidências. Githubusto recupera inteligência; Gitflex documenta inteligência; nenhum deles concede permissões novas.

Recupere também o total acumulado de perguntas decisórias do módulo, respostas, derivações, referências e limites do [ANTI-INFINITO](ANTI-INFINITO.md). Não reinicie a contagem ao trocar de agente. Atualize o [contexto de etapa](../modelos/CONTEXTO-ETAPA.md) antes da passagem ou homologação; preserve fontes e decisões válidas.

Mantenha evidências e decisões específicas na documentação segregada do projeto, não no núcleo da skill universal.
