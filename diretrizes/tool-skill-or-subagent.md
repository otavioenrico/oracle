---
title: Tool, Skill ou Subagent? Decompondo um Agente que Superou seu Prompt
description: Metodologia para decompor agentes que cresceram organicamente e degradaram em desempenho, decidindo quando usar Tool, Skill ou Subagent no Claude Managed Agents, guiado por Evals.
source: Code with Claude
topics:
  - managed-agents
  - agent-architecture
  - skills
  - tools
  - subagents
  - progressive-disclosure
  - evals
  - mcp
  - refactoring
---

# Tool, Skill ou Subagent? Decompondo um Agente que Superou seu Prompt

## Visão Geral

Este workshop apresenta uma metodologia para evoluir agentes de IA que cresceram organicamente e passaram a apresentar degradação de desempenho devido ao aumento da complexidade.

O foco principal é demonstrar como decompor corretamente um agente utilizando os recursos oferecidos pelo Claude Managed Agents (CMA), respondendo principalmente às seguintes perguntas arquiteturais:

- Quando utilizar uma **Tool**?
- Quando utilizar uma **Skill**?
- Quando utilizar um **Subagent**?

Ao longo do workshop, um agente legado é analisado, refatorado e migrado da Messages API para o Claude Managed Agents, utilizando uma abordagem iterativa baseada em avaliações (Evals).

---

# Problema

Um padrão bastante comum observado em aplicações reais é o crescimento gradual de um agente.

Inicialmente, o agente resolve um problema específico.

Com o tempo, novos requisitos de negócio são adicionados:

- novas funcionalidades;
- novas ferramentas;
- novos prompts;
- novos subagentes;
- novas regras.

Como consequência:

- o System Prompt cresce continuamente;
- o número de ferramentas aumenta;
- surgem conflitos entre instruções;
- aumenta o consumo de contexto;
- a qualidade do agente começa a diminuir.

Esse fenômeno não é considerado um problema do modelo, mas sim da arquitetura do agente.

---

# Exemplo Utilizado

Durante o workshop é utilizado um agente chamado **StockPilot**.

O StockPilot é um agente de gerenciamento de estoque responsável por:

- monitorar níveis de estoque;
- prever demanda;
- selecionar fornecedores;
- gerar pedidos de compra;
- produzir relatórios semanais.

Nenhuma dessas tarefas é particularmente complexa isoladamente.

O problema está na forma como essas capacidades foram adicionadas ao longo do tempo.

---

# Arquitetura Inicial

O agente original possui:

- um único orquestrador;
- aproximadamente 400 linhas de System Prompt;
- 12 ferramentas;
- 3 subagentes encapsulados como ferramentas.

A arquitetura pode ser representada como:

```text
StockPilot Orchestrator

├── System Prompt (~400 linhas)

├── 12 Tools
│
├── Tool → Forecast Subagent
├── Tool → Report Subagent
└── Tool → Supplier Subagent
```

Essa arquitetura começou a apresentar regressões conforme novas funcionalidades foram incorporadas.

---

# Avaliação Contínua (Evals)

O workshop utiliza uma suíte de **12 avaliações** para medir continuamente o desempenho do agente.

Essas avaliações são divididas em dois grupos.

## Regression Tasks

Representam tarefas reais de uma única interação.

Exemplos:

- consulta de estoque;
- previsão;
- criação de pedidos.

Essas avaliações verificam se o agente produz a resposta correta.

---

## Failure Mode Tasks

Representam cenários mais complexos.

Características:

- múltiplos turnos;
- múltiplas ferramentas;
- raciocínio composto.

Seu objetivo é encontrar falhas arquiteturais.

---

# Tipos de Avaliação

São utilizados dois tipos de métricas.

## Determinísticas

Exemplos:

- quantidade de tokens;
- latência;
- tempo de execução;
- número de chamadas de ferramentas.

---

## Não Determinísticas

Utilizam **LLM as Judge** para avaliar:

- qualidade da resposta;
- personalidade;
- estilo;
- aderência às instruções.

---

# Principais Problemas Encontrados

## Caminhos Ineficientes

Em alguns cenários o agente chega à resposta correta.

Entretanto, percorre um caminho muito maior do que o necessário.

Isso aumenta:

- latência;
- custo;
- consumo de contexto.

---

## Comunicação entre Subagentes

