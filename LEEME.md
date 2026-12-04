# Atlas educativo de tetraedrita · UNA Puno

## Abrir sin instalación
1. Extraiga el ZIP en una carpeta. Abra `index.html` en su navegador (Chrome, Edge, Firefox o Safari).
2. Los visores, filtros, evaluación y generador QR se ejecutan localmente. Las fotografías y el escudo se enlazan desde Wikimedia Commons y el mapa base desde OpenStreetMap/Leaflet; requieren Internet. Si Leaflet no carga, se ofrece un gráfico de coordenadas con marcadores seleccionables.
3. La versión `Tetraedrita_UNA.html` entregada aparte contiene el CSS, JavaScript y generador QR en un solo archivo. Puede compartirla por correo o mensajería como archivo, pero no constituye una URL pública.

## Publicación gratuita con GitHub Pages
1. Inicie sesión en https://github.com/ y cree un repositorio **público**, por ejemplo `tetraedrita`.
2. Suba `index.html`, `styles.css`, `data.js`, `app.js` y la carpeta `assets` a la raíz del repositorio. Puede subir también `LEEME.md` y `ficha.html`. No suba el ZIP sin extraerlo.
3. Abra Settings > Pages > Build and deployment > Deploy from a branch. Seleccione `main` y `/ (root)` y guarde.
4. Cuando GitHub muestre la dirección publicada, ábrala desde otro dispositivo y compruebe la galería, el mapa y los visores. También puede usar Netlify Drop (https://app.netlify.com/drop), cargando la carpeta extraída; el servicio puede requerir una cuenta del propietario.
5. En la sección QR introduzca la URL HTTPS pública real. Pulse Preparar QR y descargue PNG o SVG. Compruebe el código con la cámara de otro celular antes de imprimir. No se ha publicado el sitio ni se ha emitido un QR definitivo en esta entrega.

## Edición
- `index.html`: secciones científicas, textos y controles.
- `styles.css`: aspecto, diseño adaptable y ficha para impresión.
- `data.js`: propiedades, referencias, especies, localidades, fotos y preguntas.
- `app.js`: interacción, proyección geométrica 3D Canvas, filtros, mapa, evaluación, QR.
- `assets/images.js`: manifiesto de imágenes y enlaces directos a Wikimedia Commons.
- `assets/qr.js`: algoritmo QR de Kazuhiko Arase, MIT, con licencia adjunta.
- `ficha.html`: versión estática e imprimible de la ficha mineralógica.

## Alcance y verificación
Se comprobaron sintaxis JS y funcionamiento de los controles principales en Chromium sin acceso de red, incluidos filtros, cuestionario, visores, mapa alternativo y modo oscuro; se comprobó el ancho adaptable a 390 px y se decodificó un QR de prueba. No se verificó en Safari/Firefox/Edge reales, ni la descarga efectiva de fotos y teselas en el navegador porque el entorno no dispone de acceso externo. Las 16 fotografías enlazadas tienen páginas originales con créditos; no se han copiado sus bytes al ZIP. El escudo procede de una copia identificada en Wikimedia Commons, no de una descarga oficial directa. Las coordenadas de algunos yacimientos son aproximadas y se indica en el texto. No hay fotografías verificadas de todas las minas; las micrografías y fotos comparativas se enlazan a sus fuentes. El visor usa Canvas 2D con proyección matemática 3D en lugar de Three.js/WebGL para funcionar sin bibliotecas remotas. Los átomos representan un prototipo idealizado con coordenadas aproximadas y no un CIF experimental. El inventario IMA se centra en siete especies del subgrupo y ejemplos del grupo amplio; no pretende ser un catálogo exhaustivo al día. Consulte las referencias originales antes de emplear datos en investigación cuantitativa.
