---
title: How Anthropic Claude Code
description: Práticas utilizadas internamente pela Anthropic para desenvolver software com Claude Code, incluindo engenharia de prompts, especificação em HTML e verificação orientada a agentes.
source: Code with Claude
topics:
  - claude-code
  - prompt-engineering
  - html-specs
  - verification
  - playright
  - storybook
  - testing
  - agents
---

# How Anthropic Claude Code

## Visão Geral

Esta sessão apresenta como a equipe da Anthropic utiliza **Claude Code** internamente para desenvolver software.

Mais do que uma demonstração de funcionalidades, a palestra mostra uma mudança de paradigma:

> conforme os modelos ficam mais inteligentes, os humanos deixam de escrever instruções detalhadas e passam a construir ambientes onde o próprio Claude descobre requisitos, valida resultados e executa verificações automaticamente.

Os três pilares apresentados são:

1. Claude extrai requisitos através de entrevistas.
2. HTML substitui grandes especificações em Markdown.
3. Verificação torna-se parte do próprio artefato produzido.

---

# A mudança na forma de trabalhar

O aumento da capacidade dos modelos muda completamente o fluxo de desenvolvimento.

No passado:

```
Humano
↓

Especifica tudo

↓

Claude implementa
```

Agora:

```
Humano

↓

Claude entrevista o usuário

↓

Claude descobre requisitos

↓

Claude propõe soluções

↓

Humano valida

↓

Claude implementa
```

Quanto mais tempo um agente executa de forma autônoma, maior o custo de uma especificação ruim.

Por isso vale investir mais esforço na fase inicial.

---

# O problema de agentes long-running

Agentes modernos podem trabalhar durante muitos minutos ou até horas.

Se a especificação inicial estiver errada, o agente poderá:

- desperdiçar milhares de tokens;
- construir a solução errada;
- tomar decisões incorretas;
- exigir retrabalho.

A recomendação é **front-load verification**:

> gastar mais tempo validando o entendimento antes da implementação.

---

# O Bitter Lesson aplicado ao Claude Code

A palestra faz referência ao ensaio **The Bitter Lesson**, de Richard Sutton.

A ideia principal é:

> conforme os modelos ficam mais inteligentes, devemos evitar impor restrições desnecessárias.

Em vez de tentar especificar todos os detalhes manualmente, devemos permitir que Claude descubra essas informações através da interação.

---

# Claude é melhor em descobrir requisitos

Uma ideia central da apresentação é:

> você normalmente sabe reconhecer o que deseja, mas não necessariamente sabe explicar isso.

Assim como usuários possuem requisitos implícitos, desenvolvedores também possuem.

Claude consegue extraí-los melhor através de perguntas sucessivas.

---

# Engenharia de Prompt baseada em entrevistas

Em vez de prompts como:

```
Construa um aplicativo de divisão de contas.
```

A recomendação é algo semelhante a:

```
Faça perguntas até entender completamente
o problema antes de criar qualquer solução.
```

Durante a demonstração, Claude utiliza a ferramenta:

```
Ask User Question
```

para conduzir uma entrevista iterativa.

Esse processo reduz ambiguidades antes da implementação.

---

# Bons prompts

Um erro comum é escrever:

```
Make it better.
```

Esse tipo de prompt fornece pouca informação útil.

A recomendação é descrever:

- público-alvo;
- contexto;
- restrições;
- objetivos;
- prioridades.

Sem especificar exatamente a solução.

Claude deve descobrir o restante.

---

# Utilizando Auto Mode

Durante toda a demonstração a Anthropic recomenda utilizar:

- Auto Mode
- Fast Mode
- Effort = X High

Auto Mode permite que Claude escolha automaticamente o melhor fluxo de execução.

---

# Fast Mode

Fast Mode é recomendado principalmente para:

- explorar ideias;
- gerar protótipos;
- iterar rapidamente.

Embora consuma mais recursos, reduz significativamente o tempo necessário para encontrar uma boa direção.

---

# Especificações em HTML

Um dos conceitos mais importantes apresentados é abandonar documentos enormes em Markdown.

Em seu lugar:

```
spec.html
```

A motivação é simples.

Markdown é excelente para texto.

Mas HTML permite representar:

- layout;
- componentes;
- hierarquia visual;
- estados;
- mockups;
- imagens;
- estilos.

Tudo isso é muito mais fácil de revisar.

---

# Por que HTML?

Segundo a equipe da Anthropic:

HTML é muito mais eficiente para humanos avaliarem um projeto.

Com HTML é possível:

- navegar;
- clicar;
- visualizar estados;
- comparar alternativas;
- inserir screenshots;
- capturar feedback visual.

Isso reduz iterações.

---

# Explorando múltiplas direções

No exemplo apresentado, Claude recebe um único requisito:

```
Aplicativo para dividir contas.
```

Depois gera automaticamente quatro propostas completamente diferentes.

Cada uma representa uma direção visual distinta.

O usuário então escolhe qual deseja evoluir.

Esse processo é muito mais eficiente do que modificar continuamente uma única interface.

---

# Feedback visual

Ao invés de explicar:

```
O botão está um pouco deslocado.
```

A recomendação é simplesmente:

1. tirar um screenshot;
2. enviar ao Claude.

O modelo de visão do Opus consegue identificar desalinhamentos e problemas de interface com muito mais facilidade.

---

# HTML como especificação viva

A especificação deixa de ser apenas documentação.

Ela passa a ser também:

- protótipo;
- contrato visual;
- base para feedback;
- artefato reutilizável.

---

# Verificação orientada a agentes

