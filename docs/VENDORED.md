# Bibliotecas de visor incorporadas

> Nota de crédito: TodoVisor es una adaptación en español de
> [Gander](https://github.com/mokshablr/gander) (MIT, de Arjun Maniyani).
> La selección de bibliotecas, los parches y las decisiones técnicas que se
> describen en este documento vienen del trabajo del proyecto original, no
> de TodoVisor; aquí se conservan tal cual, traducidos. Por la misma razón,
> los números de issue que se citan sin otro nombre (por ejemplo, el issue
> #21) y las versiones de la app citadas junto a ellos son del proyecto
> original, no de TodoVisor, y algunos nombres internos heredados
> —como el paquete `com.arjun.gander` o las marcas en el código parcheado—
> siguen diciendo «gander» a propósito: renombrarlos rompería referencias
> reales.

TodoVisor muestra formatos de Office, Markdown y hojas de cálculo con
bibliotecas JavaScript de código abierto incluidas bajo
`app/src/main/assets/viewer/lib/`. Están incorporadas en el repositorio
(vendored, no se descargan en tiempo de ejecución) porque la app no tiene
ningún acceso a la red.

`scripts/fetch-viewer-libs.sh` vuelve a descargar cada archivo de abajo
desde su proyecto de origen (upstream).

Esta tabla es el registro de procedencia. El aviso que *se distribuye* es
`app/src/main/assets/licences.md`, al que se llega desde el diálogo
«Acerca de» de la app, y lleva los textos completos de las licencias
porque Apache-2.0 §4(a) y las cláusulas de aviso de MIT y BSD exigen que
viajen con el binario en lugar de quedarse en un repositorio. Añadir,
retirar o actualizar una biblioteca aquí significa editar ese archivo en
el mismo commit.

| Archivo | Proyecto | Versión | Licencia | Proyecto de origen |
| --- | --- | --- | --- | --- |
| `pdf.min.mjs` | pdf.js (compilación legacy) | 6.5.438 | Apache-2.0 | https://github.com/mozilla/pdf.js |
| `pdf.worker.min.mjs` | worker de pdf.js (compilación legacy) | 6.5.438 | Apache-2.0 | https://github.com/mozilla/pdf.js |
| `cmaps/` (169 archivos) | recursos CMap de Adobe, redistribuidos por pdf.js | 1990-2009, vía pdf.js 6.5.438 | BSD-3-Clause | https://github.com/adobe-type-tools/cmap-resources |
| `wasm/openjpeg.wasm` | OpenJPEG, compilado y redistribuido por pdf.js | vía pdf.js 6.5.438 | BSD-2-Clause | https://github.com/uclouvain/openjpeg |
| `wasm/jbig2.wasm` | decodificador JBIG2 de PDFium, compilado y redistribuido por pdf.js | vía pdf.js 6.5.438 | BSD-3-Clause and Apache-2.0 | https://pdfium.googlesource.com/pdfium/ |
| `wasm/LICENSE_*` (4 archivos) | textos de licencia de los dos decodificadores de arriba | vía pdf.js 6.5.438 | ver arriba | https://github.com/mozilla/pdf.js |
| `jszip3.min.js` | JSZip | 3.10.1 | MIT or GPL-3.0 dual | https://github.com/Stuk/jszip |
| `docx-preview.min.js` | docx-preview | 0.4.1 | Apache-2.0 | https://github.com/VolodymyrBaydalka/docxjs |
| `xlsx.full.min.js` | SheetJS Community Edition | 0.20.3 | Apache-2.0 | https://git.sheetjs.com/sheetjs/sheetjs |
| `marked.umd.js` | marked | 18.1.1 | MIT | https://github.com/markedjs/marked |
| `purify.min.js` | DOMPurify | 3.4.17 | Apache-2.0 or MPL-2.0 dual | https://github.com/cure53/DOMPurify |
| `katex/katex.min.js`, `katex/katex.min.css` | KaTeX | 0.19.1 | MIT | https://github.com/KaTeX/KaTeX |
| `katex/fonts/` (12 de 20 archivos) | fuentes de KaTeX | 0.19.1 | SIL OFL 1.1 | https://github.com/KaTeX/katex-fonts |
| `pptx/pptxjs.js` | PPTXjs | 1.21.1, con cinco cambios (abajo) | MIT | https://github.com/meshesha/PPTXjs |
| `pptx/divs2slides.js` | divs2slides (PPTXjs) | 1.3.2 | MIT | https://github.com/meshesha/PPTXjs |
| `pptx/filereader.js` | FileReader.js (paquete de PPTXjs) | 0.99 | MIT | https://github.com/meshesha/PPTXjs |
| `pptx/jquery.min.js` | jQuery | 1.11.3 | MIT | https://github.com/jquery/jquery |
| `pptx/jszip2.min.js` | JSZip 2 (paquete de PPTXjs) | 2.4.0 | MIT or GPL-3.0 dual | https://github.com/meshesha/PPTXjs |
| `pptx/d3.min.js` | D3 | 3.5.10 | BSD-3-Clause | https://github.com/d3/d3 |
| `pptx/nv.d3.min.js` | NVD3 | 1.8.1-dev | Apache-2.0 | https://github.com/novus/nvd3 |
| `pptx/pptxjs.css`, `pptx/nv.d3.min.css` | estilos de PPTXjs / NVD3 | ver arriba | ver arriba | ver arriba |

## Las tablas CMap

`cmaps/` son 1.2 MB de las tablas CMap predefinidas de Adobe, que pdf.js
carga desde los assets según las necesita. No son un adorno opcional: un
PDF que usa una fuente CJK sin incrustarla no trae ninguna asignación de
glifos propia y en su lugar nombra una codificación como `UniGB-UCS2-H`, y
sin la tabla correspondiente pdf.js no puede resolver sus códigos de
carácter.

Lo que hace que valga su peso es cómo falla. No hay error, ni excepción,
ni cuadritos de sustitución; el texto se descarta tanto del canvas como de
la capa de texto, así que la página se dibuja con aspecto de terminada
mientras faltan párrafos enteros. Ese fue el issue #21, reportado contra
la 1.13 como «all Chinese text is missing» («falta todo el texto en
chino»).

Mantenlas en la misma versión que la compilación de arriba. Quitar el
directorio para ahorrar espacio, o recortarlo a las codificaciones que
parezcan actuales, reabre el fallo en silencio para todo lo que se haya
recortado.

## Los decodificadores de imagen en wasm

`wasm/` guarda los dos decodificadores de imagen que pdf.js mantiene en
WebAssembly en lugar de en su paquete. Desde pdf.js 4, el decodificador
de JPEG 2000 (`openjpeg.wasm`, 221 KB) y el de JBIG2 (`jbig2.wasm`,
104 KB) los descarga el worker en el momento en que se encuentra una
imagen que necesita uno, y la opción `wasmUrl` en `pdf.mjs` es la única
manera de decirle dónde están.

Fallan exactamente igual que los CMap. El worker avisa por la consola, no
devuelve nada, y la imagen queda fuera de la página: sin error, sin
marcador de posición y sin ningún hueco que parezca otra cosa que el
propio diseño del documento. Ese fue el issue #24, reportado contra la
1.15 como «some PDFs not showing images» («algunos PDF no muestran las
imágenes»), donde la muestra era un libro cuyas 190 imágenes eran 186 en
JPEG 2000.

Los sustitutos en JS puro que el proyecto de origen distribuye junto a
ellos no se incorporan a propósito. Son la ruta cara, no la barata:
`openjpeg_nowasm_fallback.js` por sí solo pesa 452 KB, más que los dos
binarios juntos.

`qcms_bg.wasm`, que pdf.js usa para los espacios de color ICCBased,
**no** está aquí a propósito. Depende de `useWorkerFetch` de pdf.js, que
además exige que `standardFontDataUrl` esté definido, y ninguna de las
dos cosas está conectada; distribuir solo el binario añadiría peso al que
nada podría llegar. Conectar ICC es un trabajo aparte.

**Las licencias.** Ninguno de los dos binarios es copyleft.
`openjpeg.wasm` es BSD-2-Clause (UCLouvain y colaboradores).
`jbig2.wasm` está compilado desde el decodificador de **PDFium**, no
desde el jbig2dec de Artifex como sugiere el nombre, y `LICENSE_JBIG2`
lleva el aviso BSD-3-Clause de PDFium seguido del texto de Apache-2.0.
Los avisos propios de Mozilla para sus envolturas son los dos archivos
`LICENSE_PDFJS_*`. Los cuatro son licencias de atribución cuyos avisos
tienen que viajar con los binarios, y por eso se descargan en `wasm/`
junto a ellos y se repiten en `app/src/main/assets/licences.md`.

## Los mínimos de Word y Markdown

`docx.html` y `md.html` muestran la misma tarjeta que `pdf.html` cuando
el WebView es demasiado viejo para la biblioteca que los dibuja: por
debajo de Chromium 80 para docx-preview y de 93 para marked, que son
`DOCX_PREVIEW_MIN_CHROMIUM_MAJOR` y `MARKED_MIN_CHROMIUM_MAJOR` en
`app/src/main/java/com/arjun/gander/WebViewFloor.kt` (ruta interna
heredada del proyecto original). Hasta el issue #31 no tenían mínimo, y
en WebView 64 un .docx decía "docx is not defined" y un .md "marked is
not defined".

Ninguna de las dos bibliotecas publica un mínimo, así que ambos números
son mediciones, y una medición es de un solo archivo. `VendoredLibsTest`
fija el SHA-256 de cada archivo que cargan las dos páginas, incluidos
JSZip, DOMPurify y KaTeX, y falla cuando una nueva descarga cambia uno,
algo que las descargas de la versión más nueva dentro de la mayor, en el
caso de marked y DOMPurify, hacen probable. Mide el archivo nuevo antes
de actualizar su huella:

    node scripts/js-floor.mjs app/src/main/assets/viewer/lib/marked.umd.js

Lista cada construcción más nueva que ES2015 con el Chromium que la
incluyó, lo cual es exacto, y los nombres de tiempo de ejecución más
nuevos que el archivo menciona, que son solo candidatos: un nombre en el
archivo no es una llamada que haga cada documento. El `Object.hasOwn` de
marked es uno que sí cuenta: su comprobación de un enlace de referencia
se ejecuta sobre cualquier texto que lleve un corchete, algo tan simple
como "see [1]", y por eso su mínimo es 93 en lugar del 84 que daría solo
su sintaxis. JSZip y DOMPurify se analizan como ES2015 y buscan nombres
más nuevos solo detrás de comprobaciones `typeof`, así que hoy ninguno
de los dos fija un mínimo, y KaTeX se analiza desde Chromium 51.

## KaTeX

KaTeX dibuja las fórmulas de un archivo Markdown (issue #83).
`md-math.js` lo carga solo para un archivo que tiene alguna, así que el
resto del Markdown no paga nada por él en tiempo de ejecución.

Se distribuyen doce de sus veinte fuentes: Main, Math, AMS, Caligraphic
y las cuatro fuentes Size, que cubren la notación común, los paréntesis
estirados y las raíces. Las letras Fraktur, script, sans-serif y de
máquina de escribir (`\mathfrak`, `\mathscr`, `\mathsf`, `\mathtt`) caen
a la fuente propia de la página. Distribuir las otras ocho cuesta 124 KB
más.

Las fuentes están bajo la SIL OFL 1.1, como dice el campo de licencia de
cada archivo, aunque el archivo LICENSE del repositorio katex-fonts es
MIT. Derivan de las fuentes de MathJax, así que `licences.md` sigue a
los archivos y lleva la OFL.

Temml, que entrega el TeX al MathML propio del WebView, se midió y no se
tomó (decisión heredada del proyecto original). Android no distribuye
ninguna fuente con una tabla MATH de OpenType, así que sin una los
paréntesis no se estiran y los índices quedan mal puestos, y una fuente
matemática recortada para cubrir la notación común pesa 240 KB, tanto
como las fuentes de KaTeX. Además necesita Chromium 109, donde KaTeX se
analiza desde el 51.

## Antes de actualizar docx-preview

docx-preview se queda tal como lo distribuye su proyecto de origen, así
que `docx.js`, `docx-pages.js` y `docx-lines.js` lo cambian desde fuera,
a través de la opción `h`, a la que llama como método propio del
renderizador. (Esos ajustes vienen del proyecto original.) Desde ahí
reemplazan catorce métodos del renderizador por nombre: `renderRun`
(fragmentos en subíndice dibujados dos veces, docxjs#233, y los campos de
número de página), `splitBySection`, `groupByPageBreaks`,
`createPageElement`, `renderHeaderFooter`, `renderParagraph` y
`renderTableRow` (las páginas propias de Word, issue #47), `renderText` y
`createSectionContent` (páginas medidas, issue #55), `refreshTabStops`
(las tabulaciones se alinean cuando la app lo indica, no con el
temporizador de docx-preview, con la página maquetada una vez por cada
tabulación que tenga un párrafo en lugar de una vez por tabulación, y de
nuevo, tabulación a tabulación, para los párrafos que un elemento
flotante movió), `renderFootnoteReference` y `renderNotes` (notas al pie
numeradas a lo largo del documento, cada una listada una vez),
`styleToString` (las líneas como las pone Word) y `renderTableCell` (una
celda cuya dirección de texto es `lrTb`, el texto corriente de Word de
izquierda a derecha, dibujada de lado). Llaman a dos más tal cual están:
`findStyle`, para el estilo de un párrafo y los estilos en los que está
`basedOn`, e `isPageBreakSection`, para saber si una sección continua
aun así empieza una página. Los nombres sobreviven a la minificación.
Comprueba que cada uno sigue existiendo en un archivo nuevo, con los
mismos argumentos, antes de actualizar.

Después lee los cambios del proyecto de origen método por método.
`splitBySection`, `groupByPageBreaks` y `refreshTabStops` se reemplazan
enteros y nunca llaman a los del proyecto de origen, así que una
corrección dentro de ellos nunca llega a la app: la corrección de la
0.4.1 para el «salto de página antes» propio de un párrafo fue una, y
`splitPieces` en `docx-pages.js` ya hacía lo mismo. Los otros once sí
llaman a los del proyecto de origen, así que una corrección dentro de
ellos sí llega: la corrección de la 0.4.1 en `renderHeaderFooter`, que
dibuja el encabezado propio de una página par solo cuando el archivo
pide páginas pares e impares distintas, fue una.

La pasada de tabulaciones es la del proyecto de origen, copiada.
`vwTabPlan` y `vwSetTab` en `docx-pages.js` son su `updateTabStop`
(minificado como `We`), cortado donde deja de leer y empieza a escribir,
y `vwPointsPerPixel` es la sonda con la que su pasada mide los puntos,
así que un cambio que el proyecto de origen haga en cómo se alinea una
tabulación hay que copiarlo a mano. La copia hace un cambio: una
tabulación derecha o centrada sin nada dibujado después, como al final de
una línea de un índice, se coloca desde su propio extremo y nunca más
estrecha que nada, donde el proyecto de origen leía el rango vacío que la
seguía como una caja en el borde izquierdo de la página y dibujaba la
tabulación más allá de su línea. La copia también lee en otro orden: el
proyecto de origen lee cada tabulación después de fijar todas las que la
preceden, mientras que `vwLineUpTabs` lee una tabulación de cada párrafo
antes de que ninguna se mueva, así que donde la página tiene un elemento
flotante, junto al cual el crecimiento de un párrafo mueve las líneas que
están debajo, lee la página una vez más después de sus rondas y alinea
los párrafos que el flotante movió de uno en uno, tal como los lee el
proyecto de origen. El reemplazo lee el `currentTabs` del renderizador,
cada uno con su `span` y los `stops` de su párrafo, y de cada stop su
`position`, su `leader` y su `style`, y también `defaultTabSize`, y
encuentra lo que el proyecto de origen hace flotar por el `float` en
línea que pone en un dibujo anclado, una letra capital y una tabla
flotante. `test_docx_pages.py` falla si la copia y la pasada del proyecto
de origen alinean de forma distinta las demás tabulaciones de un
archivo, también junto a un flotante.

Dos de ellos se apoyan en cómo funciona por dentro el trabajo del
proyecto de origen. `renderNotes(ids, map)` lista las notas de `ids` que
`map` contiene, en ese orden, devuelve la lista para que quien lo llama
la añada, y distingue las notas al pie de las notas finales porque `map`
sea el `footnoteMap` del renderizador. Y `vwPages.pageRoom` llama él
mismo a `createPageElement` y a `renderHeaderFooter`, con el `className`
del renderizador, para dibujar una página fuera de la vista y medir el
espacio que deja.

`docx-lines.js` también reescribe los objetos de estilo que `h` recibe
para `p` y `span`, así que lee las tres formas que `parseSpacing`
escribe para `line-height`: un número a secas para "auto",
`calc(100% + <length>)` para "atLeast" y una longitud para "exact". Lee
las fuentes del tema desde las propiedades `--docx-<name>-font` que
escribe `renderTheme`, el `runProps.fontSize` de la marca de párrafo, y
la clase que `processStyleName` le da a un estilo, `docx_` y su id.
`docx.js` dibuja a través de `parseAsync` y `renderDocument`, las dos
mitades de `renderAsync`, con `keepOrigin` activado, para que
`docx-lines.js` lea `contextualSpacing` desde el `_xmlDocument` de la
parte de estilos en lugar de analizar `styles.xml` otra vez, y después
limpia el de cada parte en `document.parts`. `test_docx_lines.py` falla
si cualquiera de estas cosas cambia de forma.

También leen las formas del documento analizado: un salto cuyo `break`
es `"lastRenderedPageBreak"`, el `fieldRun` de un fragmento con hijos
`complexField` (por `charType`) e `instruction`, el `sectionProps`, el
`styleName`, el `pageBreakBefore`, el `keepNext` y el `keepLines` de un
párrafo, el `paragraphProps` y el `basedOn` de un estilo, el `type` de
una sección, sus `headerRefs` y `footerRefs` (cada uno por su `type`),
`pageNumber.start`, `pageNumber.format` y `columns.numberOfColumns`, el
`isHeader` de una fila, que es null para el `<w:tblHeader/>` de Word, y
el número de páginas que Word guardó,
`document.extendedPropsPart.props.pages`. Para las páginas medidas,
`vwNumberModel` recorre `documentPart.body` por el `type` y los
`children` de cada nodo, y `vwAddTurns` escribe en el documento
analizado, antes de que se dibuje otra vez, fragmentos que contienen ese
salto, así que docx-preview tiene que dibujar nodos que no analizó. El
resto de un párrafo que una página corta en dos recibe un `className`,
que docx-preview dibuja como su clase. `test_docx_pages.py` falla si las
páginas dejan de dividirse o de numerarse, o si un archivo que no pide
páginas pares e impares distintas muestra su encabezado de página par.
Una vez que el proyecto de origen publique la corrección de #233
(PR #234), `drawRunsOnce` podrá irse.

La impresión se apoya en cómo docx-preview maqueta una página.
`renderHeaderFooter` pone el pie en el margen inferior con un
`margin-bottom` negativo, `calc(<footer> - <bottom>)` a partir de los
`pageMargins` de la sección, y la hoja de estilos propia de docx-preview
hace de cada página una columna flex cuyo `article` tiene
`margin-bottom: auto`, lo que mantiene el pie al pie de la página.
`vwPrintFooters` en `docx.js` lee ese margen para darle a la página, al
imprimir, la parte de su margen inferior hasta la que llega el pie.
`test_print.py` falla si una página de Word con pie se imprime en dos
hojas, o si su pie se mueve al imprimir.

`test_docx.py` falla si una celda puesta en `lrTb` se dibuja vertical, o
si una celda puesta en `tbRl` o `btLr` no se dibuja así.
`drawLrTbAcross` podrá irse cuando una versión lea `lrTb` como texto
horizontal; la 0.4.1, que es el c533f38 del proyecto de origen (21 de
septiembre de 2026), todavía lo lee como vertical.

## Los cinco cambios de PPTXjs

`pptx/pptxjs.js` es la 1.21.1 del proyecto de origen con cinco cambios,
todos en `scripts/pptxjs.patch`, que `fetch-viewer-libs.sh` aplica
después de cada descarga, deteniéndose si el archivo del proyecto de
origen se ha movido debajo de él. (Esos cinco cambios son trabajo del
proyecto original, heredado aquí tal cual.) Todo lo demás se sigue
arreglando desde fuera, en `pptx.js`, cuando el paquete se abre.

El primero son dos catch añadidos para el issue #48, cada uno marcado
`Gander, #48` (marca interna heredada en el código parcheado). Uno está
en `processNodesInSlide`, por donde pasa cada forma, incluidos los
miembros de un grupo y los de un diseño o un patrón; el otro está
alrededor de cada gráfico que nv.d3 dibuja una vez construidas las
diapositivas. Una forma o un gráfico con el que PPTXjs lanza una
excepción se deja fuera y se dibuja el resto de la presentación, donde la
excepción ponía la tarjeta de error en lugar de cada diapositiva, y
`window.vwLeftOut` lista lo que quedó fuera. El primer catch conserva el
lugar de la forma como un bloque vacío marcado con lo que era
(`missingPlace`), y el segundo marca la caja propia del gráfico, para que
`pptx.js` pueda poner ahí una caja que diga qué falta. `test_pptx.py`
falla si cualquiera de los dos catch desaparece, o cualquiera de las dos
marcas.

El segundo, marcado `Gander:` (marca interna heredada), es
`base64ArrayBuffer`, que escribe cada imagen como el texto de una URL
data:. El proyecto de origen añadía cuatro caracteres cada vez, así que
cada imagen se convertía en una cadena de textos cortos, y PPTXjs guarda
las imágenes de cada diapositiva antes de dibujar ninguna. Una
presentación de fotos necesitaba entonces muchas veces el tamaño de sus
imágenes en memoria, y el visor se cerraba en teléfonos con poca. La
versión heredada del proyecto original entrega los bytes a `btoa` en
trozos de 32 KB y devuelve el mismo texto. `test_pptx.py` comprueba ese
texto contra el base64 de Python, y abre una presentación de fotos bajo
un heap de JavaScript pequeño.

El tercero, marcado `Gander, #86` (marca interna heredada), está en cómo
se dibujan los gráficos circulares. El proyecto de origen no dibujaba
ningún gráfico de anillo, y nombraba las porciones de un circular por sus
números en los colores propios de nv.d3. Ahora un anillo va al circular
de nv.d3 con su hueco, y ambos se nombran por sus categorías, con las
entidades del XML vueltas a convertir en texto. `vwSlices` le da a cada
porción el relleno que le da la presentación, y si no, los acentos del
tema por turnos, como hace Office, y las etiquetas que pide el gráfico:
porcentajes, valores, nombres o ninguna. `test_pptx.py` comprueba
nombres, rellenos, huecos y etiquetas en `slices.pptx`.

El cuarto, marcado `Gander:` (marca interna heredada), está en
`genTextBody`. PPTXjs reúne los fragmentos de un párrafo y después sus
campos, como un número de diapositiva, y los volvía a poner en el orden
del párrafo solo cuando el párrafo tenía un salto de línea, así que un
campo quedaba después de las palabras que lo siguen: "Page 1 of 2" se
dibujaba "Page  of 21". Ahora los fragmentos y los campos siempre se
ponen en orden. `test_pptx.py` comprueba `slide-numbers.pptx`.

El quinto, marcado `Gander:` (marca interna heredada), está en
`getFontType`. El nombre de fuente de un fragmento entra en un atributo
`style` entre comillas tal como lo da la presentación, así que un nombre
preparado a propósito podría cerrar el atributo y añadir marcado o
estilos propios. Ahora el nombre conserva solo letras, dígitos, espacios,
puntos y guiones. `test_pptx.py` abre una presentación cuyo nombre de
fuente lo intenta.

El `js/dingbat.js` del proyecto de origen no se distribuye. PPTXjs busca
una viñeta de Wingdings 2 o 3 en su global `dingbat_unicode` y lanza una
excepción cuando no lo hay, y muchos de los caracteres que da la tabla
del proyecto de origen son de los que un teléfono no tiene glifo.
`pptx.js` hace esa tabla desde `symbol-fonts.js` en su lugar, y como
reescribe esas viñetas cuando el paquete se abre, solo una parte que
DOMParser no puede leer llega todavía hasta ella.

El archivo conserva los saltos de línea de Windows del proyecto de
origen, y el parche también. Un script que lo reescriba con los de Unix,
como hace el modo de texto de Python, deja a git mostrando cada línea
como cambiada.

## Antes de actualizar pdf.js

`pdf.html` es el único visor que se carga como módulo ES, y un módulo que
el WebView no puede analizar nunca se ejecuta, así que la página no tiene
manera de reportar el problema desde dentro de sí misma. Eso hace que el
mínimo de Chromium sea un hecho que hay que comprobar, y no una
preferencia.

- La compilación legacy de la 6.5.438 admite **Chromium 125 y más
  nuevo**: pdf.js 6.0 fijó ese mínimo en el PR 21152, el mismo número que
  las preguntas frecuentes daban para la 5.7.284. Ese número es
  `PDFJS_MIN_CHROMIUM_MAJOR` en
  `app/src/main/java/com/arjun/gander/WebViewFloor.kt` (ruta interna
  heredada), comparado contra el WebView que esté realmente en uso. Por
  debajo de él, `pdfRoute`, en el mismo archivo, manda un PDF a la vista
  simple, dibujada por el `PdfRenderer` propio de Android en un proceso
  aislado, donde el WebView no se puede actualizar. En los demás casos,
  `pdf.html` muestra una tarjeta que explica que Android System WebView
  necesita actualizarse, con un botón para la vista simple desde Android
  9, en lugar de cargar el renderizador.
- **Cada página del visor se ejecuta bajo la Content Security Policy de
  `ViewerPolicy.kt`.** No permite eval ni ningún fetch fuera del host
  propio de la página, y permite WebAssembly, que el worker compila para
  sus decodificadores de JPEG 2000 y JBIG2 y para cada función PostScript
  que lleve un PDF. Una versión nueva que necesite cualquier otra cosa se
  rechaza en silencio: el navegador lo reporta y la página sigue sin
  ella. Las pruebas del visor fallan ante cualquier reporte así de una
  página, pero el worker toma su política de la cabecera que envía
  ViewerActivity, que el servidor de pruebas no envía, así que solo las
  pruebas en dispositivo ven lo que se le rechaza al worker.
- **Chromium 138 es el techo en Android 8.0, 8.1 y 9.0.** Chromium 139
  exige Android 10, así que esas versiones nunca recibirán un WebView más
  nuevo, y el minSdk aquí es 26. Una versión de pdf.js que necesite más de
  138, por tanto, no se degrada en las API 26 a 28: ahí pone fin a pdf.js.
  Android 9 se quedaría con la vista simple, y Android 8, que no tiene
  ninguna, sin PDF en absoluto. Comprueba primero el mínimo de la versión
  nueva: si está por encima de 138, esto es una decisión sobre esos
  teléfonos, no una subida de versión, y `pdfRoute` tendría que tratarlos
  como bloqueados.

- **El CSS de la capa de texto en `pdf.html` es un contrato, y falla en
  silencio.** pdf.js escribe solo `left`, `top`, `font-family` y tres
  propiedades personalizadas en cada span: `--font-height`, `--scale-x` y
  `--rotate`. Nunca escribe `font-size` ni `transform`; la hoja de
  estilos tiene que convertir esas propiedades en ambas cosas, y el
  gancho de escala en la 6.5.438 es `--total-scale-factor` (el más viejo
  `--scale-factor` no se lee). Equivócate en cualquiera de ellas y nada
  lanza una excepción y nada se ve roto, porque el texto es transparente
  y la imagen que hay debajo sigue siendo correcta. Se nota solo como una
  selección que cubre las palabras equivocadas o un resaltado de búsqueda
  que se queda corto respecto a la palabra que encontró. Las reglas del
  proyecto de origen están en `web/pdf_viewer.css` de la misma versión;
  compara el bloque `.textLayer` contra el de `pdf.html` en cualquier
  actualización.

- **La fuente de la capa de texto es un segundo contrato, y falla de la
  misma manera silenciosa.** `pdf.mjs` reescribe
  `textContent.styles[key].fontFamily` a la cara incrustada propia del PDF
  a medida que pasan los trozos, así que pdf.js mide cada fragmento en la
  tipografía en la que se compuso la página en lugar de en una genérica.
  (Ese ajuste también viene del proyecto original.) Sin él, `--scale-x`
  corrige el ancho total de un fragmento y deja mal cada posición de
  carácter dentro de él, lo que es un resaltado de búsqueda que aterriza
  corto. Cinco cosas de la 6.5.438 hacen que funcione, y ninguna es una
  API documentada:
  - `textContent.styles` está indexado por `font.loadedName`, y
    `item.fontName` es esa misma clave, así que la correspondencia es
    directa y no una búsqueda.
  - Las caras incrustadas se registran como
    `new FontFace(font.loadedName, font.data, {})`, esperadas dentro de
    `page.render()`. `pdf.mjs` construye la capa de texto solo después de
    que el dibujo del canvas se resuelve, que es lo que hace que la cara
    esté presente.
  - Los espacios de nombres son disjuntos: las fuentes incrustadas son
    `g_d<n>_f<n>`, las fuentes del sistema sustituidas `g_d<n>_s<n>`, los
    fallos `g_font_error`. Eso es lo que hace que la prueba de
    `document.fonts` sea exacta y no una conjetura, y lo que mantiene a un
    documento sin incrustar comportándose como antes.
  - `adjustMapping()` reasigna cada glifo a una zona de uso privado para
    el canvas, pero también lleva un `toUnicodeExtraMap` que
    `createCmapTable()` escribe en el mismo cmap. Ese segundo conjunto de
    entradas es la única razón por la que la cara puede dibujar el Unicode
    de la capa de texto. Si desaparece, esto deja de funcionar y nada lo
    dice.
  - La fuente reconstruida no conserva `GSUB`, `GPOS` ni `kern`, así que
    el navegador no aplica ligaduras ni interletraje y maqueta un
    fragmento sobre los avances pelados de `hmtx`, el modelo que usó el
    propio PDF. No añadas `font-kerning` ni `font-variant-ligatures`:
    pdf.js mide en un canvas a cuyos ajustes la hoja de estilos no puede
    llegar, así que desactivar el modelado solo de un lado
    desincronizaría la medición respecto a la pintura.

  El proyecto de origen propuso la misma idea como PR #19230 y la rechazó,
  con el argumento de que se rompe para las fuentes no incrustadas y de
  que una cara no tiene por qué llevar cada glifo. Ambas cosas se
  responden aquí comprobando `document.fonts` del lado de la pantalla en
  lugar de afirmar el nombre en el worker, y manteniendo la genérica
  detrás de la cara como un sustituto real. Lee ese PR antes de deshacer
  esto, no en lugar de esta nota.

- **Las coordenadas de imagen del modo noche son un tercer contrato de la
  misma forma.** El modo noche invierte el mapa de bits de una página ya
  terminada y recorta las fotografías fuera de la pasada, para que se
  queden tal como se imprimieron. Dónde están las fotografías sale de
  `page.imageCoordinates`, que se rellena cuando se pide un dibujo con
  `recordImages: true`. Ninguna de las dos cosas es una API documentada, y
  la forma de la respuesta no es obvia:
  - **Seis números por imagen, y son fracciones, no píxeles**: cada uno es
    una proporción del canvas que los registró. Eso es lo que permite que
    un mosaico de zoom recorte con los números que produjo el dibujo de la
    página completa, y lo que les permite sobrevivir a `page.cleanup()`.
  - **Son tres esquinas de un paralelogramo, no un rectángulo**, así que
    una colocación girada o sesgada es exacta. La primera esquina es la
    que está *entre* las otras dos, así que la cuarta es `B + C - A` y el
    área es el producto cruzado de los dos bordes que salen de `A`. Léelos
    como `[minX, minY, maxX, maxY]` y el recorte aterriza en otro sitio de
    la página por completo.
  - **El registro ocurre una vez por objeto de página**, protegido por
    `!this.imageCoordinates`, y la respuesta se guarda. Un segundo dibujo
    de la misma página no mide nada.
  - **El arreglo es `Float16Array` por encima de Chromium 135 y
    `Float32Array` por debajo**, así que la precisión disponible no es la
    misma en cada dispositivo que la app admite. `imageQuads()` redondea a
    píxeles enteros en parte por eso y en parte porque un borde de recorte
    sin redondear lleva suavizado, lo que deja una línea gris finísima
    alrededor de cada fotografía.
  - **Solo `paintInlineImageXObject` registra, y `paintImageXObject`
    delega en él.** `paintImageMaskXObject` no lo hace, lo cual es
    correcto: una máscara de plantilla es arte lineal de dos niveles y
    tiene que seguir invirtiéndose con el texto.
    `paintImageXObjectRepeat` tampoco, así que un patrón en mosaico se
    invierte; eso falla en la dirección inofensiva.

  El modo de fallo es el de siempre en este archivo: nada lanza una
  excepción. Las imágenes empiezan en silencio a invertirse, o un
  rectángulo de la página deja de hacerlo. Para qué se *usan* los
  rectángulos no es asunto de pdf.js y se decide en `looksLikePaper()`,
  que mide cada uno e invierte los que parecen papel en lugar de una
  fotografía; primero se probaron y se retiraron dos reglas más simples
  (en el proyecto original), y el comentario encima de `imageQuads()` dice
  cuáles y por qué. Fíjate en que la página se vuelve a leer **una vez**
  para eso, no una vez por imagen: la versión por imagen medía 11 ms cada
  una en un teléfono frente a 0.04 ms en un escritorio, así que una página
  con sesenta figuras pequeñas pasaba 684 ms decidiendo qué eran y nada en
  el escritorio lo decía.

Subir la versión de pdf.js significa editar juntas las dos filas
`pdf.*.mjs` de arriba, `PDFJS_VER` en `scripts/fetch-viewer-libs.sh` y
`PDFJS_MIN_CHROMIUM_MAJOR`. El texto de la tarjeta vive en `app.js`,
llamado desde `pdf-setup.js`, y lee ambos números de versión de la cadena
de consulta, así que no necesita ninguna edición. También lee `locked`,
que dice que quien lee no tiene manera de actualizar el WebView y
selecciona un texto que no se lo pide; esa bandera es sobre el teléfono y
no sobre pdf.js, así que una subida de versión tampoco la afecta. El botón
de la tarjeta para la vista simple viene con `simple=1`, que
`pdfCardOffersSimple` decide a partir del mismo mínimo, así que también
sigue a la constante.

Notas para quienes empaquetan (F-Droid y compañía): los archivos
minificados son artefactos de distribución del proyecto de origen sin
modificar. Si se exigen fuentes sin minificar, cada proyecto de arriba los
publica en el repositorio enlazado, y el script de descarga se puede
apuntar a los archivos dist sin minificar donde el proyecto de origen los
ofrezca.
