<p align="center">
  <img src="docs/banner.jpg" alt="TeXseract, latex-editor" width="100%">
</p>

# TeXseract · Releases

**[Español](#español) · [English](#english)**

Instaladores de TeXseract, el editor de LaTeX gratis para Mac y Windows.
Installers for TeXseract, the free LaTeX editor for Mac and Windows.

[**Descargar / Download**](https://github.com/printf-scarlettqrow/texseract-releases/releases/latest) · [Novedades / Changelog](CHANGELOG.md) · [texseract.vercel.app](https://texseract.vercel.app)

---

## Español

### Descarga

Baja la última versión desde [Releases](https://github.com/printf-scarlettqrow/texseract-releases/releases/latest), en la sección *Assets*:

| Sistema | Archivo |
|---|---|
| macOS con chip Apple (M1 o más nuevo) | `TeXseract-<versión>-arm64.dmg` |
| macOS con chip Intel | `TeXseract-<versión>-x64.dmg` (desde la 1.0.4) |
| Windows 10 u 11 (64 bits) | `TeXseract-<versión>-win.zip` |

### Instalar

**Mac:** abre el `.dmg` y arrastra TeXseract a **Aplicaciones**. La primera vez, ábrela y luego ve a **Ajustes del Sistema → Privacidad y seguridad → Abrir igualmente**. Paso a paso: [ayuda para instalar](https://texseract.vercel.app/install.html).

**Windows:** descomprime el `.zip` y abre `TeXseract.exe`. Si aparece «Windows protegió su PC», elige **Más información** y luego **Ejecutar de todas formas**.

Las advertencias salen porque la app todavía no está firmada, y solo aparecen la primera vez.

### Antes de empezar

- **No necesitas instalar LaTeX.** TeXseract trae su propio compilador, [Tectonic](https://tectonic-typesetting.github.io/), que usa el motor **XeLaTeX**.
- **La primera compilación necesita internet**, porque se bajan los paquetes de LaTeX que pide el documento. Después funciona sin conexión.
- **Documentos de otros editores:** los de pdfLaTeX (lo normal en Overleaf) casi siempre funcionan igual. Los hechos para **LuaLaTeX** pueden dar muchos errores; cuando eso pasa, la app ofrece **Convertir a XeLaTeX**, que arregla lo que tiene equivalente y te indica qué reescribir a mano (el código Lua).
- **Fuentes:** XeLaTeX busca las fuentes por su nombre entre las instaladas en tu computador. Si un documento usa `\setmainfont{…}` con una fuente que no tienes, instálala o cámbiala.

### Actualizar

La app aún no se actualiza sola. Baja la versión nueva y reemplaza la anterior: en Mac, arrastra la app a **Aplicaciones** y elige **Reemplazar**; en Windows, reemplaza la carpeta. Tus proyectos no se pierden.

Lo nuevo de cada versión está en [CHANGELOG.md](CHANGELOG.md).

### Versiones

Las versiones tienen tres números, como `1.0.1`. El último sube con arreglos, el del medio con funciones nuevas y el primero con cambios muy grandes.

### Problemas o ideas

Abre un [issue](https://github.com/printf-scarlettqrow/texseract-releases/issues) y cuenta qué estabas haciendo, tu sistema y tu versión.

---

## English

### Download

Get the latest version from [Releases](https://github.com/printf-scarlettqrow/texseract-releases/releases/latest), under *Assets*:

| System | File |
|---|---|
| macOS with Apple silicon (M1 or newer) | `TeXseract-<version>-arm64.dmg` |
| macOS with an Intel chip | `TeXseract-<version>-x64.dmg` (from 1.0.4) |
| Windows 10 or 11 (64-bit) | `TeXseract-<version>-win.zip` |

### Install

**Mac:** open the `.dmg` and drag TeXseract to **Applications**. The first time, open it, then go to **System Settings → Privacy & Security → Open Anyway**. Step by step: [install help](https://texseract.vercel.app/install.html).

**Windows:** unzip the `.zip` and open `TeXseract.exe`. If "Windows protected your PC" shows up, choose **More info** and then **Run anyway**.

These warnings appear because the app is not signed yet, and only the first time.

### Before you start

- **You don't need to install LaTeX.** TeXseract ships its own compiler, [Tectonic](https://tectonic-typesetting.github.io/), which uses the **XeLaTeX** engine.
- **The first compile needs internet**, to download the LaTeX packages the document asks for. After that it works offline.
- **Documents from other editors:** pdfLaTeX documents (the usual on Overleaf) almost always work as is. Documents made for **LuaLaTeX** can show many errors; when that happens the app offers **Convert to XeLaTeX**, which fixes what has an equivalent and tells you what to rewrite by hand (Lua code).
- **Fonts:** XeLaTeX looks fonts up by name among the ones installed on your computer. If a document uses `\setmainfont{…}` with a font you don't have, install it or change it.

### Update

The app does not update itself yet. Download the new version and replace the old one: on Mac, drag the app to **Applications** and choose **Replace**; on Windows, replace the folder. Your projects stay where they are.

What changed in each version is in [CHANGELOG.md](CHANGELOG.md).

### Versions

Versions have three numbers, like `1.0.1`. The last one goes up with fixes, the middle one with new features and the first one with very large changes.

### Problems or ideas

Open an [issue](https://github.com/printf-scarlettqrow/texseract-releases/issues) and say what you were doing, your system and your version.
