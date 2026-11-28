# Curso virtual: Igualdad de género

Sitio estático en HTML, CSS y JavaScript, preparado para GitHub Pages.

## Publicar en GitHub Pages

1. Descarga y descomprime el ZIP.
2. Crea un repositorio nuevo en GitHub (por ejemplo, `curso-igualdad-genero`).
3. Sube **el contenido** de esta carpeta al nivel raíz del repositorio. `index.html` debe quedar en la raíz, no dentro de otra carpeta.
4. En GitHub abre **Settings → Pages**.
5. En **Build and deployment**, selecciona **Deploy from a branch**.
6. Selecciona la rama `main` y la carpeta `/(root)`, y pulsa **Save**.
7. Espera a que GitHub Pages publique el sitio. La dirección aparecerá en esa misma sección.

## Archivos

- `index.html`: página principal y contenidos del curso.
- `styles.css`: estilos responsive.
- `script.js`: menú móvil.
- `quiz.html`, `quiz.css`, `quiz.js`, `questions.js`: práctica interactiva con 10 preguntas aleatorias del banco de 20.
- `PROMPT_PARA_CREAR_WEB.txt`: prompt maestro para reutilizar o solicitar una nueva versión del sitio.

## Importante sobre la práctica

La práctica interactiva guarda el número de intentos en `localStorage` del navegador. No es un sistema seguro de evaluación, no sincroniza información con el docente y no reemplaza la evaluación oficial en Moodle. Los intentos pueden reiniciarse si se borra el almacenamiento local o se cambia de navegador/dispositivo.

## Personalización

Edita `index.html` para cambiar textos o enlaces, y `styles.css` para ajustar colores y presentación. Mantén las rutas relativas para conservar la compatibilidad con GitHub Pages.


## Juego interactivo de Genially

- `juego-genially/index.html`: página que incorpora el juego.
- `juego-genially/README.md`: instrucciones para publicar y compartir el recurso.
- Desde la página principal, utiliza el enlace **Juego interactivo** para abrirlo.
