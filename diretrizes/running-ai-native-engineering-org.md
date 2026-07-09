---
title: Running an AI-Native Engineering Organization
description: Lições da equipe do Claude Code sobre como liderar uma organização de engenharia onde IA deixa de ser uma ferramenta auxiliar e passa a fazer parte da forma como a empresa trabalha.
source: Code with Claude
topics:
  - ai-native
  - engineering-management
  - claude-code
  - software-engineering
  - team-processes
  - code-review
  - onboarding
  - engineering-culture
---

# Running an AI-Native Engineering Organization

## Visão Geral

Nesta palestra, **Fiona Fui**, líder de Engenharia e Produto do Claude Code e Claude Code for Work, explica como administrar uma organização de engenharia em que IA deixa de ser apenas uma ferramenta e passa a fazer parte da forma como toda a equipe trabalha.

A mensagem central é simples:

> **Quando a IA muda o gargalo da engenharia, praticamente todos os processos da equipe precisam ser repensados.**

Segundo Fiona, a maior dificuldade não é adotar IA.

É abandonar processos que faziam sentido antes, mas deixaram de fazer.

---

# Os gargalos mudaram

Durante muitos anos, o recurso mais escasso da engenharia era:

```
Tempo de engenharia
```

Todo o processo era otimizado para proteger esse recurso.

Por exemplo:

- planejamento detalhado;
- longos design docs;
- ownership rígido;
- revisão cuidadosa antes de implementar.

Tudo existia porque escrever software era caro.

Hoje isso mudou.

---

# Não é a primeira mudança da indústria

Fiona lembra que essa não é a primeira vez que um gargalo muda.

Nos anos 2000, enquanto trabalhava na Microsoft, não existia cloud computing.

O processo era aproximadamente:

```
Desenvolvedor

↓

Fila de builds

↓

Alguns poucos merges por vez

↓

Esperar testes

↓

Descobrir qual PR quebrou tudo
```

Naquela época, o gargalo era infraestrutura.

Cloud mudou isso.

Agora a IA muda novamente.

---

# O novo gargalo

Na equipe do Claude Code:

escrever código já não é o principal problema.

Os novos gargalos são:

- validação;
- revisão;
- qualidade;
- manutenção;
- decisões de produto.

---

# Antigos gargalos

Antes da IA, grande parte do esforço estava em:

- escrever código;
- escrever testes;
- refatorar;
- implementar funcionalidades.

Hoje praticamente todos esses itens ficaram muito mais baratos.

---

# Test-Driven Development voltou a fazer sentido

Fiona compartilha uma experiência interessante.

Ela sempre gostou da ideia de Test Driven Development.

Mas escrever testes antes do código parecia um "imposto".

Com Claude:

```
Escrever teste

↓

Confirmar que falha

↓

Pedir para Claude corrigir

↓

Teste já fica pronto
```

O custo praticamente desaparece.

Segundo ela:

> TDD voltou a ser divertido.

---

# Refatoração deixou de ser um projeto

Antes:

```
Temos uma dívida técnica.

↓

Quando teremos tempo?
```

Era comum adiar grandes refatorações por meses.

Agora:

Claude consegue ajudar na maior parte do trabalho pesado.

Isso reduz drasticamente o custo dessas mudanças.

---

# Os novos gargalos

Com mais capacidade de implementação surgem novos problemas.

Principalmente:

## Verificação

A produtividade aumenta.

Logo:

mais código precisa ser validado.

---

## Revisão

Quem revisa?

Como acompanhar dezenas de mudanças produzidas rapidamente?

---

## Manutenção

Mais velocidade significa:

mais código.

Mais código significa:

mais manutenção.

---

# Processos que deixaram de funcionar

Segundo Fiona, vários processos simplesmente "pararam de funcionar silenciosamente".

Ela cita exemplos.

---

## Planejamento

Quando implementar deixa de ser caro,

vale a pena gastar semanas planejando?

Nem sempre.

---

## Ownership

Quando praticamente todos os commits são coescritos por Claude,

a ideia tradicional de "dono do código" muda.

---

## Revisão de código

Também precisa ser repensada.

---

## Papéis da equipe

As fronteiras entre funções começam a desaparecer.

---

## Compartilhamento de conhecimento

A documentação deixa de ser necessariamente a principal fonte de verdade.

---

# Novas normas da equipe

A equipe do Claude Code reescreveu vários processos.

