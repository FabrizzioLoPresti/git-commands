# Crear archivo en Git Bash

Para Windows:

```bash
nano ~/.bashrc
```

Para MacBook:

```bash
echo $SHELL
nano ~/.zshrc
```

1. Agregar al final del archivo:

```bash
# ~/.bashrc - alias y funciones personales

# --------- ALIASES SIMPLES ----------
alias gaa='git add .'
alias gp='git push'
alias gpl='git pull'
alias gm='git merge'
alias gst='git status'
alias gb='git branch'
alias gco='git checkout'
alias gcb='git checkout -b'
alias gbd='git branch -d'
alias gbdf='git branch -D'

# ga file1 file2 ... -> git add "file1" "file2" ...
ga() {
  git add "$@"
}

# gcm msg... -> git commit -m "msg..."
# si no pasas args, abre el editor (comportamiento normal de git commit)
gcm() {
  if [ $# -eq 0 ]; then
    git commit
  else
    git commit -m "$*"
  fi
}

# atajo general: g status / g add file / g commit -m "x"
g() {
  git "$@"
}

# ejemplo de atajo que empuja rama actual a origin
gpo() {
  branch=$(git rev-parse --abbrev-ref HEAD 2>/dev/null)
  if [ -n "$branch" ]; then
    git push origin "$branch"
  else
    echo "No parece que estes en un repo git."
  fi
}
```

2. Guardar y recargar (sin reiniciar Git Bash):

Para Windows:

```bash
nano ~/.bashrc   # pega lo anterior y guarda (Ctrl+O Enter, Ctrl+X)
source ~/.bash_profile   # o: source ~/.bashrc
```

Para MacBook:

```bash
source ~/.zshrc
```

## Comandos y atajos

| Atajo  |            Tipo | Qué hace                                                     | Ejemplo de uso                 | Nota / comportamiento                                                |
| ------ | --------------: | ------------------------------------------------------------ | ------------------------------ | -------------------------------------------------------------------- |
| `gaa`  |   alias (shell) | `git add .` — añade todos los cambios                        | `gaa`                          | Añade todo en el repo.                                               |
| `gp`   |   alias (shell) | `git push`                                                   | `gp`                           | Empuja al remoto configurado.                                        |
| `gpl`  |   alias (shell) | `git pull`                                                   | `gpl`                          | Trae cambios del remoto.                                             |
| `gm`   |   alias (shell) | `git merge`                                                  | `gm feature-x`                 | Combina cambios de ramas                                             |
| `gst`  |   alias (shell) | `git status`                                                 | `gst`                          | Muestra estado del repo.                                             |
| `gb`   |   alias (shell) | `git branch`                                                 | `gb`                           | Lista ramas (o con args crea/borra según git).                       |
| `gco`  |   alias (shell) | `git checkout` — cambiar de rama                             | `gco feature-x`                | Usa `checkout`; si preferís `git switch` cambiamos la alias/función. |
| `gcb`  |   alias (shell) | `git checkout -b` — crear y cambiar a nueva rama             | `gcb feature/x`                | Crea la rama y se mueve a ella.                                      |
| `gbd`  |   alias (shell) | `git branch -d` — borrar rama (segura)                       | `gbd feature/x`                | Borrado solo si mergeada.                                            |
| `gbdf` |   alias (shell) | `git branch -D` — forzar borrado de rama                     | `gbdf feature/x`               | Forza el borrado.                                                    |
| `ga`   | función (shell) | `git add "$@"` — acepta varios archivos                      | `ga file1 file2`               | Agrega los archivos pasados como args.                               |
| `gcm`  | función (shell) | `git commit -m "mensaje"` o `git commit` si no pasás mensaje | `gcm "fix bug"` / `gcm`        | Si no das args abre el editor (comportamiento por defecto de git).   |
| `g`    | función (shell) | ejecuta `git "$@"` — shorthand para usar subcomandos         | `g status` / `g checkout -b x` | Te permite escribir `g <subcomando>` en vez de `git <subcomando>`.   |
| `gpo`  | función (shell) | empuja la rama actual a `origin` (`git push origin <rama>`)  | `gpo`                          | Detecta la rama actual; si no estás en un repo muestra mensaje.      |