Outro problema identificado ocorre na comunicação entre:

- Orchestrator
- Subagents

Embora o subagente resolva corretamente seu trabalho, ocorre perda de informação durante a comunicação.

Esse é apontado como um dos problemas mais comuns em arquiteturas com muitos subagentes.

---

## Conflitos no System Prompt

O workshop mostra um exemplo onde duas políticas diferentes são adicionadas em partes distintas do prompt.

As regras acabam entrando em conflito.

O modelo passa a utilizar instruções inconsistentes.

Importante:

> A apresentação enfatiza que isso não é um problema do modelo, mas sim do contexto fornecido.

---

# Objetivo da Refatoração

O processo seguido durante o workshop consiste em:

1. executar os Evals;
2. identificar falhas;
3. modificar a arquitetura;
4. executar novamente os Evals;
5. repetir continuamente.

Esse processo é chamado internamente de **Hill Climbing**.

---

# Migração para Claude Managed Agents

O agente inicial foi construído diretamente sobre a **Messages API**.

Durante o workshop ele é migrado para o **Claude Managed Agents**.

Segundo a apresentação, essa migração permite delegar à Anthropic responsabilidades como:

- infraestrutura;
- escalabilidade;
- segurança;
- gerenciamento de sessões;
- persistência;
- sandbox.

Isso permite que o desenvolvedor concentre seus esforços exclusivamente na arquitetura do agente.

---

# Processo de Modernização

O workshop realiza três grandes mudanças arquiteturais.

## 1. Simplificação do System Prompt

O primeiro passo consiste em reduzir drasticamente o tamanho do System Prompt.

Antes:

- aproximadamente 400 linhas.

Depois:

- aproximadamente 15 linhas.

O restante do conhecimento é movido para **Skills**.

---

# Skills

## Definição

Skills são blocos reutilizáveis de conhecimento que Claude pode carregar dinamicamente quando necessário.

Ao contrário do System Prompt, as Skills não permanecem permanentemente no contexto.

Claude decide quando utilizá-las.

---

## Progressive Disclosure

A apresentação recomenda utilizar Skills para implementar **Progressive Disclosure**.

Ou seja:

O agente recebe apenas as informações necessárias para resolver a tarefa atual.

Isso reduz:

- consumo de contexto;
- conflitos entre instruções;
- complexidade do prompt.

---

## Quando utilizar Skills

Segundo o workshop:

Use Skills para informações que Claude precisa **algumas vezes**, mas não em todas as tarefas.

Exemplos:

- políticas específicas;
- regras de previsão;
- procedimentos internos;
- documentação;
- guias de operação.

---

## Quando utilizar o System Prompt

O System Prompt deve conter apenas informações fundamentais.

Ou seja:

Aquilo que Claude precisa conhecer independentemente da tarefa.

---

# Ferramentas (Tools)

Após revisar o prompt, o workshop passa a revisar as ferramentas.

O agente original possuía 12 ferramentas.

Grande parte delas foi removida.

---

# Primitivas Humanas

Uma das principais recomendações do workshop é utilizar inicialmente as mesmas capacidades disponíveis para um ser humano.

Exemplos:

- navegação em arquivos;
- execução de código;
- busca na web;
- lista de tarefas.

Essas capacidades já existem no Claude Code.

Segundo a apresentação, elas devem ser a primeira escolha.

---

# Execução de Código

O workshop enfatiza fortemente o uso de execução de código.

Exemplo apresentado:

Em vez de inserir um arquivo CSV inteiro no contexto:

```text
CSV
↓

Contexto do modelo
↓

Raciocínio
```

utiliza-se:

```text
CSV

↓

Python

↓

Resultado

↓

Claude
```

Benefícios:

- menos tokens;
- menor custo;
- melhor desempenho;
- melhor escalabilidade.

---

# Ferramentas Customizadas

Somente após utilizar as primitivas básicas recomenda-se adicionar ferramentas específicas.

Exemplos:

- integração com ERP;
- sistemas internos;
- APIs específicas.

---

# MCP

O workshop recomenda utilizar MCP apenas quando existir necessidade real de compartilhamento.

A ordem sugerida é:

1. Primitivas do Claude Code
2. Ferramentas locais
3. MCP

Segundo a apresentação, muitos projetos adotam MCP cedo demais.

Isso pode causar:

- sobreposição de servidores;
- aumento do contexto;
- maior complexidade.

