---
title: Ship Your First Managed Agent
description: Como construir e implantar um agente com o Claude Managed Agents, cobrindo a arquitetura Brain/Hands e os componentes Agent, Environment, Session, Events, Memory e Dreaming.
source: Code with Claude
topics:
  - managed-agents
  - agent-loop
  - architecture
  - environment
  - session
  - events
  - memory
  - dreaming
  - mcp
  - observability
---

# Claude Managed Agents — Ship Your First Managed Agent

## Visão Geral

O **Claude Managed Agents** é uma plataforma da Anthropic para construção de agentes de IA em produção utilizando uma infraestrutura totalmente gerenciada.

Seu objetivo é abstrair toda a complexidade operacional envolvida na execução de agentes, permitindo que desenvolvedores concentrem seus esforços na lógica de negócio, ferramentas e especialização do agente, enquanto a Anthropic gerencia aspectos como:

- Execução do Agent Loop
- Infraestrutura
- Escalabilidade
- Persistência
- Observabilidade
- Sandboxing
- Gerenciamento de contexto
- Compactação de contexto
- Caching
- Confiabilidade

Segundo a apresentação, equipes conseguem construir agentes **10 a 15 vezes mais rapidamente**, reduzindo significativamente o esforço necessário para colocar aplicações em produção.

---

# Evolução da Plataforma

## Messages API

A primeira forma de integração com Claude foi através da **Messages API**.

Ela fornecia acesso direto aos modelos, funcionando como uma API tradicional baseada em:

- Tokens de entrada
- Tokens de saída

Todo o restante precisava ser implementado pelo desenvolvedor.

Isso incluía:

- Agent Loop
- Gerenciamento de contexto
- Compactação
- Tool Calling
- Persistência
- Controle de execução

Na época, essa abordagem era suficiente porque os modelos eram menos capazes e executavam tarefas relativamente simples.

---

## Agent SDK

Posteriormente foi lançado o **Agent SDK**.

Seu objetivo era permitir executar programaticamente agentes como o Claude Code.

O SDK já oferecia um harness para execução, porém ainda deixava sob responsabilidade do desenvolvedor:

- Containers
- Hospedagem
- Escalabilidade
- Segurança
- Runtime
- Infraestrutura

Embora simplificasse a criação dos agentes, ainda era necessário manter toda a plataforma operacional.

---

## Claude Managed Agents

O Claude Managed Agents representa a evolução desse modelo.

Além do Agent SDK, ele fornece toda a infraestrutura gerenciada pela Anthropic.

Entre os componentes oferecidos estão:

- Harness gerenciado
- Sandboxing
- Runtime para ferramentas
- Observabilidade
- Persistência
- Escalabilidade
- Gerenciamento de sessões
- Infraestrutura pronta para produção

Dessa forma, o desenvolvedor passa a focar apenas em:

- Definição do agente
- Prompt
- Ferramentas
- Conhecimento do domínio
- Fluxo de trabalho

---

# Arquitetura

## Separação entre Brain e Hands

Uma das principais decisões arquiteturais apresentadas é a separação entre:

- **Brain**
- **Hands**

Essa divisão desacopla o raciocínio da execução.

## Brain

O Brain corresponde ao **Agent Loop**.

É responsável por:

- Planejamento
- Raciocínio
- Escolha das ferramentas
- Coordenação das ações

Sua execução acontece na infraestrutura gerenciada da Anthropic.

---

## Hands

As Hands representam o ambiente onde as ferramentas são executadas.

São responsáveis por:

- Executar comandos
- Acessar arquivos
- Utilizar ferramentas
- Interagir com APIs
- Operar sobre infraestrutura

Podem executar:

- Na infraestrutura da Anthropic
- Em infraestrutura própria (Bring Your Own Compute)

---

## Benefícios da Separação

Segundo a apresentação, essa arquitetura oferece vantagens importantes.

### Segurança

Como o Agent Loop fica separado do ambiente de execução:

- Credenciais permanecem isoladas
- É possível utilizar criptografia
- Reduz-se a exposição de informações sensíveis

---

### Redução de Latência

O container responsável pelas ferramentas não precisa estar disponível imediatamente para iniciar o Agent Loop.

Isso reduz significativamente o:

- Time To First Token (TTFT)

Foi citado durante a apresentação:

> Redução superior a **90% no P95 de TTFT**.

---

### Confiabilidade

Caso um ambiente falhe:

- Apenas o container é reiniciado
- O Agent Loop permanece ativo
- A sessão continua válida

---

# Componentes Principais

O Claude Managed Agents é composto por três recursos fundamentais.

## Agent

Representa a definição lógica do agente.

Contém:

- Modelo
- System Prompt
- Ferramentas
- Skills
- MCP Servers
- Capacidades

