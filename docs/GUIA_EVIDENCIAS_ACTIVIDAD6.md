# Guía de evidencias — Actividad 6

Esta guía indica las capturas reales que deben incorporarse al PDF de entrega. Las evidencias deben tomarse desde el equipo del estudiante.

## 1. Diseño en escritorio
- Abrir `index.html` en el navegador.
- Maximizar la ventana y capturar el Dashboard completo o sus secciones principales.
- Repetir con `reportar.html` y `rescates.html`.

## 2. Diseño adaptable en móvil y tablet
- Abrir las herramientas de desarrollador con F12.
- Activar la barra de herramientas de dispositivos.
- Probar una vista de tablet y otra de teléfono.
- Capturar el Dashboard, el formulario y el listado de rescates en móvil.
- Comprobar que no haya desbordamiento horizontal, que los campos se acomoden en una columna y que la tabla se presente como tarjetas.

## 3. Git: rama, commit y publicación
Desde la carpeta del repositorio, ejecutar los comandos en este orden y capturar la consola donde se vea cada resultado:

```powershell
git status
git switch -c feature/responsive-layout
git add index.html reportar.html rescates.html ui-kit.html style.css README.md docs/GUIA_EVIDENCIAS_ACTIVIDAD6.md
git commit -m "feat: implementar layout responsivo del sistema"
git push -u origin feature/responsive-layout
```

Si la rama ya existe localmente, usar `git switch feature/responsive-layout` en lugar de crearla otra vez.

## 4. Verificación final
- Abrir el repositorio público de GitHub y comprobar que aparezca la rama `feature/responsive-layout`.
- Capturar la página de GitHub mostrando la rama y los archivos publicados.
- Verificar que el enlace público del repositorio abra correctamente.

## Importante
No se deben inventar ni editar capturas para aparentar ejecuciones. El PDF debe contener las imágenes reales tomadas durante las pruebas y la publicación desde el entorno local.