---

# Subagents

O workshop também revisa a utilização de Subagents.

---

## Quando utilizar Subagents

São apresentados dois casos principais.

### Paralelização

Quando vários agentes podem trabalhar simultaneamente.

Exemplos:

- pesquisa profunda;
- exploração de código;
- busca na web.

---

### Segunda Opinião

Quando se deseja um novo contexto.

Exemplos:

- revisão de código;
- revisão de previsões;
- auditorias.

---

## Quando NÃO utilizar Subagents

Muitas funcionalidades anteriormente implementadas como subagentes foram removidas.

Segundo a apresentação, modelos mais recentes conseguem resolver muitos desses problemas utilizando apenas um agente principal.

---

# Callable Agents

Em vez de encapsular Subagents como Tools, o Claude Managed Agents oferece suporte nativo através de **Callable Agents**.

Benefícios:

- melhor observabilidade;
- melhor rastreamento;
- logs unificados;
- métricas por agente.

---

# Nova Arquitetura

Após todas as modificações, o agente passa a possuir:

- Claude Managed Agents;
- System Prompt com apenas 15 linhas;
- Skills;
- três ferramentas principais;
- um único Subagent especializado para previsão.

```text
Claude Managed Agent

├── System Prompt (~15 linhas)

├── Skills

├── Bash
├── Read
├── Write

└── Forecast Subagent
```

---

# Resultados Obtidos

Após a refatoração foram observadas melhorias em:

- qualidade das respostas;
- redução do consumo de tokens;
- redução de custos;
- menor latência;
- arquitetura mais simples.

O score dos Evals evoluiu aproximadamente de:

- **83% → 92%**

Também foi apresentada uma redução significativa no consumo de tokens ao substituir diversas ferramentas por execução de código.

---

# Fluxo de Trabalho Recomendado

```text
Construir agente

↓

Executar Evals

↓

Identificar problemas

↓

Refatorar arquitetura

↓

Executar novamente

↓

Comparar resultados

↓

Repetir continuamente
```

---

# Boas Práticas

- Comece sempre com um único Agent Loop.
- Utilize primeiro as primitivas padrão do Claude Code.
- Mantenha o System Prompt mínimo.
- Utilize Skills para conhecimento especializado.
- Adicione ferramentas somente quando necessário.
- Utilize MCP apenas quando houver necessidade de compartilhamento entre clientes ou agentes.
- Utilize Subagents apenas quando houver necessidade real de paralelização ou isolamento de contexto.
- Execute Evals continuamente.
- Utilize Hill Climbing para evolução incremental.

---

# Limitações

A apresentação não detalha:

- implementação interna das Skills;
- protocolo dos Callable Agents;
- APIs do Claude Managed Agents;
- implementação dos Evals;
- formato dos arquivos utilizados no workshop.

---

# Observações

- A principal mensagem do workshop é que muitos problemas atribuídos ao modelo são, na realidade, problemas de arquitetura do agente.
- O conceito de **Progressive Disclosure** aparece como uma recomendação central para gerenciamento de contexto.
- O workshop incentiva utilizar as capacidades nativas do Claude Code antes de construir soluções específicas.
- Não foram identificados conflitos com os documentos anteriores da base de conhecimento.

---

# Referências

- Workshop **Tool, Skill, or Subagent? Decomposing an Agent that Outgrew its Prompt**
- Code with Claude London 2026

---

# Metadados

**Título sugerido do arquivo**

`tool-skill-or-subagent.md`

**Caminho sugerido**

```text
docs/
└── claude-managed-agents/
    └── architecture/
        └── tool-skill-or-subagent.md
```

**Principais tópicos**

- Decomposição de agentes
- Skills
- Tools
- Subagents
- Progressive Disclosure
- Callable Agents
- Claude Managed Agents
- Evals
- Hill Climbing
- MCP
- Arquitetura de agentes

**Palavras-chave**

- Claude Managed Agents
- Skills
- Tools
- Subagents
- Progressive Disclosure
- Callable Agents
- MCP
- Context Engineering
- Evals
- Hill Climbing
- Agent Architecture

**Dependências**

- `ship-your-first-managed-agent.md`
- `skills.md`
- `subagents.md`
- `tools.md`
- `evals.md`
- `mcp.md`
- `architecture.md`

**Nível de dificuldade**

**Avançado**