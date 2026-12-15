<p align="center">
  <img src="docs/banner.jpg" alt="TeXseract, latex-editor" width="100%">
</p>

# TeXseract

Editor de LaTeX para Mac y Windows, hecho para trabajos en grupo. Escribes a la izquierda y el PDF se actualiza a la derecha mientras escribes. Los errores de LaTeX se explican en español, y tus compañeros pueden escribir en el mismo documento al mismo tiempo. Compila en tu computador, así que funciona sin internet y sin colas.

Este repositorio guarda solo los instaladores. Es gratis: no hay planes ni límite de compilaciones.

<table>
  <tr>
    <th width="33%">Escribir</th>
    <th width="33%">Corregir</th>
    <th width="33%">Aprender</th>
  </tr>
  <tr>
    <td><img src="docs/screenshots/editor.jpg" alt="Editor con el código LaTeX a la izquierda y el PDF a la derecha"></td>
    <td><img src="docs/screenshots/errores.jpg" alt="Panel de registros con los errores explicados en español"></td>
    <td><img src="docs/screenshots/ayuda.jpg" alt="Panel de ayuda de Tessy con recetas para insertar"></td>
  </tr>
  <tr>
    <td>El código y el PDF lado a lado, con el esquema del documento.</td>
    <td>Qué pasó, en qué línea y cómo arreglarlo, muchas veces con un botón.</td>
    <td>Tessy te muestra recetas listas para insertar: cajas, teoremas, tablas.</td>
  </tr>
</table>

## Descarga

Baja la última versión desde **[Releases](https://github.com/printf-scarlettqrow/texseract-releases/releases/latest)**, en la sección *Assets*:

| Sistema | Archivo |
|---|---|
| macOS con chip Apple (M1 o más nuevo) | `TeXseract-<versión>-arm64.dmg` |
| Windows 10 u 11 (64 bits) | `TeXseract-<versión>-win.zip` |

También puedes descargarla desde la web: [texseract.vercel.app](https://texseract.vercel.app).

### Cómo instalar

**Mac**

1. Abre el `.dmg` y arrastra TeXseract a la carpeta **Aplicaciones**.
2. La primera vez, haz clic derecho sobre la app y elige **Abrir**, y luego **Abrir** otra vez.

**Windows**

1. Descomprime el `.zip` en una carpeta, por ejemplo en Documentos.
2. Abre `TeXseract.exe`. Si aparece «Windows protegió su PC», elige **Más información** y luego **Ejecutar de todas formas**.

Las advertencias aparecen porque la app aún no está firmada con un certificado pagado. Solo aparecen la primera vez.

### Cómo actualizar

Por ahora la app no se actualiza sola. Cuando salga una versión nueva:

- **Mac:** baja el nuevo `.dmg` y arrastra la app a **Aplicaciones**; elige **Reemplazar**.
- **Windows:** descomprime el nuevo `.zip` y reemplaza la carpeta anterior.

Tus proyectos no se pierden: los del computador siguen en sus carpetas y los de la nube siguen en tu cuenta.

### Cómo se numeran las versiones

Las versiones tienen tres números, como `1.0.1`:

- El **último** sube con arreglos y mejoras pequeñas.
- El **del medio** sube cuando hay funciones nuevas importantes.
- El **primero** sube con cambios muy grandes.

## Qué hace

- **Compila en tu computador** con Tectonic incluido: no hay que instalar LaTeX aparte.
- **PDF al lado** que se actualiza al escribir, con salto del código al PDF y del PDF al código.
- **Errores en español** con la línea exacta y arreglos de un clic.
- **En grupo y en vivo:** compartes un proyecto por correo, con permiso para editar o solo leer, y ves los cambios y el cursor de cada persona. Sin internet sigues escribiendo y los cambios se envían al volver.
- **Seis plantillas:** informe, tarea, presentación, artículo, tesis y currículum.
- **Ayuda de Tessy:** recetas, vista previa de fórmulas, símbolos, historial de versiones y búsqueda con <kbd>⌘K</kbd>.
- **Cuenta gratis** con correo o Google, la misma en la app y en la web.

## Actualizaciones

### 1.0.1 · 15 de diciembre de 2026

**Novedades**

- **Nueva pantalla de inicio:** tus proyectos del computador y de la nube en una sola lista, con buscador y filtros (Todos, Este computador, Nube, Compartidos conmigo). Tessy te da un truco de LaTeX cada día.
- **Nuevo proyecto en un paso:** eliges la plantilla y si va en el computador o en la nube.
- **Nueva ventana de cuenta:** entrar o crear cuenta con correo o Google, con las reglas de la contraseña a la vista.
- **Abrir desde la web:** el botón «Open in the app» de la web abre el proyecto directo en TeXseract.

**Arreglos**

- Ya no aparece el error «cannot add postgres_changes callbacks… after subscribe()» al abrir un proyecto de la nube.

[Descargar 1.0.1](https://github.com/printf-scarlettqrow/texseract-releases/releases/tag/v1.0.1)

### 1.0.0 · 15 de diciembre de 2026

Primera versión: editor con PDF al lado, errores en español, trabajo en grupo en vivo, seis plantillas y la ayuda de Tessy.

[Descargar 1.0.0](https://github.com/printf-scarlettqrow/texseract-releases/releases/tag/v1.0.0)

## Problemas o ideas

Si algo falla o se te ocurre una mejora, abre un [issue](https://github.com/printf-scarlettqrow/texseract-releases/issues) en este repositorio y cuenta qué estabas haciendo, en qué sistema y qué versión tienes.
