---
description: Crea un git worktree bajo .worktrees/ a partir del argumento dado.
agent: build
---

El usuario quiere crear un git worktree y te pasó como argumento:

$ARGUMENTS

Analiza ese argumento y deriva un slug apto como nombre de worktree:
- minúsculas
- sin espacios (reemplazalos por guiones)
- sin caracteres especiales
- basado en el contexto/significado de lo que el usuario pasó

Luego ejecuta **exactamente** este comando (sin cambiar de directorio, sin hacer nada más):

git worktree add .worktrees/<nombre-del-worktree>

NO te cambies de directorio. NO hagas commit, ni branch adicional, ni nada extra. Solo ejecuta el comando de creación del worktree.