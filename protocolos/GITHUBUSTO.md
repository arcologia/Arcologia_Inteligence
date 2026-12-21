# Githubusto — renovação de contexto

## Repositório oficial — proteção de roteamento

Antes de qualquer ação que altere estado, confirme o projeto e o repositório oficial vigente no contexto autorizado, a raiz do checkout, o remoto efetivo de leitura e o destino efetivo de escrita/push, branch e revisão de instruções. Operações por conector devem conferir o identificador exato owner/repo. Se o repositório estiver incorreto, legado, divergente ou inacessível, aplicar PARE-3: somente leitura e relatório à planejadora. Nunca usar um repositório antigo como alternativa, duplicar fonte oficial ou sincronizar alterações de volta sem autorização. Uma migração não autoriza execução ou publicação; preserve gates e dados. Manter referências privadas no ambiente privado.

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

Recupere também o Gitflex base, referências e decisões de reúso/extensão/isolamento conforme [CLIENTE-FIRST](CLIENTE-FIRST.md). Encaminhe lacunas técnicas à planejadora; não repita perguntas ao cliente nem o trate como DEV. Prepare homologação em termos de experiência e resultados observáveis.

Recupere as três colunas, revisão do Gitflex, parecer de PRÉ-CHECAGEM e autorização correspondente conforme [modelo](../modelos/GITFLEX-3-COLUNAS.md). Se faltar parecer sem bloqueios ou liberação da revisão, não retomar execução. Revalidar somente mudanças materiais e impactos.

Mantenha evidências e decisões específicas na documentação segregada do projeto, não no núcleo da skill universal.
