---
title: Evals for Taste: Hill-climbing a Slide Generation Agent
description: Como construir avaliações (evals) para agentes de IA utilizando um agente gerador de apresentações como estudo de caso.
source: Code with Claude
topics:
  - evals
  - evaluation
  - grading
  - agents
  - managed-agents
  - prompt-engineering
  - optimization
---

# Evals for Taste: Hill-climbing a Slide Generation Agent

## Visão Geral

Esta apresentação demonstra uma metodologia prática para desenvolver **evals orientados à qualidade ("taste")**, utilizando um agente gerador de apresentações como exemplo.

Ao invés de tratar avaliações apenas como benchmarks de modelos, a proposta é utilizá-las como uma ferramenta de engenharia para:

- medir qualidade;
- detectar regressões;
- orientar melhorias;
- comparar modelos;
- otimizar prompts;
- validar arquiteturas de agentes.

A ideia central é que **não existe melhoria sistemática sem uma forma sistemática de medir qualidade**.

---

# O que são Evals?

Evals são testes sistemáticos utilizados para medir o desempenho de um sistema de IA em um domínio específico.

Seu objetivo é responder perguntas como:

- O agente produz o resultado esperado?
- A qualidade está aumentando ou diminuindo?
- Uma alteração realmente melhorou o sistema?
- Um novo modelo é melhor para este caso de uso?

Sem evals, melhorias passam a ser baseadas apenas em percepção subjetiva ("vibes").

---

# O papel dos Evals

Os evals funcionam como uma ponte entre:

```
"Parece funcionar"
```

e

```
"Sabemos que funciona."
```

Eles transformam impressões subjetivas em métricas acionáveis.

---

# Benchmarks públicos x Evals do produto

Benchmarks conhecidos como:

- SWE Bench
- Terminal Bench
- ToolBench
- BrowseBench
- ARC AGI

medem capacidades gerais dos modelos.

Entretanto, eles raramente representam o comportamento específico necessário para uma aplicação real.

Por isso, Anthropic recomenda:

> Sempre construir evals específicos para o seu produto.

---

# O problema de desenvolver sem Evals

Sem avaliações automatizadas, o desenvolvimento normalmente segue este fluxo:

```
Usuário reclama
        ↓
Investigação manual
        ↓
Alterar prompt
        ↓
Esperar novas reclamações
```

Esse processo possui diversos problemas:

- totalmente reativo;
- difícil identificar regressões;
- alterações podem quebrar funcionalidades antigas;
- impossível validar melhorias.

---

# Desenvolvimento guiado por Evals

Com evals, o fluxo muda para:

```
Criar agente
      ↓

Executar evals
      ↓

Identificar falhas
      ↓

Modificar agente
      ↓

Executar evals novamente
      ↓

Comparar resultados
```

Esse processo torna a evolução incremental e mensurável.

---

# O ciclo de Hill Climbing

O vídeo utiliza um processo semelhante ao algoritmo de otimização conhecido como **Hill Climbing**.

```
Executar agente

↓

Medir

↓

Encontrar falhas

↓

Modificar agente

↓

Executar novamente
```

Cada iteração deve produzir uma melhoria mensurável.

---

# O exemplo: agente gerador de slides

O agente recebe um tema e produz automaticamente uma apresentação PowerPoint.

A partir desse agente são construídos diversos evals para medir a qualidade do resultado.

---

# O que medir?

A palestra mostra que a primeira pergunta nunca deve ser:

> Como construir um eval?

Mas sim:

> O que realmente importa medir?

No caso do gerador de slides, foram utilizados critérios como:

- número correto de slides;
- quantidade de imagens;
- excesso de texto;
- fontes muito pequenas;
- slides poluídos;
- quantidade de emojis;
- qualidade do layout;
- contraste de cores;
- legibilidade.

Cada aplicação possui seus próprios critérios.

---

# Tipos de Graders

Toda avaliação utiliza um **Grader**, responsável por julgar a saída produzida.

São apresentados três tipos principais.

---

## 1. Code-based Graders

Funcionam como testes determinísticos.

Exemplos:

- contar slides;
- contar emojis;
- validar chamadas de ferramentas;
- verificar arquivos gerados;
- regex;
- string matching.

### Vantagens

- rápidos;
- baratos;
- determinísticos;
- reproduzíveis.

### Limitações

- frágeis;
- pouco flexíveis;
- incapazes de avaliar qualidade subjetiva.

---

## 2. Model-based Graders

Utilizam outro LLM para avaliar o resultado.

Exemplos:

- qualidade do texto;
- qualidade visual;
- coerência;
- clareza;
- legibilidade.

Podem utilizar rubricas detalhadas para orientar a avaliação.

---

### Pairwise Comparison

Uma técnica destacada é comparar duas respostas.

Ao invés de perguntar:

> Esta saída é boa?

Pergunta-se:

> Qual destas duas saídas é melhor?

Esse formato costuma gerar avaliações mais consistentes.

---

### Multi-Judge Consensus

Como modelos são não determinísticos, é possível utilizar múltiplos avaliadores.

```
Judge 1

Judge 2

Judge 3

↓

Maioria vence
```

