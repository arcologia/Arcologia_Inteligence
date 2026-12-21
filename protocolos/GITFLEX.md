# Gitflex — planejamento orquestrador de tarefas

## Repositório oficial — proteção de roteamento

Antes de qualquer ação que altere estado, confirme o projeto e o repositório oficial vigente no contexto autorizado, a raiz do checkout, o remoto efetivo de leitura e o destino efetivo de escrita/push, branch e revisão de instruções. Operações por conector devem conferir o identificador exato owner/repo. Se o repositório estiver incorreto, legado, divergente ou inacessível, aplicar PARE-3: somente leitura e relatório à planejadora. Nunca usar um repositório antigo como alternativa, duplicar fonte oficial ou sincronizar alterações de volta sem autorização. Uma migração não autoriza execução ou publicação; preserve gates e dados. Manter referências privadas no ambiente privado.

ID ARC-GF-001 | apelido oficial: Gitflex | origem: ordem explícita de 2026-12-21

## Posição no fluxo universal
Usuário → ADR e PRD → **Gitflex** → Execução → Githubusto → Homologação. Antes de elaborar o plano, identifique e registre requisitos e decisões específicos no contexto do projeto; lacunas técnicas são resolvidas pela planejadora; lacunas materiais de produto passam por PARE-3 após Gitflex base. O Gitflex particular fica na fonte oficial ou no espaço exclusivo do projeto, nunca no núcleo da skill. Após execução, Githubusto reconcilia evidências antes da homologação.

## Gatilho e objetivo
Antes de construir, editar ou realizar atividade que altere estado, documente no GitHub. Pedido "faça um Gitflex" significa criar ou atualizar roadmap geral e/ou plano específico, não executar a mudança. Use roadmap oficial existente; se a complexidade exigir, crie sub-roadmap vinculado ao item pai, sem fontes concorrentes. Use Markdown ou formatos textuais não executáveis (JSON, YAML, TXT). Não armazene roteiros de implementação como .ps1, .sh, .bat ou outros executáveis. Trechos técnicos e comandos necessários podem ser descritos como texto, não como automação autorizada.

## GITFLEX-3C — estrutura obrigatória
Todo Gitflex geral ou específico deve ser um roadmap textual de exatamente três colunas numeradas: 0 Objetivo, 1 Planejamento minucioso da IA planejadora, 2 Execução ordenada e determinística do Codex. Use [modelo oficial](../modelos/GITFLEX-3-COLUNAS.md). A coluna 0 fixa o resultado; a 1 concentra investigação, decisões, referências, riscos e solução detalhada; a 2 contém exclusivamente passos concretos de execução, entradas, saídas esperadas e verificação. O executor lê todas, mas executa somente a 2 após liberação. Vincule por IDs e referências versionadas, sem quarta coluna. Planejamento preliminar segue a mesma estrutura, com lacunas explícitas e execução bloqueada.

## STATUS-3C — acompanhamento visual independente por fase
Cada célula começa com exatamente um emoji de status, seguido diretamente pelo conteúdo integral da fase, sem rótulo textual de status. A coluna 0 acompanha a definição do objetivo; a 1 acompanha o planejamento; a 2 acompanha a execução. Os três status são independentes e atualizados por evidência, sem propagar automaticamente o status de uma fase às demais. Legenda única fora da tabela: 🟢 concluído/comprovado; 🟡 em andamento; 🔵 pronto para a próxima fase (na coluna 2, somente com pré-checagem e autorização aplicável); 🔴 bloqueado por dependência ou autorização; ⚪ não iniciado. Preservar a descrição da tarefa, passos, decisões, evidências e condições de parada; explicar bloqueios e dependências no conteúdo ou contexto, sem substituir o texto da tarefa por um rótulo. Não criar quarta coluna. Status verde na definição do objetivo não implica implementação; nenhum emoji concede autorização.