Pode ser entendido como o cérebro do agente.

---

## Environment

Representa o ambiente onde as ferramentas executam.

Pode conter:

- Sandboxing
- Sistema de arquivos
- Rede
- Containers
- Infraestrutura personalizada

Pode ser entendido como as mãos do agente.

---

## Session

Uma sessão conecta:

- Agent
- Environment

Além disso, é responsável por:

- Persistir estado
- Armazenar histórico
- Receber eventos
- Permitir retomada da execução

---

# Fluxo de Funcionamento

O fluxo apresentado durante o workshop é:

```text
Agent Definition
        │
        ▼
Environment
        │
        ▼
Session
        │
        ▼
Agent Loop
        │
        ▼
Tool Calls
        │
        ▼
Events
        │
        ▼
Streaming
        │
        ▼
Usuário
```

---

# Construção do Primeiro Agente

Durante o workshop foi desenvolvido um agente de **Site Reliability (SRE)** responsável por investigar incidentes.

## Passo 1 — Criar o Agent

O agente é definido através de:

- Modelo
- Prompt
- Ferramentas

Exemplo conceitual:

```python
Agent(
    model="Claude Opus 4.7",
    system_prompt=...,
    tools=[...]
)
```

O System Prompt utilizado define que o agente deve:

- Investigar incidentes
- Analisar logs
- Consultar métricas
- Localizar possíveis causas

---

## Passo 2 — Configurar o Environment

O ambiente define onde as ferramentas serão executadas.

Na demonstração:

- Infraestrutura Anthropic
- Rede liberada

Foi demonstrado que é possível restringir acessos através de allowlists.

---

## Passo 3 — Adicionar Recursos

Foram enviados arquivos para o agente utilizando a Files API.

Exemplos:

- Logs
- Métricas

A apresentação reforça que **Context Engineering** é um dos fatores mais importantes para construção de agentes eficientes.

Quanto maior o contexto disponível, melhores tendem a ser os resultados.

---

## Passo 4 — Criar a Session

A sessão conecta:

- Agent ID
- Environment ID
- Resources

A partir desse momento o agente passa a executar.

---

## Passo 5 — Streaming

Ao contrário da Messages API, o Claude Managed Agents trabalha com **Events**.

Os eventos incluem:

- Mensagens do usuário
- Chamadas de ferramentas
- Respostas do agente
- Alterações de estado

Esses eventos são transmitidos em tempo real para o usuário.

---

## Passo 6 — Ferramentas Locais

O workshop implementa três ferramentas locais:

- `get_metrics`
- `get_recent_deploys`
- `get_diff`

Essas ferramentas são chamadas automaticamente pelo agente durante a investigação.

---

# Modelo Baseado em Eventos

Uma das maiores diferenças em relação à Messages API é que o Managed Agents não trabalha apenas com requisição e resposta.

Em vez disso, utiliza um fluxo baseado em eventos.

Modelo tradicional:

```text
Request
↓

Response
```

Claude Managed Agents:

```text
Session
↓

Events
↓

Logs
↓

Streaming
```

Cada evento representa uma ação do agente.

Exemplos:

- Mensagem do usuário
- Tool Call
- Resposta do modelo
- Alteração de estado

---

# Persistência de Sessões

As sessões ficam armazenadas na infraestrutura da Anthropic.

Isso significa que:

- Atualizar a página não encerra a conversa
- Fechar o navegador não interrompe o Agent Loop
- Não é necessário implementar banco de dados

Também foi demonstrado que sessões podem ser removidas manualmente.

Segundo a apresentação, ao excluir uma sessão ela deixa de aparecer inclusive nos registros relacionados.

---

# Estados da Sessão

As sessões possuem estados.

Foram apresentados:

- Idle
- Running
- Rescheduling
- Terminated

Esses estados permitem:

- Retomada automática
- Reexecução
- Integração com Webhooks
- Maior confiabilidade

---

# Ferramentas e Contexto

O workshop reforça que o sucesso do agente depende da qualidade do contexto fornecido.

Exemplos:

- Logs
- Métricas
- Deploys
- Arquivos
- Runbooks
- Post-mortems

Foi sugerido que agentes de SRE podem utilizar runbooks para reproduzir procedimentos utilizados anteriormente por engenheiros humanos.

---

# Bring Your Own Compute

Foi apresentado o recurso **Bring Your Own Compute**.

Ele permite executar ferramentas na infraestrutura do próprio cliente.

Benefícios:

- Controle da infraestrutura
- Containers próprios
- Integração com sistemas existentes

---

# MCP

O workshop menciona suporte para:

- MCP Servers
- MCP Tunnels

Foi explicado que os MCP Tunnels permitem executar servidores MCP em ambientes privados.

> **Observação:** a transcrição não detalha a implementação desse recurso.

