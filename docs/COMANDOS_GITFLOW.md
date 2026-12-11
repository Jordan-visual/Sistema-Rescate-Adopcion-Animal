# Guía de comandos Gitflow (Windows / Git Bash)

Sustituye `URL_REPOSITORIO` por la URL HTTPS real de tu repositorio público. Ejecuta cada bloque y comprueba que no aparezcan errores.

```bash
cd Sistema-Rescate-Adopcion
git init
git branch -M master
git add .
git commit -m "chore: crear estructura inicial del proyecto"

# Configurar el remoto con la URL real del repositorio público
git remote add origin URL_REPOSITORIO
git push -u origin master

git switch -c develop
git push -u origin develop

git switch -c feature/analisis
git add .
git commit -m "docs: documentar actores y requerimientos"
git push -u origin feature/analisis
git switch develop
git merge --no-ff feature/analisis -m "merge: integrar análisis"
git push origin develop

git switch -c feature/patrones
git add .
git commit -m "docs: documentar patrones y principios SOLID"
git push -u origin feature/patrones
git switch develop
git merge --no-ff feature/patrones -m "merge: integrar patrones"
git push origin develop

git switch -c feature/diagramas
git add .
git commit -m "docs: agregar diagramas UML y arquitectura"
git push -u origin feature/diagramas
git switch develop
git merge --no-ff feature/diagramas -m "merge: integrar diagramas"
git push origin develop

git switch master
git merge --no-ff develop -m "release: integrar versión final"
git push origin master

git branch -a
git log --oneline --graph --decorate --all
git status
```

Captura la terminal después de ejecutar los comandos y guarda las imágenes en `evidencias/`. No fabriques ni edites capturas para simular comandos.