Entre eles:

- code review;
- onboarding;
- planejamento;
- contratação;
- estrutura organizacional.

---

# Discussões técnicas

Uma das mudanças mais interessantes:

> Código vence argumentos.

Em vez de longas discussões:

```
Pessoa A propõe solução

↓

Pessoa B propõe outra

↓

Gerar três PRs

↓

Comparar
```

Construir ficou barato.

Discutir continua caro.

---

# Protótipos

Antigamente havia receio de protótipos.

Porque:

- eram feitos rapidamente;
- não escalavam;
- acabavam indo para produção.

Hoje:

é muito mais fácil evoluí-los.

Assim:

prototipar passou a ser incentivado.

---

# Design Docs

Outro processo reduzido.

Antes:

```
Grande Design Doc

↓

Discussão

↓

Implementação
```

Agora:

```
Protótipo

↓

PR

↓

Discussão sobre código real
```

---

# Verificação ganha importância

Fiona enfatiza várias vezes:

A prioridade agora é verificar.

Não produzir.

---

# Shift Left

Quanto antes um problema for encontrado,

melhor.

A ordem ideal é:

```
Automação

↓

CI

↓

Code Review

↓

Usuário
```

Nunca:

```
Usuário

↓

Descobre bug
```

---

# "Quem fez essa mudança?"

Ela propõe outra reflexão.

Quando alguém pergunta:

> Quem modificou isso?

Talvez a pergunta correta seja:

"O que você realmente quer descobrir?"

Pode ser:

- contexto;
- histórico;
- regressão;
- especialista.

Claude pode responder várias dessas perguntas.

---

# Rotinas

Ela comenta que utiliza rotinas do Claude diariamente.

Exemplo:

toda manhã recebe automaticamente um resumo dos feedbacks vindos de múltiplos canais.

Isso economiza bastante tempo.

---

# Code Review

Antes do Claude Code Review,

acompanhar todos os PRs era um problema.

Hoje:

Claude faz grande parte da revisão.

Especialmente:

- lint;
- estilo;
- bugs simples;
- aderência às especificações.

---

# Onde humanos continuam essenciais

Nem tudo deve ser automatizado.

Humanos continuam fundamentais em:

- revisões legais;
- segurança;
- limites de confiança;
- decisões de produto;
- UX;
- design;
- julgamento.

---

# Exemplo de design

Ela conta uma história divertida.

Queria transformar o mascote do Claude em um boneco de neve durante o Natal.

O designer respondeu:

"Isso parece um amendoim."

Ela percebeu imediatamente que o designer tinha razão.

Esse tipo de julgamento continua sendo humano.

---

# Como contratar

Ela procura principalmente dois perfis.

## Builders criativos

Engenheiros com forte senso de produto.

---

## Especialistas profundos

Pessoas com conhecimento técnico muito forte.

Principalmente em sistemas complexos.

---

# Product Sense

Segundo Fiona, Product Sense tornou-se ainda mais importante.

Como desenvolver?

Ela recomenda três práticas.

---

## 1. Dogfooding

Use diariamente o produto que sua equipe desenvolve.

Segundo ela:

> Você precisa sentir o produto nos ossos.

---

## 2. Iterar continuamente

Construir.

Lançar.

Aprender.

Repetir.

---

## 3. Conversar com clientes

Ela cita o lançamento do Claude para pequenas empresas.

Conversou pessoalmente com donos de restaurantes.

Descobriu diversos problemas no onboarding que não apareciam em dashboards.

---

# Métricas não bastam

Ela faz uma observação importante.

Depois de algum tempo,

é fácil começar a tomar decisões apenas olhando:

- dashboards;
- métricas;
- PowerPoints.

Dogfooding evita isso.

---

# IA reduz fronteiras entre funções

Na equipe do Claude Code:

Designers usam Claude para implementar pequenos ajustes.

Engenheiros usam Claude para escrever textos melhores.

Cada profissional recebe suporte justamente nas áreas em que possui menos experiência.

---

# Managers começam como IC

Uma decisão organizacional interessante.

Todo gerente do Claude Code primeiro atua como Individual Contributor.

Objetivos:

- conhecer o código;
- aprender o produto;
- entender a realidade da equipe.

Só depois assume gestão.

---

# IA facilita retorno ao código

Antes:

gerentes tinham receio de voltar a programar.

O onboarding era difícil.

Hoje:

Claude reduz essa barreira.