Isso reduz variabilidade.

---

### Limitações

Model-based graders:

- custam mais;
- são não determinísticos;
- exigem calibração constante.

---

## 3. Human Graders

Especialistas humanos revisam os resultados.

São:

- mais caros;
- mais lentos;
- mais precisos.

São indicados para:

- validações finais;
- auditorias;
- spot checks;
- calibração dos demais graders.

---

# Escolhendo bons Evals

Um princípio importante apresentado é:

> Nunca crie um eval cuja informação não gere uma ação.

Cada métrica deve responder:

- O que estou medindo?
- O que farei se piorar?
- Como isso melhora meu agente?

Caso contrário, o eval não agrega valor.

---

# Evals evoluem junto com o sistema

Um erro comum é tratar evals como permanentes.

Na prática:

- modelos mudam;
- agentes mudam;
- requisitos mudam;
- qualidade esperada muda.

Por isso:

> Evals são artefatos vivos.

Eles também precisam ser revisados continuamente.

---

# Saturação de Evals

Com o tempo, um eval pode deixar de fornecer informações úteis.

Isso acontece quando:

- todos os modelos atingem pontuações semelhantes;
- o critério deixa de diferenciar qualidade;
- o sistema já domina completamente aquele aspecto.

Nesse momento é necessário criar novos evals.

---

# Melhorando o agente através dos Evals

Durante a demonstração, diversas melhorias são realizadas.

Exemplos:

- regras tipográficas;
- tamanho mínimo das fontes;
- redução de texto;
- remoção de emojis;
- layouts mais limpos;
- maior consistência visual.

Cada alteração é motivada pelos resultados dos evals anteriores.

---

# Adicionando novos requisitos

Posteriormente surge um novo requisito:

> Toda apresentação deve conter diagramas.

Ao invés de alterar os evals, o agente é modificado.

Depois:

1. executa novamente;
2. mede novamente;
3. compara novamente.

O ciclo permanece o mesmo.

---

# QA Loop

Uma técnica considerada extremamente eficaz é adicionar um agente crítico.

O fluxo torna-se:

```
Agente cria

↓

Agente crítico encontra problemas

↓

Agente corrige

↓

Nova revisão

↓

Correção

↓

Revisão
```

Esse ciclo continua até que a qualidade atinja o nível esperado.

O palestrante afirma que esse padrão funciona muito bem para:

- código;
- documentos;
- apresentações;
- análises.

---

# Construindo bons Model Graders

Uma recomendação importante é:

Não pedir imediatamente uma nota.

Ruim:

```
Dê uma nota de 0 a 5.

Depois explique.
```

Isso força o modelo a justificar uma decisão já tomada.

Melhor:

```
Liste:

- pontos positivos
- pontos negativos
- problemas encontrados

Depois atribua uma nota.
```

Primeiro ocorre o raciocínio.

Depois vem a pontuação.

Isso reduz viés de ancoragem.

---

# Comparando modelos

Após diversas melhorias no prompt utilizando Sonnet, a demonstração substitui apenas o modelo por Opus.

Resultado:

- melhor organização;
- menos emojis;
- melhor legibilidade;
- menos fontes pequenas;
- melhor estrutura geral.

A conclusão é que modelos mais capazes já incorporam parte das boas práticas sem necessidade de instruções explícitas.

Ainda assim, os mesmos evals continuam sendo utilizados para validar essa melhoria.

---

# Boas práticas

- Desenvolva evals antes de otimizar prompts.
- Cada eval deve medir algo acionável.
- Misture graders determinísticos e LLM judges.
- Utilize consenso entre múltiplos avaliadores quando necessário.
- Faça calibração contínua dos graders.
- Atualize evals conforme o sistema evolui.
- Utilize QA loops para autoavaliação dos agentes.
- Compare modelos utilizando os mesmos conjuntos de evals.
- Baseie decisões em métricas, não em percepção subjetiva.

---

# Relação com Claude Managed Agents

Esta palestra complementa diretamente os conceitos apresentados sobre Claude Managed Agents.

Enquanto outras sessões mostram:

- memória;
- skills;
- ferramentas;
- outcomes;
- dreaming;

esta apresentação demonstra como validar continuamente se todas essas capacidades realmente melhoram o comportamento do agente.

Os evals tornam-se, portanto, um componente fundamental do ciclo de desenvolvimento de agentes em produção.

---

# Principais aprendizados

- Evals transformam qualidade subjetiva em métricas objetivas.
- Bons evals são específicos para cada aplicação.
- Nem tudo pode ser medido por código; LLM judges complementam os testes determinísticos.
- Avaliações também precisam evoluir.
- O desenvolvimento ideal segue um ciclo contínuo de medir → melhorar → medir novamente.
- O uso de QA loops aumenta significativamente a qualidade das saídas.
- Modelos melhores reduzem parte do trabalho de engenharia, mas não eliminam a necessidade de evals.

---

# Referências

- Code with Claude — *Evals for Taste: Hill-climbing a Slide Generation Agent*
- Demonstração baseada em Claude Managed Agents
- Benchmarks mencionados: SWE Bench, Terminal Bench, ToolBench, BrowseBench e ARC AGI.