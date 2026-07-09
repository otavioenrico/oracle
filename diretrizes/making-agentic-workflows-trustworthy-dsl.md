---
title: Making Agentic Workflows Trustworthy and Verifiable with a Custom DSL
description: Como a Elicit construiu uma DSL para tornar workflows agenticos auditáveis, verificáveis e reproduzíveis.
source: Code with Claude
topics:
  - dsl
  - agentic-workflows
  - verification
  - reliability
  - elicit
  - research-agents
  - software-architecture
  - planning
---

# Making Agentic Workflows Trustworthy and Verifiable with a Custom DSL

## Visão Geral

A Elicit construiu um agente de pesquisa científica com um objetivo muito específico:

> produzir resultados em que usuários realmente possam confiar.

A principal conclusão apresentada na palestra é simples:

> **não basta avaliar apenas o resultado final de um agente. O processo que levou ao resultado é igualmente importante.**

Para isso, a Elicit criou uma linguagem própria chamada **AshPL**, uma DSL (*Domain Specific Language*) utilizada para representar, executar e verificar todo o plano de trabalho dos agentes.

---

# O mecanismo importa

James inicia a palestra com uma pergunta.

Imagine dois sistemas que produzem exatamente a mesma resposta.

Você confiaria igualmente nos dois?

A resposta é:

> depende de como essa resposta foi produzida.

Por exemplo:

Sistema A:

- usa um modelo antigo;
- faz apenas uma inferência;
- não utiliza ferramentas.

Sistema B:

- utiliza o modelo mais recente;
- executa múltiplas buscas;
- utiliza ferramentas;
- realiza críticas;
- faz redrafts;
- valida resultados.

Mesmo que ambos retornem exatamente a mesma resposta, a confiança depositada neles é diferente.

O mecanismo importa.

---

# Não existe um mecanismo universal

Segundo James, não existe uma arquitetura única para agentes.

A escolha depende de diversos fatores:

- domínio;
- usuários;
- velocidade;
- custo;
- nível de rigor esperado.

Existe sempre um trade-off.

```
Velocidade
──────────────►

Rigor
◄──────────────
```

Alguns produtos priorizam rapidez.

A Elicit prioriza confiança.

---

# Objetivos da arquitetura

Durante o desenvolvimento do Research Agent, três propriedades foram consideradas essenciais.

## 1. Processo legível

O processo precisa ser compreensível.

Não apenas para humanos.

Também para outros agentes.

Isso permite:

- auditoria;
- revisão;
- crítica automática;
- validação.

---

## 2. Iteração sem perda de fidelidade

Quando usuários refinam continuamente uma pesquisa, é comum ocorrer "drift".

Por exemplo:

```
Primeira pergunta

↓

Nova instrução

↓

Mais refinamentos

↓

O agente perde o objetivo inicial.
```

A arquitetura precisava impedir esse problema.

---

## 3. Execução fiel

Ter um plano não basta.

O sistema precisa garantir que exatamente aquele plano seja executado.

Sem atalhos.

Sem improvisações.

---

# Por que uma DSL?

Esses requisitos levaram naturalmente à criação de uma linguagem específica.

A DSL recebeu o nome:

**AshPL**

Ela representa explicitamente cada passo que o agente executará.

O plano deixa de ser apenas texto.

Ele passa a ser um programa executável.

---

# Características do AshPL

A linguagem possui algumas propriedades importantes.

- baseada em Python;
- fortemente tipada;
- funcional;
- reativa;
- Turing incompleta;
- sem loops;
- sem recursão;
- sem mutação de estado.

Essas restrições facilitam verificação, reexecução e cache.

---

# Por que baseada em Python?

Os modelos já conhecem Python muito bem.

Ao criar uma DSL parecida com Python:

- o modelo já entende a sintaxe;
- aprende rapidamente as extensões;
- produz código mais consistente.

Segundo James, isso reduziu bastante o esforço.

---

# Não é apenas Python

AshPL remove partes pouco úteis do Python e adiciona primitivas específicas do domínio científico.

Exemplos:

