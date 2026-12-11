# Contribuir a TodoVisor

Gracias por mirar el proyecto. TodoVisor es un visor de archivos para Android
pequeño a propósito, en español, con cero permisos y 100 % offline. Las mejores
contribuciones son las que lo mantienen así.

TodoVisor es una adaptación de [Gander](https://github.com/mokshablr/gander),
de Arjun Maniyani, bajo licencia MIT. El motor de visualización viene de ahí;
aquí se trabaja el diseño, la identidad, la traducción al español y las mejoras
de uso. Si tu cambio arregla algo del motor, considera proponerlo también en el
proyecto original.

## Reglas básicas

- **Cero permisos y cero red, sin negociación.** Se rechaza cualquier cambio que
  agregue `INTERNET`, permisos de almacenamiento, analíticas, rastreo, anuncios
  o llamadas de red. La compilación ya falla si una dependencia agrega un
  permiso.
- **Es un visor.** No edita archivos, no sube nada y no pide cuentas. Las
  funciones de edición, nube o sincronización quedan fuera.
- Prefiere cambios pequeños y enfocados antes que reescrituras grandes.
- La interfaz va en español latinoamericano, con textos claros y cortos.
- El APK debe seguir ligero: sin librerías pesadas ni fuentes enormes.
- Los formatos nuevos son bienvenidos cuando se pueden mostrar 100 % offline
  con un visor de código abierto de tamaño razonable.
- Accesible: contraste WCAG AA en claro y oscuro y objetivos táctiles de al
  menos 48 dp.

## Compilar

Mira la sección «Compilar desde el código» del [README](README.md). Se necesita
el JDK 21 y el Android SDK. `./gradlew assembleDebug` produce un APK instalable
sin configurar ninguna firma.

## Probar los cambios

Dos suites de pruebas, lint y el chequeo de estilo de Kotlin, todo en CI en cada
pull request:

```sh
./gradlew testDebugUnitTest      # Kotlin: rutas, rangos, el protocolo del puerto
./gradlew lintDebug              # falla con cualquier aviso que no esté en app/lint-baseline.xml
./gradlew ktlintCheck            # el estilo de Kotlin que fija .editorconfig
pip install -r tests/viewer/requirements.txt
python -m playwright install --with-deps chromium
pytest tests/viewer              # las páginas del visor, en un navegador real
```

Las pruebas del visor manejan el HTML que se publica, sin modificarlo, contra
un servidor local que imita el lado Android: las mismas rutas, los mismos
parámetros y el mismo manejo de rangos. Así un cambio en `pdf.html` se comprueba
en un segundo, sin instalar una compilación en el teléfono.

Las capturas de referencia son solo para Linux, porque el texto se dibuja
distinto en macOS. Desde una Mac, córrelas como lo hace CI:

```sh
scripts/test-viewer-visual.sh                    # comparar
scripts/test-viewer-visual.sh --update-goldens   # después de un cambio deliberado
```

También hay pruebas de dispositivo, que corren de noche y no en cada pull
request. Necesitan un emulador cuyo WebView sea Chromium 125 o más nuevo. La
única prueba del botón de vista simple necesita un WebView por debajo de 125 y
se salta en cualquier otro sitio; `device.yml` corre `PdfSimpleDeviceTest` por
su cuenta en una imagen API 33:

```sh
./gradlew connectedDebugAndroidTest
# en un emulador cuyo WebView esté por debajo de 125
./gradlew connectedDebugAndroidTest \
  -Pandroid.testInstrumentationRunnerArguments.class=com.arjun.gander.PdfSimpleDeviceTest
```

> El `applicationId` es `com.todovisor`, pero el namespace de Kotlin sigue en
> `com.arjun.gander`, heredado del proyecto original. Por eso algunos nombres de
> clases y de archivos de firma todavía dicen «gander»: es interno y no se ve en
> la app.

Los archivos de prueba se generan, no se hacen a mano. Si necesitas uno nuevo,
agrégalo a `tests/fixtures/make_fixtures.py` y vuélvelo a correr; mira
`tests/fixtures/README.md` para la regla sobre contenido inventado.

## Agregar un formato

La lista de lo que abre TodoVisor vive en más de un sitio, y
`FormatRegistryTest` falla hasta que todos coincidan. En orden:

1. La extensión, y el tipo MIME si lo hay, en `FileKind.kt`.
2. El tipo MIME en **los dos** intent filters de `AndroidManifest.xml`.
3. Un archivo de prueba en `tests/fixtures/make_fixtures.py`.
4. Una fila en la tabla al principio de `FileKindTest`, y la extensión en la
   página de tipos de archivo que abre Acerca de,
   `app/src/main/assets/file_types.md`, que esa prueba compara con la tabla.
5. Una página de visor nueva también necesita su `tests/viewer/test_<pagina>.py`,
   una línea en `test_theme.py` y una entrada en `ViewerFormatsTest`. Un *tipo*
   nuevo no necesita su propia baldosa, porque la novena dice ETC y representa a
   los tipos que no tienen una; sí necesita nombrarse en el texto
   `what_it_opens`, que es lo que escucha un lector de pantalla en lugar de las
   baldosas.

El visor decide primero por extensión y después por MIME, en `FileKind.kt`; los
visores basados en WebView viven en `app/src/main/assets/viewer/`.

## Reportar errores

Abre un issue con el tipo de archivo, qué esperabas, qué pasó y, si se puede, un
archivo de ejemplo que lo reproduzca (quita antes cualquier dato privado). Di
también tu teléfono, tu versión de Android y la versión de TodoVisor que ves en
**Acerca de**.

Los problemas de seguridad no van en un issue público: mira
[SECURITY.md](SECURITY.md).

## Licencia

Al contribuir aceptas que tu aporte se publique bajo la licencia
[MIT](LICENSE) del proyecto.
