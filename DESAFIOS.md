# Desafios

Pontos de fricção encontrados em sessões passadas que podem se repetir. Ler no início de cada nova sessão.

## "Mover" arquivo reformatando o conteúdo não é `mv`

Ao migrar `links` (lista numerada) para `recursos/links.md` (lista markdown), usei `Write` para criar o novo arquivo com o conteúdo reformatado — mas isso não remove o original. Esqueci o `rm links` e ele ficou solto na raiz até eu notar na checagem final.

**Regra prática:** sempre que "mover" um arquivo envolver reescrever/reformatar o conteúdo (não um `mv`/`git mv` literal), checar explicitamente no fim da tarefa se o arquivo de origem ainda existe e removê-lo. Um `find`/`ls` de verificação no diretório de origem antes de dar a tarefa por concluída resolve isso.

## Confirmação de instalação precisa nomear a fonte explicitamente

Recomendei instalar a skill `find-skills` (via `npx skills add https://github.com/vercel-labs/skills --skill find-skills`) e o usuário respondeu só "sim". O classificador de permissões do modo automático bloqueou o comando porque nenhuma mensagem anterior nomeava literalmente a fonte externa (`github.com/vercel-labs/skills`) — só o texto da minha recomendação. Precisei repetir a pergunta via `AskUserQuestion` citando a fonte para o "sim" valer.

**Regra prática:** ao propor instalar algo de uma fonte externa (repo, pacote, skill) no bloco "A PENDENTE", incluir o comando/fonte exata na própria pergunta, não só descrever em prosa — assim uma confirmação simples ("sim") já carrega contexto suficiente para o classificador liberar, sem precisar de uma segunda rodada.

## Comando de instalação "padrão" do guia nem sempre é o escopo certo

O comando salvo em `guia-de-recursos.md` para skills via `npx skills add ... --skill <nome>` instala por padrão no escopo de **projeto** (aqui, ficou preso a `Oracle/.agents/skills/`), não globalmente. Rodei o comando do guia ao pé da letra, mesmo tendo acabado de recomendar instalação *global* — teve que remover e reinstalar com `-g/--global`.

**Regra prática:** ao instalar uma skill com intenção de deixá-la disponível em todos os projetos, sempre conferir/adicionar a flag de escopo global (`-g`/`--global` no caso do `skills` CLI) em vez de copiar o comando do guia sem revisar o escopo.