Atualizar somente a fase cuja condição mudou; registrar evidência e andamento no contexto. Em tabelas de detalhamento subordinadas, aplicar o mesmo formato quando representarem fases do Gitflex. Regra aprovada pelo responsável em 21/12/2026.

## ID-3C — código único de etapa por fase
Cada célula de roadmap ou detalhamento de fases começa com o emoji de status, seguido de código único e da descrição integral: `emoji ID-base.fase — conteúdo`. O ID-base estável identifica a etapa/linha; os sufixos `.0`, `.1` e `.2` identificam respectivamente objetivo, planejamento e execução. Exemplo: `GF-ID.01.0`, `GF-ID.01.1`, `GF-ID.01.2`. Subetapas usam IDs-base distintos, hierárquicos e vinculados ao pai. IDs de ações internas podem permanecer subordinados à célula. Não reutilizar, renumerar ou alterar IDs ao mudar status, texto ou posição; registrar vínculos históricos se houver consolidação. Citar o código exato da fase em pré-checagem, dúvidas, autorizações, evidências e andamento. Não criar quarta coluna. Regra definida em 21/12/2026.

## PRÉ-CHECAGEM obrigatória do Codex
Antes de alterar qualquer estado do produto, o executor confere somente em leitura a revisão do Gitflex, baseline, escopo, dependências, consistência das três colunas, instruções, testes, backup/rollback e autorizações. Devolve à conversa de planejamento parecer PRONTO PARA LIBERAÇÃO ou BLOQUEADO, com dúvidas, IDs, evidências e confirmação de nenhuma alteração. Não corrige, instala, edita, faz commit ou executa a coluna 2 nessa fase. A planejadora resolve dúvidas técnicas aqui e atualiza GitHub; o cliente decide apenas produto e autorizações materiais. Rechecar somente mudanças e impactos relevantes. O executor não se autolibera: execução exige parecer sem bloqueios e autorização aplicável à revisão conferida. Registrar parecer e liberação no contexto pela parte autorizada; durante execução, nova divergência implica parada, não improvisação. Seguir [modelo](../modelos/GITFLEX-3-COLUNAS.md).

## Proteção obrigatória ANTI-INFINITO
Leia [ANTI-INFINITO](ANTI-INFINITO.md) antes de planejar. Meta de zero a três perguntas decisórias por módulo coeso; usar referências completas e decisões existentes para resolver cadeias de decisões subordinadas, explicitando suas consequências. Na fundação, pesquisar referências externas; em maturidade, usar o projeto como referência de produto. Priorizar riscos materiais e passos necessários, sem listas infinitas, microetapas artificiais ou revisões recursivas. Se a meta não for suficiente, parar e explicitar exceção ou replanejamento, sem improvisar. Manter contexto versionado de cada etapa no GitHub oficial ([modelo](../modelos/CONTEXTO-ETAPA.md)), antes da execução e nas transições, bloqueios e encerramento.

## CLIENTE-FIRST e Gitflex base
Aplicar [CLIENTE-FIRST](CLIENTE-FIRST.md): investigar antes de consultar o cliente, avaliar reúso direto, extensão ou isolamento e pesquisar projetos existentes conforme maturidade. Registrar ADR/PRD preliminares e Gitflex base no GitHub; somente depois apresentar proposta e lacunas de produto. Resolver as decisões estruturais dentro do escopo delegado sem pedir que o cliente atue como DEV. Refinar e finalizar antes de executar; se faltar acesso ou autorização, informar sem simular plano completo.