- busca de artigos científicos;
- recuperação de estudos clínicos;
- enriquecimento de documentos;
- filtros;
- curadoria;
- joins;
- extração de informações.

Ou seja:

é uma linguagem especializada em pesquisa científica.

---

# Exemplo de programa

Um workflow típico pode ser:

```
Buscar artigos

↓

Buscar páginas web

↓

Unir resultados

↓

Enriquecer documentos

↓

Filtrar

↓

Gerar tabela
```

Todo esse fluxo é descrito em AshPL.

---

# O programa é o plano

Uma diferença importante:

AshPL não representa apenas o planejamento.

Ele é literalmente o código executado.

Ou seja:

```
Plano

=

Programa

=

Execução
```

Isso elimina diferenças entre planejamento e implementação.

---

# Ciclo de execução

O funcionamento do sistema é iterativo.

```
LLM escreve AshPL

↓

Interpretador executa

↓

Resultados

↓

LLM reescreve AshPL

↓

Nova execução
```

Esse ciclo ocorre continuamente.

---

# Tratamento de erros

Se houver um erro simples:

- sintaxe;
- tipos;
- referência inválida.

O interpretador detecta imediatamente.

O programa retorna ao modelo.

O modelo apenas corrige aquele trecho.

Isso torna o processo muito barato.

---

# Arquitetura geral

A arquitetura possui alguns componentes principais.

```
Usuário

↓

Interface Web

↓

Event Log

↓

Python Service

↓

Sandbox

↓

Curator

↓

AshPL
```

Cada componente possui responsabilidades bem definidas.

---

# Curator

O Curator é responsável por escrever o programa AshPL.

Ele transforma pedidos em workflows executáveis.

---

# Python Service

O serviço Python interpreta o AshPL.

Ele:

- faz parsing;
- valida sintaxe;
- verifica tipos;
- executa o programa.

---

# Sandbox

A Sandbox executa o workflow de forma isolada.

Ela também mantém o histórico das versões do programa.

---

# Wrapper

Existe uma camada chamada Wrapper.

Ela abstrai o mecanismo responsável pela geração do AshPL.

Isso permite trocar facilmente:

- modelos;
- harnesses;
- SDKs.

Segundo James, atualmente a combinação preferida é:

- Anthropic
- Pi

---

# Gateway

Todo acesso aos modelos passa por um Gateway.

Objetivo:

isolar credenciais.

Assim, prompts maliciosos não conseguem acessar variáveis internas ou chaves de API.

---

# Event Sourcing

Toda comunicação utiliza Event Sourcing.

Cada ação gera eventos imutáveis.

Isso facilita:

- auditoria;
- reexecução;
- sincronização distribuída;
- recuperação de sessões.

---

# Processo de compilação

Quando um programa AshPL chega ao interpretador:

```
Parsing

↓

Validação

↓

Type Checking

↓

AST

↓

Interpretação
```

Somente após passar por todas essas etapas o programa é executado.

---

# AST

Depois do parsing, o sistema produz uma árvore sintática (AST).

O interpretador percorre essa árvore utilizando código Python convencional.

---

# Linguagem pura

Como AshPL é funcional:

- não existe mutação;
- funções possuem resultados determinísticos;
- expressões são reutilizáveis.

Isso permite um recurso extremamente importante.

---

# Cache baseado em conteúdo

Cada expressão recebe um hash.

Se ela já foi executada anteriormente:

```
Hash encontrado

↓

Resultado recuperado

↓

Nenhuma reexecução
```

Isso reduz drasticamente o custo.

---

# Reexecução completa

Sempre que o usuário adiciona uma nova instrução:

o sistema não executa apenas o trecho novo.

Ele reinterpreta o programa inteiro.

```
Programa inteiro

↓

Interpretação

↓

Cache reutiliza tudo que não mudou
```

Assim, evita-se drift.

---

# Por que isso funciona?

Sem cache, reexecutar tudo seria extremamente lento.

Mas como quase todas as expressões já possuem hash:

a maior parte do programa é recuperada instantaneamente.

---

# Benefício

Essa estratégia oferece uma propriedade importante.

