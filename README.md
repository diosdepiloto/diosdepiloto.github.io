# diosdepiloto · web

Tarjeta de **https://diosdepiloto.github.io**: los juegos de itch.io, Copa a Copa, el canal de YouTube y lo que está en desarrollo.

- Todo está en `index.html` (estilos y el poco JavaScript que hay van dentro). Cada tarjeta es un `<details>`: al tocarla se despliega con la información, las capturas y los enlaces, y se cierra la que estuviera abierta.
- Imágenes en `img/`: la moneda y el banner son los del canal de YouTube; las capturas salen de cada juego o web. Al añadir un juego, copia un bloque `<details class="item">` y cambia textos, imágenes y enlaces.
- Copa a Copa vive en su propio repositorio (`diosdepiloto/copa-a-copa`) y se publica en `/copa-a-copa/`.
- Sin dependencias: no carga nada de otras webs.

## Licencia

- **Código** (HTML, CSS, JavaScript y scripts): software libre bajo la [GNU General Public License, versión 3 o posterior](LICENSE). Puedes usarlo, estudiarlo, modificarlo y compartirlo; si distribuyes una versión modificada, también debe ser software libre con su código disponible.
- **Contenido** (textos, imágenes, logotipos, la moneda Good Luck, los juegos y el nombre diosdepiloto): © 2026 diosdepiloto, todos los derechos reservados. No está incluido en la licencia del código.

Lo de terceros conserva su propia licencia:

- Las imágenes de Brawl Stars son © Supercell y se usan según su [Política de contenido de fans](https://www.supercell.com/fan-content-policy).
