# Modelo Gitflex — roadmap de três colunas
ID ARC-GF-002 | apelidos: GITFLEX-3C e PRÉ-CHECAGEM | ordem explícita de 2026-12-21.

## Cabeçalho obrigatório
Projeto, módulo, ID, roadmap pai (se aplicável), versão do plano, baseline (repositório/branch/commit/ambiente), ADR/PRD e contexto associados, escopo autorizado, estado, critérios de pronto. O cabeçalho não é uma quarta coluna.

| Coluna 0 — Objetivo | Coluna 1 — Planejamento | Coluna 2 — Execução |
|---|---|---|
| 🟢 GF-ID.01 — resultado verificável; aceite do produto e o que preservar. | 🟡 P01.1 — fatos do estado atual, fontes e dependências. P01.2 — decisão técnica, reúso/extensão/isolamento, arquivos e símbolos afetados, solução detalhada, casos relevantes e resultado esperado; ADR/PRD vinculados. P01.3 — backup, rollback, testes, riscos e parada proporcionais ao objetivo. | 🔴 E01.1 — pré-condição, ação exata, caminho/símbolo e entrada. E01.2 — ação seguinte com saída esperada. E01.3 — executar verificação definida e registrar evidência; se divergente, parar e reportar. |
| 🟢 GF-ID.02 — próximo resultado necessário, se houver. | ⚪ P02.1 — detalhamento suficiente para eliminar decisões do executor; referências versionadas e dependências explícitas. | 🔴 E02.1 — ação determinística com resultado esperado, limite e evidência. |

Este é um modelo, não um roteiro autorizado. Substituir exemplos por fatos do projeto. Usar exatamente as três colunas numeradas 0, 1 e 2 em roadmap geral ou específico, com linhas vinculadas por IDs; detalhes extensos podem ser documentos textuais versionados referenciados na célula correspondente, sem perder a sequência. Nenhuma instrução executável fica implícita. Não criar coluna de estado; cada célula tem emoji próprio e a evidência fica no cabeçalho/contexto ou na linha pertinente. Não exigir uma linha por ação trivial.

## STATUS-3C — formato obrigatório das células
Cada célula começa com exatamente um emoji de status, seguido diretamente pelo conteúdo integral da fase, sem rótulo textual de status. A coluna 0 acompanha a definição do objetivo; a 1 acompanha o planejamento; a 2 acompanha a execução. Os três status são independentes e atualizados por evidência, sem propagar automaticamente o status de uma fase às demais. Legenda única fora da tabela: 🟢 concluído/comprovado; 🟡 em andamento; 🔵 pronto para a próxima fase (na coluna 2, somente com pré-checagem e autorização aplicável); 🔴 bloqueado por dependência ou autorização; ⚪ não iniciado. Preservar a descrição da tarefa, passos, decisões, evidências e condições de parada; explicar bloqueios e dependências no conteúdo ou contexto, sem substituir o texto da tarefa por um rótulo. Não criar quarta coluna. Status verde na definição do objetivo não implica implementação; nenhum emoji concede autorização.

Os emojis acima são exemplos ilustrativos, não evidência de andamento de projeto. O texto após o emoji é o próprio objetivo, planejamento ou passo de execução; não escrever rótulos repetitivos como "Em andamento" ou "Bloqueado" no início da célula. Atualizar o emoji da fase correspondente sem apagar o conteúdo.

## Contrato das colunas
0 — OBJETIVO: resultado, escopo, critérios observáveis, funcionalidades preservadas; representa intenção do cliente.
1 — PLANEJAMENTO: responsabilidade exclusiva da IA planejadora; minucioso para o escopo, com decisões técnicas concluídas, referências, impacto, sequência, alternativas rejeitadas, testes e condições de parada. Não transferir pesquisa ou escolha de solução ao executor.
2 — EXECUÇÃO: somente passos concretos, ordenados e verificáveis para o Codex ou executor equivalente. Indicar localização, pré-condição, entrada, ação, saída esperada, verificação e condição de parada; usar comandos como texto quando necessários, nunca arquivos executáveis de orquestração. Referenciar instruções exatas da coluna 1 quando necessário, sem delegar escolha. Nenhuma pesquisa exploratória, decisão de arquitetura ou melhoria espontânea nesta coluna. O executor lê as três colunas e executa somente a 2 após liberação.

## PRÉ-CHECAGEM — portão anterior à execução
Codex recebe a revisão final do Gitflex, AGENTS, ADR/PRD, contexto e autorização aplicável. Antes de qualquer alteração de código, configuração, dados ou ambiente, somente leitura: confira baseline, arquivos/símbolos, dependências, consistência entre 0/1/2, passos e entradas completos, resultados verificáveis, riscos materiais, testes, backup/rollback, escopo e permissões. Não criar arquivos, instalar, editar, fazer commit, publicar ou executar o plano nesta fase. Não corrigir lacunas por iniciativa própria. Limitar a checagem ao escopo e ao ANTI-INFINITO.

Devolver à conversa de planejamento um parecer curto:
- Gitflex ID e revisão/commit conferido; baseline real.
- PRONTO PARA LIBERAÇÃO ou BLOQUEADO.
- Dúvidas/lacunas/divergências reais, IDs de linhas/passos e evidências; se não houver, declarar nenhuma.
- O que precisa ser esclarecido, sem implementar solução.
- Confirmação de que nenhuma alteração de produto ocorreu.

A planejadora resolve dúvidas técnicas aqui, registra decisões e atualiza as colunas afetadas, ADR/PRD e contexto no GitHub; o cliente só decide comportamento/experiência ou autorizações materiais (CLIENTE-FIRST, PARE-3 e ANTI-INFINITO). Reenviar revisão corrigida para checar apenas o que mudou e seus impactos. Não repetir checagens válidas sem motivo nem abrir ciclos de revisão infinitos. O executor não se autolibera: iniciar somente após parecer sem bloqueios e autorização aplicável à revisão conferida, registrada pela parte responsável; se revisão ou baseline mudar materialmente, suspender e revalidar o afetado. Durante a execução, divergência não prevista => parar e devolver à planejadora, não improvisar. Registre parecer, revisão, autorização e evidências no contexto do projeto por meio da parte autorizada a escrever; a pré-checagem em si permanece somente leitura.

## Critério de pronto
Coluna 0 define o resultado; coluna 1 contém o raciocínio e as decisões necessárias; coluna 2 permite execução verificável sem decisões estruturais. Pré-checagem e liberação registradas; execução, Githubusto e homologação permanecem distintos. Modelo não comprova que um agente real cumprirá as regras; exige piloto.
