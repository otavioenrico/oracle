---
title: Agents that Remember
description: Como construir agentes com memória persistente utilizando Memory Stores e Dreaming no Claude Managed Agents.
source: Code with Claude
topics:
  - managed-agents
  - memory
  - memory-store
  - dreaming
  - multi-agent
  - long-term-memory
  - persistence
---

# Agents that Remember

## Visão Geral

A maior limitação dos agentes atuais é simples:

> eles esquecem tudo ao final de cada sessão.

Esta palestra apresenta a solução desenvolvida pela Anthropic para esse problema através de dois novos recursos do **Claude Managed Agents**:

- **Memory Stores**
- **Dreaming**

Juntos eles permitem que agentes:

- lembrem informações entre sessões;
- organizem conhecimento ao longo do tempo;
- consolidem memórias automaticamente;
- melhorem continuamente sua base de conhecimento.

---

# O problema dos agentes atuais

Hoje, cada sessão é isolada.

```
Sessão A

↓

informações desaparecem

↓

Sessão B

↓

agente começa do zero
```

Isso impede diversos casos de uso reais.

Exemplos:

- assistentes pessoais;
- copilotos de engenharia;
- agentes de atendimento;
- agentes financeiros;
- pesquisa contínua;
- acompanhamento de projetos.

---

# Os novos conceitos

A arquitetura passa a possuir quatro elementos principais.

```
Environment

↓

Agent

↓

Session

↓

Memory Store
```

E posteriormente:

```
Dreaming
```

que melhora continuamente essa memória.

---

# Session

Uma sessão continua representando uma conversa isolada.

Ela é normalmente:

- temporária;
- independente;
- sem conhecimento do passado.

---

# Memory Store

O **Memory Store** é um armazenamento persistente compartilhado entre sessões.

Ele funciona como um sistema de arquivos acessível ao agente.

```
Sessão A

↓

Memory Store

↑

Sessão B

↑

Sessão C
```

Todas compartilham o mesmo conhecimento.

---

# Por que um File System?

Ao invés de utilizar apenas um banco vetorial ou uma API específica, a Anthropic optou por montar o Memory Store como um sistema de arquivos.

O motivo é simples.

Claude já sabe trabalhar extremamente bem com arquivos.

Ele pode utilizar ferramentas como:

- Bash
- grep
- leitura de arquivos
- pesquisa por diretórios
- organização hierárquica

Isso torna o acesso muito mais flexível.

---

# Como o agente utiliza a memória

Durante uma sessão:

```
Usuário envia informação

↓

Claude decide

↓

Ler memória?

↓

Escrever memória?

↓

Atualizar arquivos
```

A decisão é totalmente agentica.

---

# Demonstração

Na palestra é mostrado o comportamento padrão.

Sessão 1:

```
Usuário informa detalhes de uma palestra.
```

Sessão 2:

```
Pergunta:

"O que eu aprendi naquela palestra?"
```

Resposta:

```
Não tenho acesso a essa informação.
```

Porque as sessões são independentes.

---

# Criando um Memory Store

Um Memory Store possui apenas algumas propriedades principais.

- nome
- descrição
- identificador

Depois de criado ele pode ser anexado a qualquer sessão.

---

# Montando a memória na sessão

Ao criar uma sessão é possível informar:

```json
memory_store_id
```

Além disso existem parâmetros importantes.

---

## Prompt da memória

Cada Memory Store pode possuir um prompt específico.

Exemplo:

```
Lembre apenas informações sobre investimentos.
```

Ou:

```
Priorize decisões arquiteturais.
```

Esse prompt direciona o comportamento de leitura e escrita.

---

## Controle de acesso

O Memory Store pode ser montado em dois modos.

### Read / Write

Claude pode:

- ler
- escrever
- atualizar

---

### Read Only

Claude apenas consulta.

Não pode modificar a memória.

Isso é útil para bases de conhecimento aprovadas.

---

# Persistência

Após anexar um Memory Store:

Sessão 1:

```
Aprendi:

- Multi-Agent Orchestration
- Outcomes
- Memory
```

Claude grava automaticamente essas informações.

---

Sessão 2:

```
O que eu aprendi ontem?
```

Claude pesquisa na memória e responde corretamente.

Agora existe continuidade entre sessões.

---

# Organização da memória

O Memory Store pode conter diversos arquivos.

Exemplo:

```
sessions.md

notes.md

projects/

clients/

meetings/
```

Claude pode organizar diretórios livremente.

---

# Interface no Console

O Console permite:

- visualizar arquivos;
- editar manualmente;
- criar memórias;
- navegar pelos diretórios.

Isso facilita revisões humanas.

---

# Versionamento

Cada arquivo do Memory Store possui histórico.

Sempre que Claude modifica um arquivo:

```
Nova versão
```

é criada.

Isso facilita auditoria e recuperação.

---

# O novo problema

Agora os agentes lembram.

Mas surge outro desafio.

Com o tempo:

- memória cresce;
- arquivos duplicam;
- dados ficam antigos;
- organização piora.

Era necessário um mecanismo de manutenção.

---

# Dreaming

Dreaming é um processo assíncrono que melhora automaticamente a memória.

Ele executa em background.

```
Sessões

↓

Transcrições

↓

Dreaming

↓

Nova memória otimizada
```

---

# Objetivos do Dreaming

Dreaming realiza automaticamente:

- consolidação;
- deduplicação;
- fact checking;
- enriquecimento;
- reorganização;
- remoção de conteúdo obsoleto.

---

# Como funciona