A segunda metade da apresentação mostra um conceito extremamente interessante.

Em vez de apenas testar a aplicação...

...o próprio sistema publica informações que permitem aos agentes verificar automaticamente seu comportamento.

---

# Verificação ≠ Testes

A palestra faz uma distinção importante.

Testes verificam implementação.

Verificação confirma comportamento esperado.

A ideia é tornar a verificação parte natural da aplicação.

---

# Publicando estado no DOM

Cada componente React publica seu estado utilizando atributos específicos.

Exemplo conceitual:

```html
data-verify-unit
data-total
data-done
data-active
```

Isso permite que agentes leiam diretamente o estado interno da interface.

Sem precisar interpretar toda a estrutura do DOM.

---

# Contratos de Verificação

Cada componente possui quatro elementos principais:

- Schema
- Fixtures
- Known States
- Invariants

Esses elementos definem exatamente o comportamento esperado.

---

## Schema

Define o formato dos dados.

---

## Fixtures

Estados conhecidos utilizados para validação.

---

## Known States

Situações esperadas durante a execução.

---

## Invariants

Regras que nunca podem ser violadas.

Exemplos:

- total = ativos + concluídos
- contador nunca negativo
- estado consistente

---

# Probes

Além dos estados normais, Claude também executa **probes**.

São verificações destinadas a sair do "happy path".

Esses probes procuram:

- inconsistências;
- estados inválidos;
- contratos quebrados.

---

# Dashboard de Verificação

A aplicação gera automaticamente um dashboard mostrando:

- verificações executadas;
- sucesso;
- falhas;
- detalhes;
- evidências.

Esse dashboard pode ser utilizado tanto por humanos quanto por agentes.

---

# DOM como contrato

Em vez de deixar Claude interpretar toda a interface visual...

...a aplicação publica explicitamente seu estado.

Assim Claude verifica:

```
Estado esperado

↓

Estado publicado

↓

Diferenças

↓

Diagnóstico
```

Isso torna a verificação muito mais robusta.

---

# Playwright MCP

A demonstração utiliza o Playwright MCP para:

- abrir páginas;
- navegar;
- executar verificações;
- registrar resultados.

Claude controla todo esse processo automaticamente.

---

# Evidências

Cada verificação gera evidências.

Por exemplo:

- capturas de tela;
- vídeos;
- registros;
- relatórios.

Esses artefatos podem ser:

- enviados ao S3;
- compartilhados com equipes;
- utilizados em auditorias.

---

# Verificação Headless

O mesmo processo pode ser executado sem interface gráfica.

Por exemplo:

```bash
bun verify
```

Isso permite integrar o sistema em pipelines de CI/CD.

---

# Três superfícies de execução

O mesmo mecanismo funciona em três contextos.

## 1. Humano

Dashboard visual.

---

## 2. Agente

Claude utiliza Playwright MCP.

---

## 3. CI

Execução totalmente automática.

```
bun verify
```

---

# Contrato quebrado

Durante a demonstração, um contrato é removido do DOM.

A aplicação continua funcionando normalmente.

Mas todas as verificações falham.

Isso demonstra que:

o objetivo não é apenas validar a interface.

É validar que os contratos esperados continuam existindo.

---

# Claude como verificador

Após detectar a falha, Claude utiliza Opus 4.7 para:

- identificar o contrato quebrado;
- localizar a origem;
- explicar o motivo;
- sugerir correções.

Isso transforma Claude em um agente de QA.

---

# Registrando verificações

Todas as execuções podem ser gravadas automaticamente.

Esses registros incluem:

- vídeos;
- logs;
- resultados;
- sequência das verificações.

Segundo a palestra, essa prática é utilizada internamente pela equipe do Claude Code.

---

# Fluxo recomendado

```text
Claude entrevista usuário

↓

Especificação HTML

↓

Humano valida

↓

Claude implementa

↓

Componentes publicam contratos

↓

Claude verifica

↓

Playwright registra evidências

↓

CI executa verificações
```

---

# Boas práticas

- Permita que Claude descubra requisitos através de perguntas.
- Evite prompts excessivamente prescritivos.
- Utilize Auto Mode.
- Utilize Fast Mode para prototipação.
- Configure alto nível de esforço (X High).
- Prefira HTML para especificações ricas.
- Envie screenshots sempre que possível.
- Exponha estados importantes no DOM.
- Transforme verificações em contratos.
- Utilize Playwright MCP para automação.
- Registre evidências das verificações.
- Faça com que agentes possam validar a aplicação sem intervenção humana.

---

# Relação com outras palestras

Esta apresentação conecta diversos conceitos apresentados no evento.

| Tema | Relação |
|-------|----------|
| Claude Code | Fluxo de desenvolvimento |
| Managed Agents | Agentes executando tarefas long-running |
| Evals | Verificação automatizada |
| Outcomes | Definição do comportamento esperado |
| Playwright MCP | Navegação e inspeção automatizada |
| Opus 4.7 | Modelo recomendado para tarefas visuais |

---

# Principais aprendizados

- Claude deve participar da descoberta dos requisitos, não apenas da implementação.
- HTML oferece uma forma muito mais eficiente de validar especificações do que Markdown.
- Interfaces podem publicar contratos verificáveis diretamente no DOM.
- A verificação pode ser realizada por humanos, agentes ou pipelines automatizados utilizando exatamente o mesmo mecanismo.
- Playwright MCP permite que Claude execute verificações completas de forma autônoma.
- Registrar evidências das verificações torna o processo auditável e reproduzível.
- O desenvolvimento moderno com Claude Code prioriza especificações ricas, contratos explícitos e validação contínua.