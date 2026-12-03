# TextDown

Editor de texto y lector de Markdown mínimo y nativo para Mac con Apple Silicon, escrito desde cero en Swift y AppKit, sin código de terceros. Abre los ficheros Markdown con formato y en solo lectura (`⌘E` pasa a la fuente y vuelve) y edita texto plano sin sustituciones automáticas. Usa el analizador de Markdown de Foundation y TextKit, sigue los cambios que otra app haga en el fichero y se cierra al cerrar su última ventana. Lo que hace y lo que no hace está en `README.md`.

## Compilar, probar e instalar

Hacen falta Xcode 26.6 o posterior y XcodeGen (`brew install xcodegen`). El proyecto de Xcode no está en el repositorio: cada script lo genera con `xcodegen generate` a partir de `project.yml`. Hay un solo esquema, `TextDown`, con los destinos `TextDown` y `TextDownTests`.

- `./scripts/test.sh`: genera el proyecto y lanza las pruebas unitarias sobre una compilación Debug (datos derivados en `build/Test`).
- `./scripts/install.sh`: compila en Release en `build/DD`, firma, cierra el TextDown que esté abierto, sustituye `/Applications/TextDown.app`, la registra con `lsregister` y la abre con `--make-default` para pedir a macOS que sea la app predeterminada de Markdown y texto plano. macOS pide confirmar cada cambio en su propio diálogo. Con `--no-default` se salta ese último paso.
- `./scripts/package.sh`: la misma compilación y firma, comprueba la firma y deja `dist/TextDown-<versión>.zip` para llevarlo a otro Mac.
- `./scripts/benchmark.sh [ruta/a/TextDown.app]`: mide memoria, hilos y actividad en reposo con documentos que genera en `build/bench-docs`. Sin argumento compila antes una copia Release. Mientras mide pone `AskedToBecomeDefault` en las preferencias reales de `com.ivanjlm.textdown`, para que la app no pregunte, y al terminar lo deja como estaba.
- `./scripts/bump-version.sh major|minor|patch`: sube la versión en `project.yml` y abre una entrada con la fecha en `CHANGELOG.md`, que hay que rellenar.
- `swift scripts/make-icon.swift`: redibuja el icono y escribe todos sus tamaños en el catálogo de recursos.

Firma: `project.yml` deja la firma del proyecto en ad hoc (`CODE_SIGN_IDENTITY: "-"`) con Hardened Runtime. `install.sh` y `package.sh` vuelven a firmar la app con la identidad de la variable `TEXTDOWN_SIGN_IDENTITY` o, si no está definida, con la primera identidad de firma de código del llavero (`security find-identity -v -p codesigning`). Si no hay ninguna, se queda la firma ad hoc.

La CI (`.github/workflows/ci.yml`) corre en cada pull request y en cada push a `main`, con Xcode 26.6: `./scripts/test.sh` y una compilación Release que falla si aparece un solo aviso.

Los scripts que compilan cargan `scripts/private-temp.sh` (el mismo fichero en todos los proyectos Swift de Iván): los temporales del compilador, XcodeGen y Xcode van a una carpeta propia de la tanda, que se borra al salir, y las copias de `build/` no quedan en «Abrir con» de Finder. Por eso nunca se lanza `xcodegen` ni `xcodebuild` a mano: siempre el script. Un script nuevo que compile lo carga también, y si tiene su propio `trap … EXIT` llama desde él a `private_temp_clean`.

## Estructura

- `project.yml`: definición del proyecto para XcodeGen (destinos, esquema, versión, firma y ajustes de compilación).
- `App/Sources/MarkdownRenderer.swift`: convierte el Markdown en texto con formato.
- `App/Sources/DocumentWindowController.swift`: la ventana de un documento, con el lector y el editor.
- `App/Sources/TextDocument.swift` y `TextEncoding.swift`: leen, guardan y vigilan el fichero, y conservan su codificación.
- `App/Sources/WindowChrome.swift`: esconde la barra de título mientras el ratón está quieto.
- `App/Sources/DefaultEditor.swift`: pide a macOS ser la app predeterminada.
- `App/Sources/MainMenu.swift`, `Style.swift`, `ColumnTextView.swift`: menús hechos en código, fuentes y medidas, y la columna centrada de texto.
- `App/Resources/`: `Info.plist` y el icono.
- `Tests/`: pruebas XCTest. `Tests/Fixtures/` tiene `Sample.md` e `Image.png`, que también usa `benchmark.sh`.
- `scripts/`: los scripts de arriba.
- `CHANGELOG.md`: una entrada por versión.
- `build/`, `dist/` y `TextDown.xcodeproj`: se generan y git los ignora.

## Convenciones de este proyecto

- Identificador de bundle: `com.ivanjlm.textdown` (el de las pruebas, `com.ivanjlm.textdown.tests`).
- La versión vive en `project.yml`: `MARKETING_VERSION` (1.3.0) y `CURRENT_PROJECT_VERSION` (4, sube de uno en uno). `Info.plist` las toma de ahí. Se cambian con `bump-version.sh`, nunca a mano. No hay etiquetas de git.
- La interfaz, los comentarios del código, el `README.md`, el `CHANGELOG.md` y los mensajes de commit están en inglés. El commit de una versión se titula «TextDown 1.3.0: ...».
- En el historial cada cambio entra por una rama y un pull request fusionado con commit de fusión.
- Solo Apple Silicon (`arm64`), macOS 15 o posterior, Swift en modo 5. AppKit a mano, sin nib ni dependencias externas.
- Abre `public.plain-text` y `net.daringfireball.markdown` como editor, con la arquitectura de documentos de AppKit (`TextDocument` es un `NSDocument`).
- No pide ningún permiso de macOS: no tiene sandbox, ni fichero de entitlements, ni descripciones de uso en `Info.plist`.
- No guarda datos propios. Sus preferencias están en el dominio `com.ivanjlm.textdown`: `AskedToBecomeDefault` (ya ofreció ser la app predeterminada) y `NSWindow Frame Document` (sitio y tamaño de la última ventana). No tiene ventana de ajustes.
- Las pruebas se ejecutan dentro de la propia app: `AppDelegate` lo detecta por `XCTestConfigurationFilePath` y entonces no abre ventanas ni se cierra. Las pruebas escriben en carpetas temporales, y la del marco de ventana usa un nombre propio y lo borra al acabar.

## Trampas

- El lector usa TextKit 1, porque las tablas y los bloques con recuadro lo necesitan, y el editor TextKit 2. Pedir `layoutManager` a una vista de TextKit 2 la pasa a TextKit 1 para siempre: hay que mirar antes `textLayoutManager` (comentario en `DocumentWindowController.swift`).
- La CI compila con Xcode 26.6, el más antiguo que admite el README, para que un SDK más nuevo en el Mac no esconda un fallo: un caso del enum de `NSTextTable` se llama distinto en los SDK de Xcode 26 y 27 (commit `fe6e9e2`).
- Las pruebas de velocidad no miden un tiempo a secas. `testRendersTheSampleQuickly` toma la más rápida de tres pasadas, porque en la CI falló dos de tres veces el 28/10/2026, y el coste de los bloques HTML se comprueba como una proporción.
- Cambiar la app predeterminada exige siempre la confirmación de la persona en los diálogos de macOS: `--make-default` no sirve sin nadie delante (`DefaultEditor.swift`).
- Tras tocar el renderizado, hay que comparar los números de `benchmark.sh` con la tabla del `README.md`.
