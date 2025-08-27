# Crear archivo en Git Bash

```bash
nano ~/.bashrc
```

1. Agregar al final del archivo:

```bash
# ~/.bashrc - alias y funciones personales

# --------- ALIASES SIMPLES ----------
alias gaa='git add .'
alias gp='git push'
alias gpl='git pull'
alias gst='git status'
alias gco='git checkout'

# --------- FUNCIONES (aceptan args) ----------
# ga file1 file2 ... -> git add "file1" "file2" ...
ga() {
  git add "$@"
}

# gcm msg... -> git commit -m "msg..."
# si no pasás args, abre el editor (comportamiento normal de git commit)
gcm() {
  if [ $# -eq 0 ]; then
    git commit
  else
    git commit -m "$*"
  fi
}

# atajo general: g status / g add file / g commit -m "x"
g() { git "$@"; }

# ejemplo de atajo que empuja rama actual a origin
gpo() {
  branch=$(git rev-parse --abbrev-ref HEAD 2>/dev/null)
  if [ -n "$branch" ]; then
    git push origin "$branch"
  else
    echo "No parece que estés en un repo git."
  fi
}
```

2. Guardar y recargar (sin reiniciar Git Bash):

```bash
nano ~/.bashrc   # pega lo anterior y guarda (Ctrl+O Enter, Ctrl+X)
source ~/.bash_profile   # o: source ~/.bashrc
```

## Comandos y atajos

| Atajo    |                 Tipo | Qué hace                                                     | Ejemplo de uso            | Nota / comportamiento                                                     |
| -------- | -------------------: | ------------------------------------------------------------ | ------------------------- | ------------------------------------------------------------------------- |
| `gaa`    |        alias (shell) | `git add .` (añade todos los cambios)                        | `gaa`                     | Añade todo en el repo.                                                    |
| `gp`     |        alias (shell) | `git push`                                                   | `gp`                      | Hace `git push` al remoto configurado.                                    |
| `gpl`    |        alias (shell) | `git pull`                                                   | `gpl`                     | Igual que `git pull`.                                                     |
| `gst`    |        alias (shell) | `git status`                                                 | `gst`                     | Estado rápido del repo.                                                   |
| `gco`    |        alias (shell) | `git checkout`                                               | `gco feature-branch`      | Cambia de rama.                                                           |
| `ga`     |      función (shell) | `git add "$@"` — acepta varios archivos                      | `ga file1 file2`          | Si pasas args, los agrega; si no, nada.                                   |
| `gcm`    |      función (shell) | `git commit -m "mensaje"` o `git commit` si no pasás mensaje | `gcm "fix bug"` / `gcm`   | Si no pasás args, abre el editor (comportamiento normal de `git commit`). |
| `g`      |      función (shell) | atajo: ejecuta `git "$@"`                                    | `g status` / `g add file` | Útil para escribir `g <subcomando>` en vez de `git <subcomando>`.         |
| `gpo`    |      función (shell) | `git push origin <rama-actual>`                              | `gpo`                     | Empuja la rama donde estás a `origin`. Muestra error si no es repo.       |
| `git st` | alias (`git config`) | `git status`                                                 | `git st`                  | Alias configurado con `git config --global alias.st status`.              |
| `git cm` | alias (`git config`) | `git commit -m`                                              | `git cm "mensaje"`        | Alias de git — se usa con `git` delante.                                  |
| `git a`  | alias (`git config`) | `git add`                                                    | `git a file1`             | Alias portátil vía `.gitconfig`.                                          |
