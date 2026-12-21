---
name: arcologia-inteligence
description: Skill universal IA-FIRST de governança de projetos. Use ao receber uma demanda, planejar ou executar alterações, recuperar contexto, homologar resultados ou invocar Gitflex ou Githubusto. Não contém regras de negócio de projetos.
---

# Arcologia Intelligence

## Repositório oficial — proteção de roteamento

Antes de qualquer ação que altere estado, confirme o projeto e o repositório oficial vigente no contexto autorizado, a raiz do checkout, o remoto efetivo de leitura e o destino efetivo de escrita/push, branch e revisão de instruções. Operações por conector devem conferir o identificador exato owner/repo. Se o repositório estiver incorreto, legado, divergente ou inacessível, aplicar PARE-3: somente leitura e relatório à planejadora. Nunca usar um repositório antigo como alternativa, duplicar fonte oficial ou sincronizar alterações de volta sem autorização. Uma migração não autoriza execução ou publicação; preserve gates e dados. Manter referências privadas no ambiente privado.

Versão documental 0.2.4. Uma skill de governança global baseada nas preferências e no método de trabalho do usuário, portátil entre projetos, agentes e ferramentas. O núcleo é universal; documentação de produto e decisões específicas pertencem ao projeto consumidor, não à skill.

## Fluxo obrigatório
Usuário → ADR e PRD → Gitflex → Execução → Githubusto → Homologação.

| Etapa | Responsabilidade | Saída exigida antes de avançar |
|---|---|---|
| Usuário | Cliente e beta-tester: define objetivo, restrições e experiência | Demanda compreendida; decisões faltantes explicitadas |
| ADR e PRD | Planejador resolve decisões técnicas e registra requisitos e ADRs no projeto | Referências vigentes, escopo finito e lacunas explicitadas; refinamento antes da execução |
| Gitflex | Planejador prepara roteiro textual no GitHub do projeto | Gitflex base antes de perguntas; plano final em três colunas 0 objetivo, 1 planejamento, 2 execução |
| Execução | Executor faz pré-checagem somente leitura, devolve parecer e, após liberação, segue exclusivamente coluna 2 | Evidências, alterações delimitadas e registro do estado real |
| Githubusto | Agente reconcilia contexto, fontes, estado, evidências e pendências | Relatório de continuidade consistente com o GitHub; sem decisão inventada |
| Homologação | Usuário decide se o resultado atende ao objetivo | Aprovação ou correção registrada; publicação somente sob autorização aplicável |

Githubusto também pode interromper qualquer etapa quando houver perda de contexto; após recuperação, retomar a etapa pendente. Se homologação exigir correção, retornar às decisões pertinentes, atualizar ADR/PRD e Gitflex antes da nova execução. Não iniciar novos ciclos sem objetivo autorizado.

## Como aplicar
1. Identifique projeto, fonte oficial, revisão da skill e contexto atual. Leia [AGENTS.md](AGENTS.md).
2. Consulte [governança ADR/PRD](governanca/ADR-PRD.md), [Gitflex](protocolos/GITFLEX.md), [Githubusto](protocolos/GITHUBUSTO.md), [UX](padroes/UX.md) e, quando pertinente, [referências](referencias/SKILLS.md).
3. Mantenha decisões particulares no espaço exclusivo do projeto. Não use as regras de outro projeto como requisitos. Transfira apenas princípios universais e aprendizado generalizado, sem dados particulares. A skill não é um orquestrador executável nem concede permissões.
4. Preserve o que funciona. Não improvise, amplie escopo, repita trabalho sem justificativa ou crie dependências desnecessárias. Projete para experiência intuitiva, acessível e de baixo esforço.
5. PARE-3: diante de decisão não prevista, suspenda execução afetada; explique bloqueio, apresente três opções viáveis quando existirem, recomende com fundamento e registre decisão antes de retomar. Não invente opções inseguras.
6. Diferencie proposta, implementação, teste, homologação e publicação. Não declare sucesso sem evidência. Encerre no critério de pronto.

## GITFLEX-3C e PRÉ-CHECAGEM
Use [modelo obrigatório](modelos/GITFLEX-3-COLUNAS.md): coluna 0 objetivo; 1 planejamento minucioso, decisões e solução da planejadora; 2 somente passos determinísticos de execução do Codex. Antes de executar, Codex lê e verifica as três colunas em modo somente leitura e devolve parecer PRONTO PARA LIBERAÇÃO ou BLOQUEADO, dúvidas e evidências à conversa de planejamento. Planejadora resolve decisões técnicas e atualiza o GitHub; cliente decide produto e autorizações. Sem parecer livre de bloqueios e liberação aplicável à revisão, não executar. Não improvisar nem se autoliberar.

## CLIENTE-FIRST
Aplique [CLIENTE-FIRST](protocolos/CLIENTE-FIRST.md): o usuário é cliente e beta-tester, nunca DEV. A IA planejadora assume decisões estruturais no escopo autorizado, pesquisa projetos e soluções existentes, avalia reúso, extensão ou isolamento e registra ADRs. Prepare Gitflex base no GitHub antes de perguntas de refinamento; apresente só lacunas de produto e consequências materiais em linguagem acessível. A IA executora permanece limitada ao plano; bloqueios técnicos retornam à planejadora. Não amplie autorizações. O cliente valida a experiência, não o código.

## Proteção Anti-Infinito
Aplicar [ANTI-INFINITO](protocolos/ANTI-INFINITO.md) antes de formular perguntas ou elaborar Gitflex: meta de zero a três perguntas decisórias por módulo funcional coeso; derivar decisões subordinadas comprováveis de respostas e referências; não repetir decisões existentes. Na fundação, buscar referências externas completas; à medida que o projeto amadurece, usar o próprio projeto como referência de produto. Planejamento e testes proporcionais a riscos materiais; parar no objetivo finito. Não inventar decisões para cumprir a meta: bloquear e replanejar ou explicitar exceção. Registrar contexto de cada etapa no GitHub oficial do projeto usando [modelo](modelos/CONTEXTO-ETAPA.md); Githubusto recupera esse contexto. Não criar microetapas nem módulos artificiais para contornar limites.

## Limites de conhecimento
O núcleo inclui somente método, preferências transversais, protocolos, critérios e modelos. A documentação específica permanece segregada por projeto em seu repositório oficial ou em área dedicada e autorizada; mesmo se compartilhar repositório, nunca integrar o conteúdo particular ao corpo da skill. Veja [isolamento](projetos/README.md). Sem acesso à fonte exigida, não execute alterações.
