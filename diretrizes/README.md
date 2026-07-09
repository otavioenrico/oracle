# Diretrizes

Resumos em Markdown de palestras e vídeo-aulas (principalmente "Code with Claude", da Anthropic) sobre Claude Code, Claude Managed Agents e engenharia de agentes de IA. Cada arquivo tem frontmatter com `title`, `description`, `source` e `topics`.

Comece por [`MESTRE.md`](MESTRE.md) — arquivo mestre que consolida por tema a diretriz de todos os materiais abaixo. Atualize-o (não os documentos originais) conforme novos materiais forem adicionados.

| Documento | Descrição | Tópicos |
|---|---|---|
| [how-anthropic-claude-code.md](how-anthropic-claude-code.md) | Práticas internas da Anthropic para desenvolver software com Claude Code: engenharia de prompts, especificação em HTML e verificação orientada a agentes. | claude-code, prompt-engineering, html-specs, verification, testing |
| [agents-that-remember.md](agents-that-remember.md) | Como construir agentes com memória persistente usando Memory Stores e Dreaming no Claude Managed Agents. | managed-agents, memory, dreaming, multi-agent, persistence |
| [evals-for-taste.md](evals-for-taste.md) | Como construir evals para agentes de IA, usando um agente gerador de apresentações como estudo de caso. | evals, evaluation, grading, prompt-engineering, optimization |
| [making-agentic-workflows-trustworthy-dsl.md](making-agentic-workflows-trustworthy-dsl.md) | Como a Elicit construiu uma DSL para tornar workflows agênticos auditáveis, verificáveis e reproduzíveis. | dsl, agentic-workflows, verification, reliability, planning |
| [ship-your-first-managed-agent.md](ship-your-first-managed-agent.md) | Como construir e implantar um agente com o Claude Managed Agents: arquitetura Brain/Hands, Agent, Environment, Session, Events, Memory, Dreaming. | managed-agents, architecture, environment, session, events |
| [tool-skill-or-subagent.md](tool-skill-or-subagent.md) | Metodologia para decompor agentes que cresceram demais: quando usar Tool, Skill ou Subagent no Claude Managed Agents, guiado por Evals. | agent-architecture, skills, tools, subagents, evals |
| [running-ai-native-engineering-org.md](running-ai-native-engineering-org.md) | Lições da equipe do Claude Code sobre liderar uma organização de engenharia AI-native. | ai-native, engineering-management, team-processes, code-review |
