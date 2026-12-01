# Web personal de Michel Soler Reyes

Página única en HTML, CSS y JavaScript sin dependencias. Se publica en Vercel (proyecto `personalwebsite`).

- `index.html`: toda la web.
- `vercel.json`: URLs limpias.

Para verla en local: abrir `index.html` en el navegador o `python3 -m http.server` en esta carpeta.

## CV

- `cv/cv.html` es la fuente del CV. Para cambiarlo, edita ese archivo y genera el PDF con Chrome:
  `"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --no-pdf-header-footer --virtual-time-budget=8000 --print-to-pdf=assets/CV-Michel-Soler-Reyes.pdf "file://$PWD/cv/cv.html"`
- `assets/CV-Michel-Soler-Reyes.pdf` es el que se descarga desde la web.
