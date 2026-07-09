# Guia de Recursos

Versão categorizada de [`links.md`](links.md): para cada recurso, categoria, descrição, quando/onde usar, para que serve, link do repositório e comando de instalação real (extraído do README/página oficial — quando a página não expõe um comando explícito, está marcado como N/A em vez de inventado).

Pesquisado em 2026-07-09. Recursos já presentes nesta máquina estão marcados com ✅ (ver detalhes em [`instalados.md`](instalados.md)).

## Índice

- [Skills — Engenharia & Processo de Desenvolvimento](#skills--engenharia--processo-de-desenvolvimento)
- [Skills — Design & UI/UX](#skills--design--uiux)
- [Skills — Frameworks & Stacks Específicos](#skills--frameworks--stacks-específicos)
- [Skills — Escrita, Marketing & Conteúdo](#skills--escrita-marketing--conteúdo)
- [MCP Servers & Automação de Navegador](#mcp-servers--automação-de-navegador)
- [Dev Tools & Bibliotecas de UI](#dev-tools--bibliotecas-de-ui)
- [Listas/Curadoria — Recursos de Design](#listascuradoria--recursos-de-design)

---

## Skills — Engenharia & Processo de Desenvolvimento

### [superpowers](https://github.com/obra/superpowers)
- **Descrição:** framework de skills agênticas e metodologia de desenvolvimento (design → implementação → testes → revisão) para agentes de código.
- **Quando/onde usar:** ao usar agentes de codificação em tarefas longas/complexas e querer impor um processo rigoroso (design-first, TDD, code review, subagentes).
- **Para que serve:** evita que o agente trabalhe de forma ad-hoc, garantindo práticas de engenharia consistentes.
- **Instalação:** `/plugin install superpowers@claude-plugins-official` (Claude Code); alternativas para Antigravity, Cursor, Kimi Code e Pi no README.

### [gstack](https://github.com/garrytan/gstack)
- **Descrição:** 23 skills do Claude Code que simulam uma equipe de engenharia completa (CEO, designer, EM, QA lead, security officer etc.), de Garry Tan.
- **Quando/onde usar:** founders técnicos ou devs solo que querem estrutura/rigor de equipe (planejamento, revisão, QA, release) sem contratar gente.
- **Para que serve:** dá papéis e workflows para planejar, construir, revisar, testar e lançar features sozinho.
- **Instalação:** `git clone --single-branch --depth 1 https://github.com/garrytan/gstack.git ~/.claude/skills/gstack && cd ~/.claude/skills/gstack && ./setup` (requer Git, Bun ≥1.0, Node no Windows).

### [claude-skills](https://github.com/alirezarezvani/claude-skills)
- **Descrição:** biblioteca com 355 skills/plugins cobrindo 18+ domínios profissionais (engenharia, marketing, produto, compliance, finanças, C-level etc.).
- **Quando/onde usar:** quando falta expertise de domínio específica para o agente e não vale a pena escrever prompt manual para isso.
- **Para que serve:** preenche lacunas de conhecimento especializado com workflows estruturados e ferramentas CLI em Python.
- **Instalação:** `/plugin marketplace add alirezarezvani/claude-skills` seguido de `/plugin install engineering-skills@claude-code-skills` (ou `product-skills`, `marketing-skills`, `c-level-skills`); manual: `git clone` + copiar pastas para `~/.claude/skills/`.

### [grill-me](https://www.skills.sh/mattpocock/skills/grill-me)
- **Descrição:** skill de entrevista sistemática ("deep-dive questioning") sobre planos e designs, explorando o repositório para contexto.
- **Quando/onde usar:** revisões técnicas, vetting de arquitetura e validação de decisões de design antes de implementar. Ativa com `/grilling`.
- **Para que serve:** funciona como avaliador técnico rigoroso antes da implementação.
- **Instalação:** `npx skills add https://github.com/mattpocock/skills --skill grill-me`

### [find-skills](https://www.skills.sh/vercel-labs/skills/find-skills) ✅ instalado
- **Descrição:** skill que age como "gerenciador de pacotes" para descobrir e instalar outras skills do ecossistema aberto de agentes.
- **Quando/onde usar:** quando você pergunta "como faço X" ou pede para achar uma skill para X.
- **Para que serve:** descobre e instala skills especializadas quando o agente precisa de capacidades que não tem.
- **Instalação:** `npx skills add https://github.com/vercel-labs/skills --skill find-skills`

---

## Skills — Design & UI/UX

### [frontend-design](https://www.skills.sh/anthropics/skills/frontend-design) ✅ instalado
- **Descrição:** skill oficial da Anthropic para interfaces frontend distintivas e prontas para produção, evitando a estética genérica de IA.
- **Quando/onde usar:** ao criar UI e querer identidade visual própria (paleta, tipografia, layout deliberados) em vez de clichês.
- **Para que serve:** guia direção estética (brutalism, maximalismo, retro-futurismo etc.) e gera código HTML/CSS/JS, React ou Vue.
- **Instalação:** `npx skills add https://github.com/anthropics/skills --skill frontend-design`

### [web-design-guidelines](https://www.skills.sh/vercel-labs/agent-skills/web-design-guidelines)
- **Descrição:** skill de auditoria que valida código de UI contra as "Web Interface Guidelines" da Vercel.
- **Quando/onde usar:** para validar componentes/interfaces contra padrões de design e acessibilidade antes de dar como pronto.
- **Para que serve:** busca as diretrizes mais atuais e reporta conformidade em formato conciso.
- **Instalação:** `npx skills add https://github.com/vercel-labs/agent-skills --skill web-design-guidelines`

### [refactoring-ui](https://skills.wondel.ai/skills/refactoring-ui/)
- **Descrição:** skill baseada no livro *Refactoring UI* (Adam Wathan e Steve Schoger).
- **Quando/onde usar:** para reorganizar hierarquia visual, sistemas de espaçamento/cor, contraste e polimento de formulários/componentes.
- **Para que serve:** aplica princípios práticos de design sem exigir formação em design.
- **Instalação:** `npx skills add wondelai/skills/refactoring-ui --global`

### [ux-heuristics](https://skills.wondel.ai/skills/ux-heuristics/)
- **Descrição:** framework de avaliação de usabilidade baseado nas heurísticas de Nielsen e em *Don't Make Me Think* (Steve Krug).
- **Quando/onde usar:** auditorias de checkout, revisões de dashboard, simplificação de navegação, validação de formulários.
- **Para que serve:** identifica e corrige problemas de UX antes dos usuários encontrarem.
- **Instalação:** `npx skills add wondelai/skills/ux-heuristics --global`

### [hooked-ux](https://skills.wondel.ai/skills/hooked-ux/) ✅ instalado
- **Descrição:** implementa o Hook Model de Nir Eyal para produtos que formam hábito.
- **Quando/onde usar:** ao mapear ciclos de hábito, desenhar recompensa variável, gatilhos e mecanismos de investimento/retenção.
- **Para que serve:** projeta ciclos trigger-action-reward-investment para engajamento.
- **Instalação:** `npx skills add wondelai/skills/hooked-ux --global`

### [emilkowalski/skills](https://github.com/emilkowalski/skills)
- **Descrição:** skills de design engineering (Emil Kowalski, ex-Vercel/Linear) para animação e decisões de "bom gosto": `emil-design-eng`, `review-animations`, `animation-vocabulary`, `apple-design`.
- **Quando/onde usar:** ao gerar ou revisar interfaces/animações e querer critérios de gosto consolidados.
- **Para que serve:** resolve a falta de critério estético de agentes de IA com regras destiladas de produtos reais.
- **Instalação:** `npx skills@latest add emilkowalski/skills`

### [taste-skill](https://github.com/Leonxlnx/taste-skill)
- **Descrição:** "Anti-Slop Frontend Framework" — skills portáveis que melhoram layout, tipografia, motion e espaçamento em UI gerada por IA.
- **Quando/onde usar:** para evitar visual genérico de IA, com controle fino (Design Variance, Motion Intensity, Visual Density).
- **Para que serve:** evita interfaces geradas por IA parecerem templates.
- **Instalação:** `npx skills add https://github.com/Leonxlnx/taste-skill` (skill específica: `--skill "design-taste-frontend"`)

### [impeccable](https://github.com/pbakaus/impeccable)
- **Descrição:** sistema de orientação de design com 46 regras determinísticas para detectar anti-padrões visuais de IA (Inter para tudo, gradiente roxo-azul, cards aninhados etc.).
- **Quando/onde usar:** ao produzir front-end via agente e querer checagem automática de clichês antes de finalizar.
- **Para que serve:** adiciona vocabulário de design compartilhado e checagens de qualidade.
- **Instalação:** `npx impeccable install`

### [ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) ✅ instalado (só no projeto Harmon IA)
- **Descrição:** skill com 67 estilos de UI, 161 paletas, 57 pares de fontes e 161 regras por indústria, suportando 22 stacks (React, Next.js, Vue, Flutter, SwiftUI etc.).
- **Quando/onde usar:** ao iniciar um produto novo e precisar gerar rápido um design system coeso por setor/stack.
- **Para que serve:** automatiza a criação de design system completo, reduzindo decisões manuais.
- **Instalação:** `npm install -g ui-ux-pro-max-cli && uipro init --ai claude` (ou `--ai cursor`/`--ai windsurf`)

### [huashu-design](https://github.com/alchaincyf/huashu-design)
- **Descrição:** skill que gera entregáveis de alta fidelidade (protótipos, slides HTML→PPT, animações MP4/GIF, infográficos, críticas de design) via linguagem natural, seguindo guidelines reais de marca.
- **Quando/onde usar:** para gerar rápido protótipos/apresentações mantendo consistência com identidade visual de marca.
- **Para que serve:** acelera produção de peças visuais evitando estética genérica de IA.
- **Instalação:** `npx skills add alchaincyf/huashu-design`

---

## Skills — Frameworks & Stacks Específicos

### [vercel-react-best-practices](https://www.skills.sh/vercel-labs/agent-skills/vercel-react-best-practices)
- **Descrição:** guia de performance para React/Next.js mantido pela Vercel, 70 regras em 8 categorias.
- **Quando/onde usar:** ao escrever componentes/páginas, implementar data fetching, revisar performance ou otimizar bundle.
- **Para que serve:** cobre otimização server-side (React.cache, fetch paralelo), client-side (memoização, re-renders) e JS (DOM batching, caching).
- **Instalação:** `npx skills add https://github.com/vercel-labs/agent-skills --skill vercel-react-best-practices`

### [remotion-best-practices](https://www.skills.sh/remotion-dev/skills/remotion-best-practices)
- **Descrição:** base de conhecimento para vídeos com Remotion/React, 30+ arquivos de regras.
- **Quando/onde usar:** sempre que trabalhar com código Remotion.
- **Para que serve:** cobre animações, áudio, 3D, transições e composições, incluindo padrões avançados (Lottie, Mapbox, Tailwind, voice-over por IA).
- **Instalação:** `npx skills add https://github.com/remotion-dev/skills --skill remotion-best-practices`

### [supabase-postgres-best-practices](https://www.skills.sh/supabase/agent-skills/supabase-postgres-best-practices)
- **Descrição:** skill de otimização de PostgreSQL mantida pela Supabase, regras em 8 categorias por impacto.
- **Quando/onde usar:** ao escrever queries/schemas, indexar, configurar connection pooling ou trabalhar com Row-Level Security.
- **Para que serve:** diretrizes de query tuning, indexação, pooling, RLS e design de schema com exemplos SQL.
- **Instalação:** `npx skills add https://github.com/supabase/agent-skills --skill supabase-postgres-best-practices`

### [pptx](https://www.skills.sh/anthropics/skills/pptx)
- **Descrição:** skill oficial da Anthropic para criar, editar, ler e manipular apresentações PowerPoint.
- **Quando/onde usar:** para extrair/analisar `.pptx` existentes, editar via template, criar decks do zero ou auditar visualmente com QA.
- **Para que serve:** inclui 10 paletas curadas, padrões de layout e checagens automáticas de qualidade.
- **Instalação:** `npx skills add https://github.com/anthropics/skills --skill pptx`

---

## Skills — Escrita, Marketing & Conteúdo

### [marketingskills](https://github.com/coreyhaines31/marketingskills)
- **Descrição:** skills de marketing (CRO, copywriting, SEO, e-mail, ads, pricing, sales enablement) para agentes de IA.
- **Quando/onde usar:** marketers técnicos/founders que querem o agente ajudando em conversão, copy, SEO e growth.
- **Para que serve:** dá frameworks de marketing prontos, evitando reescrever esse conhecimento a cada prompt.
- **Instalação:** `npx skills add coreyhaines31/marketingskills` (skill específica: `--skill cro copywriting`)

### [claude-seo](https://github.com/agricidaniel/claude-seo)
- **Descrição:** plugin de auditoria de SEO completo integrado ao Claude Code.
- **Quando/onde usar:** agências de SEO, líderes de SEO in-house ou consultores que precisam entregar auditoria durante a própria call com o cliente.
- **Para que serve:** unifica análise técnica, qualidade de conteúdo (E-E-A-T), schema, SEO para busca por IA, local e internacional.
- **Instalação:** `/plugin marketplace add AgriciDaniel/claude-seo` + `/plugin install claude-seo@agricidaniel-claude-seo`; manual: `git clone --depth 1 https://github.com/AgriciDaniel/claude-seo.git && bash claude-seo/install.sh`

### [social-media-skills](https://github.com/charlie947/social-media-skills)
- **Descrição:** skills para gestão de conteúdo multi-rede (LinkedIn, Instagram, YouTube, Substack, X), usadas por um criador com 350k+ seguidores.
- **Quando/onde usar:** para manter voz/qualidade consistente entre canais, pesquisar tópicos em alta e analisar performance.
- **Para que serve:** automatiza geração de conteúdo otimizado por plataforma (posts, reels, thumbnails, carrosséis).
- **Instalação:** `/plugin marketplace add charlie947/social-media-skills` + `/plugin install social-media-skills`; alternativa: `git clone` + copiar para `~/.claude/skills/`.

### [humanizer](https://github.com/blader/humanizer)
- **Descrição:** skill que detecta e remove 33 padrões de escrita "gerada por IA" (hedging, vocabulário robótico, linguagem promocional etc.).
- **Quando/onde usar:** ao revisar textos de IA (posts, docs, redes sociais) antes de publicar.
- **Para que serve:** torna o texto mais natural, opcionalmente casando com a voz pessoal do usuário.
- **Instalação:** `npx skills add blader/humanizer`; ou `/plugin marketplace add blader/humanizer` + `/plugin install humanizer@humanizer`

### [caveman](https://github.com/juliusbrussee/caveman)
- **Descrição:** skill que comprime a saída do agente em ~65% mantendo precisão técnica, respondendo em estilo fragmentado.
- **Quando/onde usar:** quando custo/latência de respostas verbosas é um problema, em qualquer tarefa de codificação.
- **Para que serve:** reduz custo e acelera interações eliminando enrolação, mantendo código/comandos/erros idênticos.
- **Instalação:** `curl -fsSL https://raw.githubusercontent.com/JuliusBrussee/caveman/main/install.sh | bash` (macOS/Linux/WSL); PowerShell: `irm https://raw.githubusercontent.com/JuliusBrussee/caveman/main/install.ps1 | iex`

---

## MCP Servers & Automação de Navegador

### [perplexityai/modelcontextprotocol](https://github.com/perplexityai/modelcontextprotocol)
- **Descrição:** servidor MCP oficial da Perplexity API, com 4 ferramentas: `perplexity_search`, `perplexity_ask`, `perplexity_research`, `perplexity_reason`.
- **Quando/onde usar:** ao construir apps de IA que precisam de busca web em tempo real ou raciocínio de pesquisa aprofundada.
- **Para que serve:** conecta o agente a busca web e pesquisa avançada sem integrar a API diretamente.
- **Instalação:** `claude mcp add perplexity --env PERPLEXITY_API_KEY="sua_key" -- npx -y @perplexity-ai/mcp-server`

### [glif-mcp-server](https://github.com/glifxyz/glif-mcp-server)
- **Descrição:** servidor MCP que integra os workflows de IA do glif.app (geração de imagem, memes, selfies) a clientes LLM. **Repositório arquivado (somente leitura) desde 26/05/2026** — considerar antes de adotar.
- **Quando/onde usar:** para usar modelos/workflows do glif.app direto do Claude Desktop, sem trocar de app.
- **Para que serve:** traz capacidades multimídia de IA para dentro da interface do LLM.
- **Instalação:** via npx, após token em `glif.app/settings/api-tokens`: `{"mcpServers": {"glif": {"command": "npx", "args": ["-y", "@glifxyz/glif-mcp-server@latest"], "env": {"GLIF_API_TOKEN": "..."}}}}`

### [agent-browser](https://www.skills.sh/vercel-labs/agent-browser/agent-browser) ✅ instalado
- **Descrição:** ferramenta de automação de navegador rápida para agentes, via Chrome/Chromium (CDP) com snapshots de árvore de acessibilidade.
- **Quando/onde usar:** para automação com estado persistente entre operações — headless, com perfil, ou navegadores remotos em nuvem.
- **Para que serve:** automação de navegador com continuidade de sessão e 15+ categorias de comandos (navegação, inspeção, extração, cookies, JS).
- **Instalação:** `npx skills add https://github.com/vercel-labs/agent-browser --skill agent-browser`

---

## Dev Tools & Bibliotecas de UI

### [shadcn/ui](https://github.com/shadcn-ui/ui)
- **Descrição:** biblioteca de componentes de UI customizáveis — código copiado para o projeto, não é pacote npm tradicional. Stack: TypeScript, React, Next.js, Tailwind, Radix UI.
- **Quando/onde usar:** ao construir a UI de um app React/Next.js e querer componentes acessíveis como ponto de partida.
- **Para que serve:** componentes prontos e customizáveis sem lock-in de lib fechada.
- **Instalação:** ver `ui.shadcn.com/docs` (README não traz o comando `npx shadcn` diretamente).

### [Playwright](https://github.com/microsoft/playwright) ✅ instalado
- **Descrição:** framework de automação/teste de navegador (Chromium, Firefox, WebKit) com API única. Inclui Playwright Test, CLI, MCP server e extensão VS Code.
- **Quando/onde usar:** testes end-to-end, scripts de automação de navegador, ou conectar um agente a um navegador via MCP.
- **Para que serve:** testes/automação cross-browser confiáveis, com auto-wait e asserções web-first.
- **Instalação:** `npm init playwright@latest` (testes); `npm install -g @playwright/cli@latest` (CLI para agentes); `npx @playwright/mcp@latest` (MCP server)

### [Firecrawl](https://www.firecrawl.dev/app/playground?endpoint=scrape)
- **Descrição:** serviço/"context API" para buscar, raspar e interagir com a web em escala, voltado a agentes de IA.
- **Quando/onde usar:** quando um agente precisa extrair dados estruturados da web sem scraping manual.
- **Para que serve:** dá acesso programático a conteúdo web (busca, scrape, interação).
- **Instalação:** N/A — é um serviço SaaS, não um pacote. Onboarding em `firecrawl.dev/auth.md` ou `firecrawl.dev/agent-onboarding/SKILL.md`; docs completas em `docs.firecrawl.dev`.

### [fonttools](https://github.com/fonttools/fonttools)
- **Descrição:** biblioteca Python para manipular fontes; inclui a ferramenta TTX (TrueType/OpenType ↔ XML).
- **Quando/onde usar:** para ler, modificar ou converter arquivos de fonte (TrueType, OpenType, AFM, Type 1) em Python 3.10+.
- **Para que serve:** manipulação e conversão programática de arquivos de fonte.
- **Instalação:** `pip install fonttools` (extras: `pip install fonttools[ufo,lxml,woff,unicode]`)

---

## Listas/Curadoria — Recursos de Design

Sem comando de instalação — são README indexando links (uso: navegar e escolher o recurso específico linkado).

### [Awesome-Design-Tools](https://github.com/goabstract/Awesome-Design-Tools)
- **Descrição:** ferramentas, plugins e recursos de design organizados por etapa do fluxo de trabalho.
- **Quando/onde usar:** ao pesquisar ferramenta para uma tarefa específica (animação, prototipagem, testes de acessibilidade) ou avaliar plataformas de design system.

### [awesome-design-md](https://github.com/voltagent/awesome-design-md)
- **Descrição:** 73 arquivos `DESIGN.md` extraídos de marcas conhecidas (Stripe, Vercel, Nike etc.), documentando seus design systems em markdown.
- **Quando/onde usar:** ao gerar UI com um agente e querer que ele siga uma identidade visual específica — coloca o `DESIGN.md` na raiz do projeto e referencia no prompt.

### [design-resources-for-developers](https://github.com/bradtraversy/design-resources-for-developers)
- **Descrição:** stock photos, templates, frameworks CSS, bibliotecas de UI, ferramentas de cor e ícones em 30+ categorias.
- **Quando/onde usar:** ao começar um projeto front-end e precisar de assets/componentes rápido.

### [awesome-typography](https://github.com/Jolg42/awesome-typography)
- **Descrição:** specs (OpenType/TrueType), bibliotecas por linguagem, ferramentas de design de fonte e recursos educacionais sobre tipografia digital.
- **Quando/onde usar:** ao trabalhar com renderização/parsing de fontes ou pesquisar tooling tipográfico técnico.

### [awesome-figma](https://github.com/react-figma/awesome-figma)
- **Descrição:** plugins, Figma REST API, frameworks de dev de plugin (react-figma, create-figma-plugin), templates e artigos.
- **Quando/onde usar:** ao desenvolver plugins para Figma, integrar via API, ou buscar conversores design-to-code.

### [awesome-fonts](https://github.com/brabadu/awesome-fonts)
- **Descrição:** coleções de fontes gratuitas, fontes para código (FiraCode, JetBrains Mono etc.), fontes de ícones e libs JS de tipografia.
- **Quando/onde usar:** ao escolher fontes para um projeto ou buscar ferramentas web de tipografia.

### [awesome-design-systems](https://github.com/alexpate/awesome-design-systems)
- **Descrição:** catálogo de design systems de organizações reais (Adobe Spectrum, Material, Carbon, Polaris, Fluent, Lightning).
- **Quando/onde usar:** ao criar/evoluir um design system próprio e precisar de referências de mercado.

### [Awesome-Design-Resources-List](https://github.com/darelova/Awesome-Design-Resources-List)
- **Descrição:** inspiração, UI kits, cores, tipografia, ícones, ferramentas de produção, acessibilidade e ferramentas no-code/IA.
- **Quando/onde usar:** para qualquer tipo de recurso de design de um projeto de produto digital.