Dreaming recebe duas entradas.

```
Memory Store

+

Lista de sessões
```

Depois produz:

```
Novo Memory Store
```

mais organizado.

---

# Processo não destrutivo

Dreaming nunca modifica diretamente a memória original.

Fluxo:

```
Memory Store Original

↓

Clone

↓

Dreaming trabalha

↓

Output Memory Store
```

Isso permite revisão antes da substituição.

---

# Multi-Agent Harness

Internamente Dreaming utiliza múltiplos agentes.

```
Orchestrator

↓

Subagent 1

↓

Sessão 1

↓

Subagent 2

↓

Sessão 2

↓

Subagent 3

↓

Sessão 3
```

Cada agente analisa uma transcrição.

O orquestrador consolida tudo.

---

# Por que múltiplos agentes?

A Anthropic queria que o processo fosse exaustivo.

Mesmo com:

- 20 sessões;
- 50 sessões;
- 100 sessões.

Cada conversa é analisada individualmente.

Isso reduz perda de informações importantes.

---

# Fact Checking

Durante Dreaming ocorre validação adicional.

Exemplos:

- datas;
- nomes;
- identificadores;
- referências;
- inconsistências.

A memória torna-se mais confiável.

---

# Enriquecimento

Dreaming não apenas resume.

Ele adiciona contexto.

Exemplo:

Antes:

```
Workshop sobre Managed Agents.
```

Depois:

```
Workshop sobre Managed Agents.

Dia 2.

Palestrante Kevin.

Principais temas:

- Memory
- Outcomes
- Multi-Agent
```

A memória fica muito mais útil.

---

# Indexação

Dreaming cria automaticamente um índice.

Exemplo:

```
index.md

↓

sessions

↓

event-logistics

↓

resources
```

Assim futuros agentes localizam rapidamente o conteúdo.

---

# Recuperação mais eficiente

Ao invés de pesquisar todo o sistema:

```
grep *
```

Claude consulta primeiro:

```
index.md
```

Depois acessa apenas os arquivos relevantes.

Isso reduz custo e melhora desempenho.

---

# Observabilidade

Dreaming é construído usando os próprios recursos do Managed Agents.

Isso significa que é possível observar:

- prompts;
- subagentes;
- execuções;
- tokens;
- progresso.

Tudo aparece no Console.

---

# Monitoramento

Durante a execução é possível acompanhar:

- status;
- consumo de tokens;
- progresso;
- sessões analisadas.

Tudo em tempo real.

---

# Controle de custos

Dreaming pode utilizar:

- Opus 4.7
- Sonnet

Dependendo da qualidade desejada.

Também é possível:

- limitar sessões;
- controlar prompts;
- reduzir custos.

---

# Cache

Apesar de consumir muitos tokens, Dreaming possui uma vantagem importante.

Grande parte do processamento é cacheada.

Segundo a palestra:

> aproximadamente **95% de cache hit rate**.

Isso reduz significativamente o custo efetivo.

---

# Customização

É possível orientar Dreaming.

Exemplo:

```
Organize arquivos por cliente.
```

Ou:

```
Priorize datas importantes.
```

Ou:

```
Mantenha somente decisões arquiteturais.
```

---

# Fluxo completo

```
Sessão

↓

Claude grava memória

↓

Memory Store

↓

Dreaming

↓

Memória enriquecida

↓

Novas sessões utilizam

↓

Agentes respondem melhor
```

---

# Ciclo contínuo

```
Sessões

↓

Memória

↓

Dreaming

↓

Melhor memória

↓

Novas sessões

↓

Mais conhecimento

↓

Dreaming novamente
```

A memória melhora continuamente.

---

# Camadas do sistema

A palestra propõe três camadas independentes.

## Session

Conversa isolada.

---

## Memory Store

Persistência entre sessões.

---

## Dreaming

Otimização contínua da memória.

---

# Casos de uso

Memory Stores permitem criar:

- assistentes pessoais;
- copilotos corporativos;
- agentes de CRM;
- agentes jurídicos;
- agentes financeiros;
- agentes médicos;
- pesquisa contínua;
- acompanhamento de projetos.

---

# Boas práticas

- Utilize Memory Stores compartilhados por usuário ou workspace.
- Defina prompts específicos para orientar o tipo de memória.
- Utilize Read Only quando desejar impedir modificações.
- Execute Dreaming periodicamente.
- Revise a memória enriquecida antes de promovê-la.
- Utilize índices para acelerar recuperação.
- Aproveite o versionamento dos arquivos.
- Mantenha Dreaming separado das sessões ativas.

---

# Arquitetura final

```text
User

↓

Agent

↓

Session

↓

Memory Store

↓

Dreaming

↓

Improved Memory Store

↓

Future Sessions
```

---

# Principais aprendizados

- Sessões isoladas limitam significativamente o potencial dos agentes.
- Memory Stores introduzem memória persistente compartilhada entre múltiplas sessões.
- O armazenamento é exposto como um sistema de arquivos, permitindo que Claude utilize ferramentas já conhecidas como Bash e grep.
- Cada sessão decide autonomamente quando ler ou escrever na memória.
- Dreaming utiliza uma arquitetura multiagente para reorganizar, enriquecer e validar a memória acumulada.
- O processo é não destrutivo: uma nova memória é criada e pode ser revisada antes de substituir a anterior.
- A combinação de Sessions + Memory Stores + Dreaming cria um ciclo contínuo de aprendizado, permitindo construir agentes capazes de lembrar, evoluir e melhorar suas respostas ao longo do tempo.