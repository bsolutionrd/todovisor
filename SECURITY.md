# Seguridad

Reporta los problemas de seguridad en privado, no en un issue ni en una
discusión pública.

## Cómo reportar

Usa [Reportar una vulnerabilidad](https://github.com/bsolutionrd/TodoVisor/security/advisories/new)
en GitHub. Solo tú y quien mantiene el proyecto pueden ver el reporte.

Incluye la versión de TodoVisor que ves en **Acerca de**, tu versión de Android
y la de Android System WebView. Si un archivo en concreto lo provoca, adjúntalo,
quitando antes cualquier dato privado que lleve.

El reporte se revisa lo antes posible. Mantén los detalles en privado hasta que
salga una versión corregida. Cuando se publique, las notas de la versión te dan
el crédito, salvo que prefieras que no se te nombre.

## Qué cuenta como problema de seguridad

TodoVisor abre archivos en los que no puede confiar. Un archivo que abras no
debería poder:

- ejecutar scripts que no sean los propios de TodoVisor
- hacer que TodoVisor cargue cualquier cosa aparte de sus propias páginas y el
  archivo mismo
- leer o escribir nada más allá de sí mismo

Otra app del teléfono no debería poder usar TodoVisor para abrir un archivo al
que no tiene acceso, ni para leer los datos propios de TodoVisor, como tus
archivos recientes.

Nada debería salir del teléfono, salvo que tú lo compartas. TodoVisor no pide
ningún permiso, ni siquiera `INTERNET`, así que cualquier vía por la que un
archivo logre sacar datos cuenta como vulnerabilidad.

Los fallos de una biblioteca incluida, como pdf.js, cuentan cuando un archivo
puede llegar a ellos. Los cierres inesperados y los archivos que se ven mal son
issues normales. Los errores de Android System WebView en sí pertenecen a
Chromium.

Las miniaturas de PDF, y los PDF donde pdf.js no puede correr, los dibuja el
`PdfRenderer` de Android en procesos aislados. Un archivo que se apodere de uno
de ellos encontró un fallo en el PDFium de Android, que pertenece a Android.
Uno que desde ahí entre a TodoVisor sí cuenta.

## Versiones con soporte

Las correcciones van en la versión siguiente. Las versiones viejas no reciben
parches: actualiza instalando el APK más reciente de
[Releases](https://github.com/bsolutionrd/TodoVisor/releases) encima del
anterior.

## Crédito

TodoVisor es una adaptación de [Gander](https://github.com/mokshablr/gander),
de Arjun Maniyani, bajo licencia MIT. Si el fallo está en el motor de
visualización heredado, avísanos igual por aquí y considera reportarlo también
en el proyecto original.