## Fase de planejamento (IA com capacidade de raciocínio)
1. Ler documentação, código relevante, testes e histórico; confirmar commit, ambiente, dependências e funcionalidades aprovadas. Registrar evidência e distinguir observado, inferido e não verificado.
2. Definir objetivo finito, exclusões, critérios de aceitação e baseline. Identificar usuários, jornada, acessibilidade, entradas, persistência, integrações, permissões e impacto em consumidores existentes.
3. Mapear efeitos em arquivos, funções, chamadas, contratos, configurações, dados, interface e testes. Antecipar erros prováveis do executor (arquivo errado, versão antiga, alteração indevida, falha silenciosa, regressão, duplicação, valores vazios e formatos inválidos). Descrever proteção e teste correspondente.
4. Resolver decisões existentes a partir de ADR/PRD; lacunas técnicas retornam à planejadora; lacunas de produto passam por PARE-3 em linguagem de cliente. Documentar regra de negócio, motivação, alternativa rejeitada e critérios. Não usar código como única fonte de uma regra.
5. Escolher menor mudança completa que preserve funcionalidades; documentar reúso, extensão ou isolamento e a justificativa, consultar referências relevantes e dispensar dependências desnecessárias. Não criar arquitetura para futuros hipotéticos. Se houver alteração visual, exigir captura atual real, proposta fiel e homologação conforme projeto.
6. Preparar passos ordenados, com resultado esperado e condição de parada. Identificar backup/rollback, isolamento, dados de teste, testes necessários e evidências reaproveitáveis. Registrar autorização para cada gate. Revisar plano procurando ambiguidades; encaminhar à execução somente quando todas as decisões do escopo estiverem resolvidas.

## Contrato do executor
Leia o plano completo e referências antes de alterar. Verifique baseline e pré-condições. Execute somente passos documentados; não decida uma solução alternativa, não refatore por conveniência, não amplie permissões, não invente arquivos ou testes. Uma saída inesperada não autoriza tentativa extra. Pare, preserve evidências e informe o bloqueio à planejadora; somente decisões de produto ou autorizações materiais são escaladas ao cliente. Aguarde instrução registrada. Não contorne limites técnicos nem controles de segurança. Backup, testes e publicação obedecem seus gates próprios. Não execute um comando perigoso simplesmente por estar escrito: segurança e autorização permanecem obrigatórias.

## Conteúdo do modelo textual (organizar nas três colunas e cabeçalho/contexto)
- ID / pai / objetivo / estado / responsáveis / fonte e commit de baseline.
- PRDs e ADRs aplicáveis; funcionalidades preservadas e fora de escopo; referências consultadas e decisão de reúso/extensão/isolamento; lacunas de produto do Gitflex base.
- Arquivos e símbolos permitidos; efeitos esperados; arquivos proibidos.
- Dependências existentes, ambiente isolado e backup verificável; rollback definido.
- Para cada passo: ID, pré-condição, entrada, ação exata (em texto), local, saída esperada, verificação, falha previsível, parada/rollback autorizado, evidência.
- Casos de teste proporcionais ao risco: caminho feliz, entradas inválidas, regressões relevantes, segurança, recuperação e UX conforme aplicável.
- Gates explícitos: aprovação do plano quando exigida, implementação, teste, homologação, publicação. Nenhum gate é implícito.
- Critério de pronto finito: resultado verificável, evidências e registro de pendências; melhorias futuras viram itens separados, não ciclos automáticos.
- Diário de execução e contexto por etapa: passo, estado, commit/diff, evidência, decisão, pergunta/derivação, referência e próxima ação prevista; link no roadmap. Usar o modelo de contexto e não duplicar fontes.

## Comentários de código (na futura edição autorizada de cada projeto)
Inclua referência curta no módulo ou ponto crítico, usando sintaxe nativa de comentário, sem repetição em cada linha: "GITFLEX: antes de editar, consulte AGENTS.md, roadmap, ADR/PRD e plano completo no GitHub oficial; divergência ou falta de decisão => PARE-3." Cite IDs e caminhos relativos pertinentes. Não exponha segredos e não use comentário como substituto da documentação. Regras estáveis devem ter fonte documental; valores de negócio variáveis podem ser configuráveis quando previsto, sem duplicar lógica nem deslocar controles de segurança ao cliente.

## Critério de qualidade
Um executor distinto consegue identificar o que fazer, onde, com quais limites, como verificar e quando parar, sem escolher decisões não previstas. Não declare essa capacidade comprovada até piloto real. Pare quando concluir o objetivo.
