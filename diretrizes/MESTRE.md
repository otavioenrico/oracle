---
title: Diretrizes Mestras
description: Arquivo mestre que consolida, por tema, as diretrizes extraídas de todos os materiais em diretrizes/. Atualizar conforme novos materiais forem adicionados.
source: consolidado de diretrizes/*.md
topics:
  - master
  - claude-code
  - managed-agents
  - agent-architecture
  - evals
  - verification
  - memory
---

# Diretrizes Mestras

Este arquivo consolida, por tema, os aprendizados práticos de todos os documentos em `diretrizes/`. Não substitui os originais — cada seção referencia o(s) documento(s) fonte para aprofundamento.

**Como manter atualizado:** ao adicionar um novo material em `diretrizes/`, ler seu "Principais aprendizados"/"Boas práticas", encaixar cada ponto novo na seção temática correspondente abaixo (criando uma seção nova se o tema não existir), adicionar a referência ao documento na lista de fontes da seção, e listar o documento na tabela em [`diretrizes/README.md`](README.md).

## Fontes consolidadas

| Documento | Temas principais |
|---|---|
| [how-anthropic-claude-code.md](how-anthropic-claude-code.md) | Especificação, prompt engineering, verificação orientada a agentes |
| [evals-for-taste.md](evals-for-taste.md) | Evals, graders, hill climbing |
| [tool-skill-or-subagent.md](tool-skill-or-subagent.md) | Arquitetura de agentes (Tool/Skill/Subagent), context engineering |
| [ship-your-first-managed-agent.md](ship-your-first-managed-agent.md) | Claude Managed Agents (Agent/Environment/Session/Events) |
| [agents-that-remember.md](agents-that-remember.md) | Memória (Memory Store, Dreaming) |
| [making-agentic-workflows-trustworthy-dsl.md](making-agentic-workflows-trustworthy-dsl.md) | Confiabilidade de workflows, DSLs, auditabilidade |
| [running-ai-native-engineering-org.md](running-ai-native-engineering-org.md) | Gestão de engenharia AI-native |

---

## 1. Especificação e Engenharia de Prompt

> Fonte: [how-anthropic-claude-code.md](how-anthropic-claude-code.md)

- Não escreva prompts excessivamente prescritivos ("Construa X exatamente assim"). Descreva público-alvo, contexto, restrições, objetivos e prioridades — deixe Claude descobrir o resto através de perguntas (`Ask User Question`).
- Quanto mais tempo um agente roda de forma autônoma, maior o custo de uma especificação ruim: invista mais esforço validando o entendimento **antes** de implementar ("front-load verification").
- Para specs ricas (layout, componentes, estados, mockups), prefira HTML a Markdown — é navegável, clicável e muito mais fácil de revisar visualmente do que um documento de texto.
- Ao dar feedback visual, prefira enviar um screenshot a descrever o problema em texto.
- Explore múltiplas direções em paralelo (ex.: gerar 4 propostas visuais distintas) em vez de iterar continuamente sobre uma única interface.
- Use Auto Mode, Fast Mode (para prototipagem) e effort alto quando disponíveis.

## 2. Verificação

> Fontes: [how-anthropic-claude-code.md](how-anthropic-claude-code.md), [running-ai-native-engineering-org.md](running-ai-native-engineering-org.md), [evals-for-taste.md](evals-for-taste.md)

- Verificação ≠ testes: testes checam implementação, verificação confirma comportamento esperado. Torne a verificação parte natural da aplicação, não um passo à parte.
- Publique o estado interno de componentes de forma explícita (ex.: atributos `data-*` no DOM) para que agentes verifiquem comportamento sem precisar interpretar toda a estrutura.
- Defina contratos de verificação por componente: Schema, Fixtures, Known States, Invariants. Use "probes" para sair do happy path e procurar contratos quebrados.
- O mesmo mecanismo de verificação deve funcionar em três superfícies: dashboard humano, agente (via Playwright MCP) e CI headless (`bun verify` ou equivalente).
- Registre evidências (screenshots, vídeos, logs) de cada verificação — torna o processo auditável.
- Conforme a produtividade de implementação aumenta (agentes escrevem mais código), verificação se torna o novo gargalo. Priorize "shift left": automação → CI → code review → usuário, nunca o inverso.

## 3. Arquitetura de Agentes: Tool, Skill ou Subagent?

> Fontes: [tool-skill-or-subagent.md](tool-skill-or-subagent.md), [ship-your-first-managed-agent.md](ship-your-first-managed-agent.md)

Um agente que cresce organicamente (novo requisito → novo prompt/tool/subagent) degrada em qualidade não porque o modelo piorou, mas porque a arquitetura acumulou complexidade e conflitos de instrução. Regra geral, na ordem de prioridade:

1. **System Prompt**: só o que Claude precisa saber em *toda* tarefa. Mantenha mínimo (referência: um agente foi de ~400 para ~15 linhas).
2. **Primitivas padrão do Claude Code** (navegação de arquivos, execução de código, busca web, task list) antes de qualquer ferramenta customizada. Prefira executar código (ex. Python sobre um CSV) a jogar dados brutos no contexto.
3. **Skills**: para conhecimento que Claude precisa *às vezes*, não em toda tarefa (políticas, regras de domínio, procedimentos). Viabilizam Progressive Disclosure — o agente só carrega o que a tarefa atual exige.
4. **Ferramentas customizadas**: só depois de esgotar as primitivas padrão (ex.: integração com ERP/API específica).
5. **MCP**: só quando existir necessidade real de compartilhar a ferramenta entre múltiplos clientes/agentes — adotado cedo demais aumenta contexto e complexidade sem necessidade.
6. **Subagents**: use para paralelização real (pesquisa profunda, exploração simultânea) ou para obter uma "segunda opinião" com contexto limpo (revisão, auditoria). Não use como forma de organizar funcionalidades que um único agente resolveria — modelos recentes já dão conta de mais do que se imagina sem decompor. Prefira Callable Agents nativos do Claude Managed Agents a encapsular subagentes como tools (melhor observabilidade e rastreamento).

Valide toda refatoração de arquitetura com uma suíte de Evals (ver seção 5) — o processo de "hill climbing" (executar evals → identificar falha → mudar arquitetura → repetir) é o mesmo tanto para melhorar um agente quanto para decompô-lo.

## 4. Claude Managed Agents — Conceitos Base

> Fonte: [ship-your-first-managed-agent.md](ship-your-first-managed-agent.md)

- Arquitetura separa **Brain** (Agent Loop — planejamento/raciocínio, roda na infra da Anthropic) de **Hands** (Environment — execução de ferramentas, pode rodar na infra da Anthropic ou em infra própria via *Bring Your Own Compute*). Separar os dois melhora segurança (credenciais isoladas), reduz latência (TTFT) e aumenta confiabilidade (falha no ambiente não mata a sessão).
- Três componentes centrais: **Agent** (definição: modelo, prompt, tools, skills, MCP), **Environment** (onde tools executam) e **Session** (conecta Agent+Environment, persiste estado e histórico).
- Fluxo é orientado a **Events** (não request/response): mensagens, tool calls, respostas e mudanças de estado são transmitidos em tempo real.
- Sessões persistem na infra da Anthropic — fechar o navegador não mata o Agent Loop; não é necessário implementar banco de dados próprio para isso.
- Quanto mais rico o contexto fornecido (logs, métricas, runbooks, post-mortems), melhor o resultado — Context Engineering é um dos fatores mais determinantes de qualidade.

## 5. Evals

> Fonte: [evals-for-taste.md](evals-for-taste.md)

- Não existe melhoria sistemática sem uma forma sistemática de medir qualidade. Benchmarks públicos (SWE Bench, ARC AGI etc.) medem capacidade geral do modelo, não o comportamento específico do seu produto — construa evals do seu próprio produto.
- Antes de perguntar "como construo um eval", pergunte "o que realmente importa medir". Nunca crie um eval cuja informação não gere uma ação (o que faço se o número piorar?).
- Três tipos de grader, cada um com seu trade-off:
  - **Code-based**: rápido, barato, determinístico; frágil e não avalia qualidade subjetiva.
  - **Model-based (LLM judge)**: avalia qualidade subjetiva; caro, não determinístico. Use pairwise comparison ("qual das duas é melhor?") em vez de nota isolada, e multi-judge consensus para reduzir variância. Ao construir o prompt do grader, peça para listar pontos positivos/negativos *antes* da nota — não peça nota seguida de justificativa (evita viés de ancoragem).
  - **Human**: mais caro e lento, mais preciso; use para validação final, auditoria e calibração dos outros dois.
- Evals são artefatos vivos: revise-os conforme o sistema evolui, e esteja atento à saturação (quando todos os modelos empatam, o eval parou de discriminar qualidade — hora de criar um novo).
- QA loop (agente cria → agente crítico encontra problemas → agente corrige → repete) é um padrão eficaz para código, documentos, apresentações e análises.
- Ao trocar de modelo (ex. Sonnet → Opus) mantenha os mesmos evals para validar a melhoria de forma objetiva, não por impressão.

## 6. Memória

> Fonte: [agents-that-remember.md](agents-that-remember.md)

- **Memory Store**: armazenamento persistente compartilhado entre sessões, exposto como sistema de arquivos (não banco vetorial) — Claude já sabe usar Bash/grep/leitura de arquivos, então acesso via filesystem é mais flexível que uma API dedicada. Pode ser Read/Write ou Read Only (bases de conhecimento aprovadas). Cada Memory Store aceita um prompt próprio para direcionar o que deve ser lembrado.
- Decisão de ler/escrever memória é agêntica — o modelo decide durante a sessão, não é um passo automático fixo.
- **Dreaming**: processo assíncrono, não destrutivo (opera em um clone, nunca sobrescreve direto) que consolida, deduplica, faz fact-checking, enriquece e reorganiza a memória acumulada, usando uma arquitetura multiagente (um subagente por sessão analisada + orquestrador). Gera um índice (`index.md`) para acelerar recuperação futura em vez de `grep` exaustivo. Cache de conteúdo chega a ~95% hit rate, reduzindo bastante o custo de rodar Dreaming.
- Execute Dreaming periodicamente, não a cada sessão; revise a memória enriquecida antes de promovê-la; mantenha Dreaming separado das sessões ativas.
- Casos de uso naturais: assistentes pessoais, copilotos corporativos, agentes de CRM/jurídico/financeiro, pesquisa contínua, acompanhamento de projeto — qualquer coisa que precise de continuidade entre sessões.

## 7. Confiabilidade e Auditabilidade de Workflows (DSLs)

> Fonte: [making-agentic-workflows-trustworthy-dsl.md](making-agentic-workflows-trustworthy-dsl.md)

- O mecanismo que produz uma resposta importa tanto quanto a resposta em si — dois sistemas com a mesma saída não merecem o mesmo nível de confiança se o processo por trás for diferente.
- Nem todo projeto precisa de uma DSL própria. Vale a pena quando confiança, rastreabilidade e auditabilidade multi-agente são requisitos centrais (ex.: pesquisa científica, domínios regulados).
- Se construir uma DSL: baseie-a numa linguagem que o modelo já conhece bem (ex. Python) e adicione só as primitivas do domínio; mantenha tipagem forte e sem mutação de estado (isso é o que viabiliza cache por hash de conteúdo); trate o "plano" como o próprio programa executável, não uma representação separada da execução — isso evita divergência entre o que foi planejado e o que rodou.
- Ao incorporar nova instrução do usuário, reinterprete o programa completo (não só o trecho novo) para evitar "drift"; o cache faz a maior parte do trabalho ser reaproveitado, então isso não fica caro.
- Isole credenciais dos agentes atrás de um Gateway — prompts maliciosos não devem conseguir acessar chaves/variáveis internas.
- Use Event Sourcing (eventos imutáveis) para viabilizar auditoria, reexecução e recuperação de sessão.
- A maior parte do esforço de construir esse tipo de sistema não está na linguagem em si, mas na engenharia ao redor: interrupção/retomada de sessão, segurança, infraestrutura e evals.

## 8. Gestão de Engenharia AI-Native

> Fonte: [running-ai-native-engineering-org.md](running-ai-native-engineering-org.md)

- O gargalo mudou: implementar código ficou barato, verificar/revisar/manter virou o novo gargalo. Isso obriga a repensar planejamento, ownership, code review e papéis de equipe — processos que faziam sentido quando escrever código era caro param de fazer sentido silenciosamente.
- "Código vence argumentos": em discussões técnicas, prefira gerar 2-3 protótipos/PRs reais e comparar a debater em abstrato — construir ficou barato, discutir continua caro.
- TDD e grandes refatorações voltam a ser viáveis: escrever o teste, confirmar que falha, pedir para o agente corrigir — o "imposto" de escrever teste antes praticamente desaparece.
- Priorize verificação automatizada "shift left" (quanto mais cedo um problema é pego, melhor) conforme a velocidade de produção de código aumenta.
- O código tende a substituir a documentação como fonte de verdade — mantenha specs, skills, regras e decisões de arquitetura o mais perto possível do repositório.
- Dê à equipe permissão explícita para eliminar processos antigos — processos acumulam e quase ninguém os remove por conta própria.
- Product Sense ganha peso: pratique dogfooding do próprio produto, itere continuamente, converse direto com clientes — métricas e dashboards sozinhos não substituem isso.
- Decisões que continuam exigindo julgamento humano, não automação: legal, segurança, limites de confiança, decisões de produto, UX/design.
- Exercício recorrente de auditoria: pegue o workflow mais caro da equipe e pergunte se ele ainda resolve o problema original, ou se Claude já poderia substituir parte dele.
