# Rádios Indoor — grades em JSON

Grades de programação das rádios indoor do Fernando, em JSON, para os
players postados no Blogspot lerem direto. Mudança de grade = editar o
JSON aqui, sem colar código de novo no gadget.

## Estrutura

- `grades/` — um JSON por rádio (ex.: `firmeza-da-serra.json`)
- `players/` — player leve de cada rádio, colado UMA vez no gadget
  visível do Blogspot; ele busca a grade no JSON externo

## Regras

- Repositório público (o player precisa ler sem login), mas **nunca**
  subir senha, token ou link de macro com acesso aqui.
- Sabadão VIP só sábado, Domingão Total só domingo.
- Antes de editar uma grade, confirmar que ela é a versão atual no ar.
- Histórico do Git é o backup: se uma edição der errado, volta-se à
  versão anterior.

## Como o player lê a grade

No player, a linha `URL_GRADE` aponta para a URL pública do JSON
(GitHub Pages ou raw). A grade carrega ao abrir/recarregar a página.