Cada nova versão do workflow é consistente.

Não existem "remendos" locais.

Sempre existe apenas um programa completo.

---

# Demonstração

James apresenta um estudo sobre organizações que desenvolvem Foundation Models para Biologia.

A primeira consulta é:

```
Mapear empresas e instituições investindo em foundation models para biologia.
```

---

# Refinamento

Antes de iniciar a pesquisa, o agente faz perguntas.

Por exemplo:

Você deseja:

- visão ampla;
- apenas empresas;
- apenas universidades;
- foco em um modelo específico.

Isso reduz ambiguidades.

---

# Workflow gerado

O AshPL executa etapas como:

- buscas acadêmicas;
- buscas web;
- recuperação de textos completos;
- enriquecimento;
- filtragem;
- classificação.

Tudo explicitamente representado.

---

# Artefatos

O resultado final é uma tabela estruturada.

Cada linha representa uma organização.

Exemplo:

- DeepMind
- Meta
- Microsoft Research
- Stanford
- Howard Hughes Medical Institute

Com diversos atributos.

---

# Transparência

Cada tabela possui o programa AshPL responsável por sua geração.

O usuário pode inspecionar exatamente:

- buscas realizadas;
- filtros aplicados;
- joins;
- enriquecimentos.

Nada fica oculto.

---

# Grafo de execução

Além do código, o sistema gera automaticamente um grafo.

```
Search

↓

Enrichment

↓

Filtering

↓

Join

↓

Artifact
```

Esse grafo é derivado diretamente do programa.

Não é uma representação ilustrativa.

---

# Iteração contínua

Após gerar a primeira tabela, James adiciona novas perguntas.

Por exemplo:

- estratégias open source;
- estratégias comerciais;
- órgãos reguladores.

Cada nova solicitação apenas expande o programa existente.

---

# Crescimento do programa

Inicialmente:

```
~100 linhas
```

Após várias iterações:

```
~1000 linhas
```

Mesmo assim:

todo o programa continua consistente.

---

# Reutilização

Como quase todas as buscas anteriores permanecem iguais:

o cache reutiliza praticamente todo o processamento.

Apenas os novos trechos são realmente executados.

---

# Evitando drift

Essa foi uma das principais motivações da arquitetura.

Ao reinterpretar sempre o programa completo:

o agente mantém coerência com todo o histórico da pesquisa.

---

# Quando usar uma DSL?

James deixa claro:

> Nem todo projeto precisa de uma DSL.

Ela faz sentido quando:

- confiança é essencial;
- rastreabilidade é obrigatória;
- workflows precisam ser auditáveis;
- múltiplos agentes revisam o processo.

---

# Recomendações

Caso escolha construir uma DSL, ele recomenda:

- baseá-la em uma linguagem conhecida;
- adicionar primitivas específicas do domínio;
- manter tipagem forte;
- investir em cache;
- utilizar Event Sourcing;
- separar credenciais;
- construir boas avaliações (evals);
- permitir troca de modelos e harnesses.

---

# Desafios encontrados

Segundo James, a DSL em si representou uma pequena parte do trabalho.

A maior parte do esforço foi em engenharia.

Especialmente:

- interrupções;
- retomada de sessões;
- segurança;
- gerenciamento de mensagens;
- infraestrutura;
- avaliações.

---

# Filosofia

A principal mensagem da palestra é:

> confiança não vem apenas da resposta.

Ela vem do caminho percorrido para chegar até ela.

---

# Principais aprendizados

- O mecanismo utilizado por um agente é tão importante quanto sua resposta final.
- DSLs podem tornar workflows completamente auditáveis e verificáveis.
- AshPL representa simultaneamente o plano e sua execução.
- Linguagens puras permitem cache extremamente eficiente.
- Reexecutar todo o programa evita drift e melhora consistência.
- Event Sourcing facilita auditoria e recuperação de sessões.
- Transparência aumenta significativamente a confiança do usuário.
- DSLs não são uma solução universal, mas podem ser extremamente valiosas em domínios onde rigor, rastreabilidade e verificabilidade são requisitos centrais.