---

# Observabilidade

O Claude Managed Agents possui observabilidade integrada.

O console permite visualizar:

- Sessões
- Eventos
- Chamadas de ferramentas
- Logs
- Execução do agente

Essa funcionalidade facilita o acompanhamento completo da execução.

---

# Recursos Avançados

## Skills

Permitem adicionar capacidades específicas ao agente.

Exemplo:

- Executar Runbooks

---

## Sub Agents

Também chamados de Multi-Agent.

Permitem que um agente orquestrador crie agentes especializados.

Benefícios:

- Paralelismo
- Melhor gerenciamento de contexto
- Divisão de tarefas

---

## Memory

Permite que o agente memorize informações relevantes.

Exemplos:

- Preferências do usuário
- Correções
- Conhecimento acumulado

---

## Dreaming

O recurso Dreaming permite que o agente revise sua própria memória.

Segundo a apresentação, ele pode decidir:

- O que manter
- O que descartar
- O que será útil futuramente

> **Observação:** a implementação interna não foi detalhada.

---

## Outcomes

Permite definir um resultado esperado para o agente.

Em vez de apenas executar ferramentas, o agente passa a trabalhar para atingir um objetivo específico.

Ele decide autonomamente quais ferramentas utilizar.

---

## Vaults

Responsável pelo armazenamento seguro de credenciais.

Segundo a apresentação:

- As credenciais permanecem separadas do Agent Loop
- Existe criptografia
- O gerenciamento pode ocorrer por usuário e por sessão

O objetivo é eliminar a necessidade de implementar um sistema próprio de gerenciamento de segredos.

---

## Webhooks

Eventos externos podem iniciar ou retomar sessões.

Exemplos:

- Receber eventos
- Retomar execuções
- Alterar estados

---

## Políticas de Permissão

Também foi mencionado suporte para políticas detalhadas de permissões.

Entretanto, o funcionamento não foi aprofundado.

---

# Exemplo Demonstrado

Foi construída uma aplicação em Streamlit simulando um agente de resposta a incidentes.

Fluxo:

1. O usuário solicita a investigação.
2. O agente consulta métricas.
3. Analisa logs.
4. Verifica deploys recentes.
5. Identifica a causa provável.
6. Sugere ações corretivas.

Foi mencionado que, em um cenário real, o agente poderia evoluir para:

- Criar Pull Requests
- Corrigir código automaticamente
- Aplicar correções
- Resolver incidentes de forma autônoma

---

# Boas Práticas

- Definir claramente a persona do agente.
- Fornecer contexto rico.
- Disponibilizar ferramentas específicas do domínio.
- Restringir acessos de rede sempre que possível.
- Aproveitar a persistência de sessões.
- Utilizar observabilidade para acompanhar execuções.
- Separar lógica do agente da infraestrutura.
- Utilizar runbooks como fonte de conhecimento.

---

# Limitações

A apresentação não detalha:

- Estrutura completa das APIs
- Payloads
- Autenticação
- Custos
- Limites
- Funcionamento interno de Dreaming
- Implementação de Memory
- Funcionamento interno de Outcomes
- Funcionamento interno de Vaults

Esses tópicos apenas foram introduzidos.

---

# Observações

- O modelo conceitual central é composto por **Agent**, **Environment** e **Session**.
- O fluxo de execução é baseado em **Events**, substituindo o modelo clássico de Request/Response.
- A separação entre **Brain** e **Hands** é apresentada como uma das decisões arquiteturais mais importantes do Claude Managed Agents.
- O agente de Site Reliability utilizado durante o workshop serve apenas como exemplo; os mesmos conceitos podem ser aplicados a qualquer domínio.

---

# Referências

- Workshop **Ship Your First Managed Agent**
- Claude Managed Agents
- Anthropic

---

# Metadados

**Título sugerido do arquivo**

`ship-your-first-managed-agent.md`

**Caminho sugerido**

```text
docs/
└── claude-managed-agents/
    └── ship-your-first-managed-agent.md
```

**Principais tópicos**

- Claude Managed Agents
- Arquitetura
- Agent
- Environment
- Session
- Events
- Persistência
- Streaming
- Observabilidade
- Bring Your Own Compute
- MCP
- Memory
- Dreaming
- Outcomes
- Vaults

**Palavras-chave**

- Claude Managed Agents
- Anthropic
- Agent Loop
- Session
- Environment
- Events
- Observability
- Tool Calling
- MCP
- Dreaming
- Memory
- Vaults
- Outcomes
- Site Reliability
- Incident Response

**Dependências**

- `architecture.md`
- `sessions.md`
- `events.md`
- `tools.md`
- `memory.md`
- `dreaming.md`
- `vaults.md`
- `mcp.md`

**Nível de dificuldade**

**Intermediário**