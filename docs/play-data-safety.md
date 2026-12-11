# Respuestas de Seguridad de los datos de Google Play

> **⚠️ Documento de preparación: TodoVisor todavía NO está en Google Play.**
>
> La primera versión pública de TodoVisor sigue en preparación: aún no hay APK
> en Releases, la app no está publicada en Google Play y **todavía no tiene
> web ni política de privacidad propias**. Este documento es una referencia
> interna anticipada para cuando se publique, no el registro de un envío ya
> hecho.
>
> Antes de enviar nada a Play hay que, como mínimo:
>
> 1. **Publicar la política de privacidad propia de TodoVisor**, que está
>    **PENDIENTE**. En este documento su dirección aparece como un marcador
>    pendiente, no como una URL real.
> 2. **Revisar cada respuesta contra el código de TodoVisor que se vaya a
>    subir** (manifiesto fusionado, dependencias y lo que la app guarda en el
>    dispositivo), porque el rediseño cambió cosas respecto al original.
>
> TodoVisor es una adaptación en español de Gander, de Arjun Maniyani, bajo
> licencia MIT (<https://github.com/mokshablr/gander>). Este texto se tradujo y
> adaptó de la referencia interna de ese proyecto. Donde se mencionan
> versiones como 1.9, 1.10, 2.13 o 2.14 se trata del **historial de Gander**,
> no de versiones de TodoVisor.

Referencia interna para rellenar Play Console. Está redactada para coincidir
exactamente con la política de privacidad, porque Google revisa la una contra
la otra y un desacuerdo entre ambas es una causa común de rechazo. En el caso
de TodoVisor esa política todavía no existe (ver la nota de arriba), así que
cuando se escriba tendrá que decir lo mismo que estas respuestas.

Última comprobación contra el código: **pendiente para TodoVisor**. En el
original, estas respuestas se comprobaron el 10 de diciembre de 2026, en
`main` después de la versión **2.13 (versionCode 47)** de Gander, de cara a su
2.14. Esa comprobación no sustituye la de TodoVisor: hay que repetirla sobre
el código propio y anotar aquí la fecha y la versión antes del primer envío.

Nota de historial de Gander, para quien compare contra una compilación vieja
de aquel proyecto: la sección de copias de seguridad de más abajo se apoya en
`android:allowBackup="false"`, que en Gander llegó en la 1.10 (`2c3076d`). Su
1.9 publicada llevaba `true`, verificado contra la etiqueta `v1.9`
(`7527ad6`). En Gander, la 1.10 fue la primera compilación que llegó a Play.
Nada de eso describe una versión de TodoVisor, que todavía no ha publicado
ninguna; lo que importa aquí es confirmar que el manifiesto fusionado de
TodoVisor mantiene `android:allowBackup="false"` antes de subirlo.

La versión corta: **ningún dato recogido, ningún dato compartido.** Todo lo
que sigue explica por qué esa es la respuesta honesta y no un atajo.

---

## Contenido de la app > Política de privacidad

**URL de la política de privacidad**

`[PENDIENTE: URL pública de la política de privacidad de TodoVisor — todavía no existe; hay que escribirla y publicarla antes de enviar la app a Google Play]`

TodoVisor no tiene todavía web ni política de privacidad propias, así que aquí
no va ninguna dirección inventada, ni tampoco la del autor original: esa
política habla de otra app y de otro responsable, y Google la revisaría contra
estas respuestas.

Cuando se publique, conviene seguir el criterio del original: que la fuente de
verdad sea un archivo de este repositorio (por ejemplo `docs/privacidad.html`,
que en TodoVisor está **pendiente de crear**), que exista exactamente una
copia en vivo, y que no se habilite una segunda por otro canal. Dos copias
acabarían divergiendo, y Google revisa la política contra las respuestas de
abajo.

La página debe seguir siendo accesible públicamente y sin inicio de sesión
mientras la app esté publicada, así que hay que volver a subirla cada vez que
cambie el archivo del repositorio.

---

## Seguridad de los datos > Recogida y seguridad de los datos

**¿Tu app recoge o comparte alguno de los tipos de datos de usuario requeridos?**

**No.**

Play define recoger como transmitir datos del usuario fuera del dispositivo, y
compartir como pasárselos a un tercero. TodoVisor no hace ninguna de las dos
cosas, y no puede:

- El manifiesto fusionado pide exactamente un permiso, el de receptor dinámico
  no exportado. En el original se llamaba
  `com.arjun.gander.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION`; como el
  `applicationId` de TodoVisor es `com.todovisor` (el namespace Kotlin interno
  sigue siendo `com.arjun.gander`), **hay que confirmar el nombre exacto en el
  manifiesto fusionado de TodoVisor** antes de enviar, porque ese permiso
  suele generarse a partir del `applicationId`. En cualquier caso es de nivel
  de firma, se concede a sí mismo, lo declara `androidx.core` para que las
  bibliotecas puedan registrar un receptor no exportado, y nunca se le muestra
  al usuario. No da acceso a nada.
- No hay permiso `INTERNET`, así que la app no tiene manera de hacer ninguna
  petición de red. En el código heredado, `app/build.gradle.kts` hace fallar
  la compilación si alguna dependencia añade un permiso que no se haya
  aprobado, y ejecuta esa comprobación tanto sobre el bundle como sobre el
  APK, de modo que esto no puede colarse en silencio en una subida a Play.
  Conviene verificar que esa comprobación sigue activa en TodoVisor y que su
  lista de permisos aprobados coincide con el nombre real del permiso de
  arriba.
- No hay ningún SDK de analítica, publicidad, informes de fallos ni de red. La
  lista completa de dependencias del original es AndroidX core, appcompat,
  recyclerview, viewpager2, webkit y exifinterface, Material Components,
  Media3 ExoPlayer y su interfaz, y una biblioteca de vista de imágenes.
  **Pendiente de confirmar** que el rediseño de TodoVisor no añadió ninguna
  dependencia más.
- Sin cuentas, sin inicio de sesión, sin servidor.

**¿Todos los datos de usuario que recoge tu app se cifran en tránsito?**

**Sí.** Por vacuidad: no se transmite nada, así que no hay transmisión sin
cifrar. Responder No pondría «Los datos no se cifran» en la ficha de la
tienda, lo que sería activamente engañoso. Es posible que Play Console se
salte esta pregunta una vez que se responda No a la recogida; si lo hace, no
hay nada que hacer.

**¿Ofreces una forma de que los usuarios soliciten que se eliminen sus datos?**

**No.**

No hay cuenta ni copia en un servidor, así que no hay nada a lo que una
solicitud de eliminación pueda llegar. El usuario elimina él mismo los datos
locales, y la política de privacidad —cuando se escriba la de TodoVisor—
tendrá que explicar cómo: borrar la caché, borrar el almacenamiento o
desinstalar. Es posible que Play Console también se salte esta pregunta cuando
la recogida sea No.

**Revisión de seguridad independiente (insignia opcional)**

Saltarla. No se ha hecho ninguna revisión de terceros, y afirmar que sí sería
falso.

---

## Seguridad de los datos > Tipos de datos

A esta parte no se llega una vez que se responde No a la recogida. Queda
anotada aquí para que el razonamiento sobreviva si un revisor pregunta, y
porque «Archivos y documentos» es la categoría que alguien esperaría con razón
que un visor de archivos declarara.

**Archivos y documentos: no declarado.**

TodoVisor lee un archivo solo cuando el usuario se lo señala, mediante el
selector del Storage Access Framework, una carpeta que el usuario concedió con
`ACTION_OPEN_DOCUMENT_TREE` o un intent de «Abrir con». La representación
ocurre en el dispositivo: PDF, Word, Excel y PowerPoint van a un WebView cuyas
peticiones responde la propia app, con las bibliotecas de JavaScript cargadas
desde los assets de la app, el documento transmitido directamente desde el URI
de contenido y un 404 vacío para cualquier otra cosa. Eso es procesamiento en
el dispositivo, que Play distingue explícitamente de la recogida. Ninguna
copia de ningún documento se transmite a ninguna parte.

TodoVisor es, además, estrictamente un visor: el rediseño eliminó la papelera
de fotos del original, así que la app no borra los archivos del usuario ni
guarda copias de archivos borrados.

**Fotos y videos: no declarado.** El mismo razonamiento. Se decodifican y se
muestran en el dispositivo.

**Todas las demás categorías** (información personal, información financiera,
salud y ejercicio, ubicación, mensajes, grabaciones de audio, contactos,
calendario, actividad en la app, navegación web, información y rendimiento de
la app, identificadores del dispositivo u otros): **no declaradas.** No se toca
nada de eso.

### Qué se guarda en el dispositivo y por qué nada de eso es recogida

> Esta tabla viene del código original. Antes del primer envío hay que
> comprobarla línea por línea contra TodoVisor: el rediseño cambió los
> recientes (ahora se pueden fijar, quitar y limpiar) y eliminó la papelera de
> fotos, y cualquiera de las dos cosas puede haber cambiado qué se guarda.

| Qué | Dónde | Notas |
| --- | --- | --- |
| Recientes: nombre del archivo, URI de contenido, marca de tiempo, máximo 25 en el original. En TodoVisor los recientes se pueden fijar, quitar y limpiar, así que hay que confirmar si también se guarda qué entradas están fijadas y si el tope sigue siendo el mismo | `SharedPreferences` (`Recents.kt`) | Se filtran al leerlos contra los URI que aún conservan una concesión de lectura persistida, o que están en una carpeta añadida que conserva una. Los archivos de una carpeta se descartan cuando la carpeta se quita |
| Posiciones de lectura —en el original, para todo tipo de documento desde su 2.14—: la página (la de un PDF o la de un documento de Word) o el punto (el capítulo de un libro y hasta dónde se llegó en él, la línea de arriba de un texto, un Markdown, una página web, un .odt, un .rtf o un .doc, la diapositiva de una presentación, la hoja de una hoja de cálculo y hasta dónde se bajó), y una marca de tiempo, máximo 100. **Pendiente de confirmar** que esta parte, que en Gander era trabajo de cara a su 2.14, está en el código de TodoVisor y tal como se describe aquí | `noBackupFilesDir/positions` (`Positions.kt`) | Indexadas por un SHA-256 de la longitud del archivo y sus primeros 64 KiB, así que no se guarda ningún nombre de archivo ni URI. La primera y la última página de un documento paginado no se conservan, ni el principio de uno que solo da un punto; el final de un libro, sí. `BackupAgent` siempre excluye `no_backup`, tanto de la copia en la nube como de la transferencia entre dispositivos |
| Ajustes del visor: modo noche, el orden de clasificación de las carpetas y el tamaño del texto de libros, texto, Markdown y páginas web | `SharedPreferences` (`Settings.kt`) | Sin nombres de archivo. En el original había un cuarto valor —si Eliminar borraba para siempre— que en TodoVisor no aplica, porque la papelera de fotos se eliminó y la app es solo un visor; hay que confirmar que ese ajuste ya no se guarda y contar los ajustes que el rediseño haya añadido, como la selección de tema |
| Concesiones de carpetas | Las conserva el sistema, no la app (`MainActivity.kt`) | Se liberan cuando la carpeta se quita de TodoVisor |
| Miniaturas, de unos 192 px | `cacheDir/thumbs/` (`Thumbs.kt`), las de una carpeta en una subcarpeta propia | De fotos, del primer fotograma de un video o de la primera página de un PDF. Se descartan cuando su archivo se quita de Recientes o su carpeta de TodoVisor |
| Archivo temporal del texto compartido | `cacheDir/shared/shared-text.txt` (`ViewerActivity.kt`) | Se elimina cuando se cierra su visor |

Todo eso está dentro del entorno aislado (sandbox) de la app y nada se
transmite. El almacenamiento solo en el dispositivo no es recogida según la
definición de Play, así que declararlo sería equivocarse en la otra dirección:
haría que la ficha dijera que TodoVisor recoge archivos cuando no los recoge.

### El botón Compartir

Enviar el archivo abierto a otra app mediante la hoja de compartir es una
transferencia iniciada por el usuario hacia un destino que el usuario elige,
con una concesión de lectura entregada para ese único envío. Play no considera
que una transferencia que el usuario pide explícitamente sea que la app recoge
o comparte datos, así que no se declara.

### Copia de seguridad automática de Android (Auto Backup): cerrada, no discutida

Esta solía ser la única zona gris. `android:allowBackup="true"` significaba que
Android copiaba `shared_prefs/recents.xml` en la copia de seguridad de Google
Drive del usuario, es decir, nombres de archivo y URI de contenido saliendo del
dispositivo. La respuesta habría seguido siendo que no hay recogida (lo hace la
plataforma, no la app; va a la cuenta del propio usuario, nunca al
desarrollador; es un ajuste que controla el usuario), pero era la única
pregunta con un argumento en contra.

Ahora ya no viene al caso. `android:allowBackup="false"` desde el commit
`2c3076d` del original, verificado allí en el manifiesto fusionado de release
y no solo en el código fuente. Para TodoVisor hay que hacer esa misma
verificación sobre su propio manifiesto fusionado antes de subir nada. Hacer
copia de los recientes no lograba nada de todos modos: `Recents.all()` filtra
las entradas contra `contentResolver.persistedUriPermissions`, y las
concesiones del SAF no sobreviven a una restauración, así que una lista
restaurada se muestra vacía.

Nada de lo que la app guarda se transmite por ninguna vía, así que la política
de privacidad de TodoVisor, cuando se escriba, podrá afirmarlo sin matices, y
este formulario declara que no hay recogida sin nada que defender.

---

## Contenido de la app > Público objetivo y contenido

**Grupos de edad objetivo:** **18 años o más**, únicamente.

**NO marques ningún grupo menor de 13.** Eso inscribe la app en el programa
Familias, que trae su propia política y sus propios requisitos de anuncios y de
contenido, además de una revisión aparte, sin ningún beneficio aquí. Marcar
13-15 o 16-17 no activa Familias, pero sí añade superficie de revisión, así que
18+ a solas es la declaración más limpia para una utilidad de uso general.

**¿Tu app podría atraer involuntariamente a los niños?** **No.** Es un visor de
archivos. Sin juegos, personajes, estilo de dibujos animados llamativo ni
contenido orientado a niños. Las capturas de la ficha de TodoVisor todavía no
existen; cuando se hagan, que muestren lo que la app es: documentos y hojas de
cálculo, igual que en el original.

**¿La ficha de tu tienda está dirigida a niños?** **No.**

---

## Declaraciones vecinas que deben coincidir

| Declaración | Respuesta |
| --- | --- |
| Contiene anuncios (ficha de la tienda) | No. No hay ningún SDK de anuncios |
| Anuncios (Contenido de la app > Anuncios) | No, mi app no contiene anuncios |
| Cuestionario de clasificación de contenido | Categoría: Utilidad. Responder No a todo: sin violencia, contenido sexual, lenguaje soez, drogas, apuestas, contenido generado por los usuarios compartido ni comunicación entre usuarios. Debería quedar en IARC «Todos» / PEGI 3 |
| Seguridad de los datos: ¿la app tiene un mecanismo de eliminación de datos? | No, en consonancia con la respuesta de arriba |
| Apps gubernamentales | No |
| Funciones financieras | Ninguna |
| Apps de salud | No |
| Apps de noticias | No |
| Acceso a la app (credenciales de inicio de sesión para la revisión) | No hace falta. Se llega a todas las pantallas sin cuenta |

En el original, la descripción completa de la ficha ya decía «sin anuncios, sin
rastreadores, sin analítica, sin cuentas» (en su
`fastlane/metadata/android/en-US/full_description.txt`), de modo que las tres
superficies —ficha, política y formulario de Seguridad de los datos— decían lo
mismo. TodoVisor todavía no tiene ficha ni textos de tienda propios:
**pendiente** escribir la descripción en español diciendo eso mismo, para que
las tres superficies coincidan también aquí.

---

## Si un revisor objeta

La objeción probable es «esto es un visor de archivos, así que debe manejar
Archivos y documentos». La respuesta en una línea: TodoVisor lee los archivos
en el dispositivo y los representa en el dispositivo, y no tiene el permiso
`INTERNET`, así que no existe ningún mecanismo por el que un archivo pudiera
transmitirse. Señala la lista de permisos de la ficha de la tienda y el código
fuente.

## Vuelve a comprobar esto antes de cada versión

- **La marca de versión al principio de este archivo.** Es la única línea de
  aquí sin una comprobación automática detrás, y en el original describió en
  silencio el comportamiento de copias de seguridad de su 1.10 bajo un
  encabezado de su 1.9 durante cuatro días. Actualízala en el commit de
  publicación `vX.Y:`, junto con los demás archivos que ese commit ya toca. En
  TodoVisor esa marca está todavía pendiente de poner por primera vez, y
  conviene decidir qué archivos toca un commit de publicación propio.
- La lista de permisos sigue siendo solo la de nivel de firma. La tarea de
  Gradle `check<Variant>Permissions` lo impone y hace fallar la compilación en
  caso contrario.
- No se ha añadido ninguna dependencia que llame a casa.
- La URL de la política de privacidad sigue resolviendo. En TodoVisor, antes
  de la primera versión, esto significa que la política existe y está
  publicada.
- La política de privacidad sigue describiendo lo que el código realmente
  guarda.
