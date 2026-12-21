# Arcologia Intelligence
Skill universal IA-FIRST de governança global para Vibe Coding. Versão 0.2.4. Conhecimento em texto, com apelidos invocáveis, rastreabilidade e critérios verificáveis.

## Entrada para agentes
Comece em [SKILL.md](SKILL.md), o ponto de entrada universal, e [AGENTS.md](AGENTS.md). Leia o [roadmap oficial](ROADMAP.md), o [Gitflex](protocolos/GITFLEX.md) para planejar antes de alterar e o [Githubusto](protocolos/GITHUBUSTO.md) para recuperar contexto.
Consulte [UX](padroes/UX.md), [ADR e PRD](governanca/ADR-PRD.md) e [skills complementares](referencias/SKILLS.md).

## Apelidos
Gitflex: documentação orquestradora de mudanças. Githubusto: renovação de contexto. PARE-3: parar diante de decisão não prevista e solicitar escolha. AUTO-SANITIZA: normalizar e validar entradas tolerantes conforme contrato. Os dois últimos são identificadores documentais propostos para regras explícitas. Nenhum protocolo concede permissões por si só.

## Proteção
Esta edição é pública e contém princípios gerais, não dados privados dos projetos. Documentos específicos são segregados em ambientes autorizados. A versão histórica 0.1.0 existe separadamente; a reconciliação integral e o piloto em projeto real permanecem pendentes. Nenhum executável faz parte desta biblioteca.

## Fluxo oficial
Usuário → ADR e PRD → Gitflex → Execução → Githubusto → Homologação.
A skill contém apenas princípios transversais, protocolos e modelos; os documentos particulares ficam no [espaço segregado por projeto](projetos/README.md), preferencialmente na fonte oficial de cada projeto. A skill não é um catálogo de regras de negócio nem um orquestrador executável.

## Proteção Anti-Infinito
[ANTI-INFINITO](protocolos/ANTI-INFINITO.md): meta de 0–3 perguntas decisórias por módulo, decisões derivadas rastreáveis, referências progressivas e planejamento finito. [Modelo de contexto de etapa](modelos/CONTEXTO-ETAPA.md): registro persistente no GitHub oficial de cada projeto para continuidade via Githubusto.

## Cliente e beta-tester
[CLIENTE-FIRST](protocolos/CLIENTE-FIRST.md): a IA planejadora resolve engenharia, pesquisa referências e avalia reúso/extensão/isolamento. Gitflex base precede perguntas de refinamento. Cliente define necessidades e homologa; executor segue o plano sem improvisar.

## Gitflex de três colunas
[Modelo GITFLEX-3C](modelos/GITFLEX-3-COLUNAS.md): 0 objetivo, 1 planejamento minucioso, 2 execução. Codex faz pré-checagem somente leitura, devolve dúvidas e parecer à planejadora e só executa coluna 2 após liberação aplicável.
