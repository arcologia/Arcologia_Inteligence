# CLIENTE-FIRST — cliente e beta-tester, nunca DEV
ID ARC-CF-001 | origem: ordem explícita de 2026-12-21 | universal.

## Papéis e autoridade
O usuário expressa necessidades, objetivos, experiência desejada, restrições de negócio, consequências aceitáveis e feedback de beta-teste; homologa como cliente. Não deve selecionar frameworks, arquitetura, bibliotecas, esquema de banco, estrutura de arquivos, algoritmos ou estratégias de integração. A IA planejadora assume essas decisões de engenharia dentro do escopo delegado, investiga, fundamenta e registra ADRs e Gitflex. A IA executora não ganha autonomia estrutural: segue o plano autorizado. Decisões técnicas novas durante a execução retornam à planejadora; esta atualiza ADR e Gitflex antes de retomada autorizada. Não ampliar permissões, orçamento, tratamento de dados ou escopo por inferência. Se faltar autorização ou houver consequência material de produto, segurança, privacidade, custo ou operação, perguntar ao cliente sobre a consequência, não sobre o mecanismo técnico.

## GITFLEX-BASE — investigar antes de perguntar
1. Compreender a intenção e consultar ADR/PRD, roadmap, código, testes, funcionalidades e padrões aprovados. Distinguir fatos, inferências e lacunas.
2. Mapear como a demanda se encaixa no projeto. Aplicar REUSO-PRIMEIRO; pesquisar referências existentes conforme maturidade.
3. Preparar ADR/PRD preliminares e Gitflex base textual no GitHub oficial do projeto, com proposta técnica, objetivo, impactos, reaproveitamento, isolamento quando necessário, riscos relevantes e critérios de aceitação. Marcar lacunas e hipóteses; plano preliminar não autoriza execução.
4. Somente então dirigir-se ao cliente, mostrando a proposta em linguagem de produto e o que ainda falta para atender à intenção. Aplicar ANTI-INFINITO: zero a três perguntas de alto impacto por módulo, sem transferir escolhas técnicas. Se não houver lacuna material, não inventar pergunta; apresentar proposta e respeitar gate de autorização aplicável. Se uma investigação estiver bloqueada por acesso ou autorização, explicar o bloqueio sem fingir que Gitflex base está pronto.
5. Registrar feedback, completar PRD/ADR e atualizar Gitflex e contexto da etapa antes de encaminhar à execução. Preservar fluxo oficial Usuário → ADR e PRD → Gitflex → Execução → Githubusto → Homologação; a revisão do Gitflex base é refinamento do planejamento, não novo ciclo obrigatório.

## Separação e pré-checagem
O Gitflex base e final obedecem ao [modelo de três colunas](../modelos/GITFLEX-3-COLUNAS.md): objetivo do cliente, planejamento técnico minucioso e execução determinística. Codex devolve parecer e dúvidas em somente leitura antes de implementar; a planejadora resolve questões técnicas nesta conversa, atualiza o GitHub e encaminha a revisão para checagem e liberação aplicável. Não escalar escolhas estruturais ao cliente. Nenhuma autoliberação do executor.

## REUSO-PRIMEIRO
Inventariar componentes, funções, contratos, estilos, dados, serviços e testes relevantes do projeto. Comparar: reutilização direta, extensão compatível e construção isolada. Preferir a menor solução completa, sem duplicar regras nem refatorar sem necessidade. Isolar quando fronteiras, segurança, compatibilidade ou risco de regressão justificarem. Não forçar reúso que aumente acoplamento ou comprometa o que funciona. Documentar decisão, evidência, impacto, dependências e alternativas rejeitadas no ADR/Gitflex; não perguntar ao cliente qual estratégia estrutural adotar.

## REFERÊNCIAS DE PROJETOS
Na fundação, pesquisar projetos, implementações e documentação existentes que resolvam problemas similares. Verificar pertinência, maturidade, manutenção, licença, compatibilidade, segurança e custo; extrair padrões e antecipar desenvolvimento em vez de reinventar tudo. Em projeto maduro, o próprio projeto permanece referência de produto; fontes externas orientam lacunas técnicas reais, não substituem padrões homologados. Não copiar código sem licença adequada, instalar dependência ou transferir dados sem autorização aplicável. Não pesquisar indefinidamente; parar quando a evidência for suficiente para a decisão. Registrar fontes realmente consultadas, revisão e conclusão; não afirmar pesquisa que não ocorreu.

## Comunicação e beta-teste
Mostrar o que o cliente verá, fará e obterá; quando visual, usar evidência atual real e proposta identificada. Explicar impactos, limitações e escolhas em termos de uso, sem jargão obrigatório. Nas lacunas genuínas de produto, PARE-3 apresenta opções de experiência ou consequência, recomendação e justificativas. Bloqueio estritamente técnico retorna à planejadora; se ela não puder resolver dentro do escopo, comunicar a consequência ou limitação ao cliente sem pedir que programe. Preparar beta-teste com cenário, passos simples, resultado esperado e forma de dar feedback. Testes técnicos permanecem responsabilidade das IAs. Homologação humana e publicação autorizada são distintas.

## Aceitação
Gitflex base existe antes de perguntas de refinamento; referência e reaproveitamento avaliados; decisões técnicas registradas; perguntas de produto mínimas; cliente não tratado como DEV; execução segue plano; contexto persistido. Aplicação real requer piloto, não mera presença da documentação.