---

# Código como fonte de verdade

Outra mudança importante.

Antes:

```
Documentação

↓

Código
```

Agora:

```
Código

↓

Claude explica o código
```

O conhecimento passa a viver principalmente no repositório.

---

# Onboarding

Quando Fiona entrou na equipe,

ela utilizou Claude para aprender a arquitetura.

Exemplo:

```
Explique esta área.

↓

Como ela funciona?

↓

Quais módulos são relacionados?

↓

Quais bugs costumam ocorrer?
```

Isso reduziu drasticamente o tempo de aprendizado.

---

# O que deve ficar no repositório

Tudo que representa a verdade.

Por exemplo:

- especificações;
- skills;
- regras;
- arquitetura.

Quanto mais próximo do código,

mais fácil mantê-lo atualizado.

---

# Como implementar essas mudanças

Ela divide em dois níveis.

## Alinhamento da organização

Todos compartilham princípios comuns.

---

## Autonomia das equipes

Cada equipe adapta seus próprios workflows.

---

# Princípios da equipe

Entre os princípios citados:

- usar Claude diariamente;
- Claude construir Claude;
- automatizar tudo que puder;
- eliminar processos antigos sem medo.

---

# Claudeify Everything

Pergunta constante:

```
Posso fazer isso?

↓

Claude consegue fazer isso?

↓

Então deixe Claude fazer.
```

---

# Permissão explícita para remover processos

Segundo Fiona:

Processos acumulam.

Quase ninguém os remove espontaneamente.

Por isso,

a equipe recebe permissão explícita para eliminá-los.

---

# Estrutura organizacional

Ela priorizou três objetivos.

## Organização plana

Menos camadas.

Mais autonomia.

---

## Claudeify tudo

Sempre automatizar quando possível.

---

## Auditoria contínua

Revisar constantemente processos existentes.

---

# Indicadores utilizados

Algumas métricas que acompanham.

---

## Tempo de onboarding

Quanto tempo até o primeiro PR.

Quanto menor,

melhor.

---

## Tempo de ciclo do PR

Ela alerta:

não basta olhar o tempo total.

É importante medir cada etapa.

Exemplo:

- escrita;
- CI;
- revisão;
- merge.

---

## Commits assistidos por Claude

Na equipe,

praticamente todos os commits possuem coautoria do Claude.

---

# Mais importante que produtividade

Apesar das métricas,

ela faz uma observação importante.

O verdadeiro objetivo não é produzir mais código.

É resolver melhor o problema do cliente.

---

# Questões ainda em aberto

Nem tudo possui resposta.

Ela cita algumas dúvidas que a equipe ainda investiga.

---

## Ainda precisamos de equipes separadas para iOS e Android?

Se engenheiros conseguem atuar em ambas plataformas,

talvez não.

---

## Até onde automatizar revisões?

Existe um equilíbrio entre:

- velocidade;
- segurança.

---

## Como verificar mudanças produzidas por todos?

Quanto mais pessoas conseguem modificar qualquer parte do sistema,

mais importante fica a verificação.

---

# Exercício para levar à equipe

Ela encerra propondo uma reflexão.

Escolha o workflow mais caro da equipe.

Pergunte:

- ele ainda faz sentido?
- continua resolvendo o problema original?
- Claude poderia substituir parte dele?

---

# Filosofia

A principal mensagem da palestra é:

> O maior desafio de uma organização AI-native não é aprender novos processos.

É abandonar processos antigos que deixaram de fazer sentido.

---

# Principais aprendizados

- A IA mudou o principal gargalo da engenharia: implementar ficou barato; verificar tornou-se o novo desafio.
- Planejamento, ownership e code review precisam ser repensados em organizações AI-native.
- Test Driven Development e grandes refatorações tornam-se muito mais viáveis com Claude.
- Discussões técnicas devem ser substituídas por protótipos e código real sempre que possível.
- Verificação automatizada ("shift left") torna-se ainda mais importante conforme a produtividade aumenta.
- Product Sense passa a ser uma competência central para engenheiros e gestores.
- Dogfooding contínuo é uma das formas mais eficazes de desenvolver bom julgamento de produto.
- O código tende a substituir documentação como principal fonte de verdade.
- Organizações AI-native precisam revisar continuamente processos antigos em vez de apenas adicionar novos.
- O objetivo final não é produzir mais código, mas resolver melhor os problemas dos usuários.