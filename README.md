# MDView para escritorio

MDView es una app para **leer y editar archivos Markdown (`.md`)** con una presentación cuidada. Funciona sin conexión y trabaja directamente con tus archivos. Solo se suben a la nube las notas que tú elijas.

Este repositorio solo contiene los instaladores. El código fuente no es público.

## Descargar

| Sistema | Descarga | Requisitos |
|---|---|---|
| macOS | [MDView.dmg](https://github.com/AlejandroNes/mdview-releases/releases/latest/download/MDView.dmg) | macOS 12 Monterey o posterior (Apple Silicon e Intel) |
| Windows | Próximamente | — |

Todas las versiones están en [Releases](https://github.com/AlejandroNes/mdview-releases/releases).

## Instalar en macOS

1. Abre el archivo `MDView-x.y.z.dmg` descargado.
2. Arrastra **MDView** a la carpeta **Aplicaciones**.
3. Abre MDView desde Aplicaciones.

### Si macOS no deja abrirla

MDView no está distribuida por la App Store, así que la primera vez macOS muestra un aviso de que no puede verificar al desarrollador. Para abrirla:

1. Intenta abrir MDView y cierra el aviso.
2. Ve a **Ajustes del Sistema › Privacidad y seguridad**.
3. Baja hasta el mensaje sobre MDView y pulsa **Abrir igualmente**.
4. Confirma con tu contraseña o Touch ID.

Solo hace falta la primera vez.

## Actualizar

- **Desde la versión 1.0.15:** en MDView, abre **Ajustes › Escritorio › Buscar actualizaciones**. La app también busca una vez al día y te avisa; puedes apagarlo ahí mismo. Nada se instala sin que lo pidas.
- **Si tienes la 1.0.5:** descarga la versión nueva una vez, como en la instalación, y reemplaza la app en Aplicaciones. Tus documentos no cambian.

Cada actualización va firmada: MDView rechaza los archivos alterados.

## Comprobar la descarga (opcional)

Cada versión incluye un archivo `.sha256`. En Terminal:

```bash
shasum -a 256 ~/Downloads/MDView-*.dmg
```

El resultado debe coincidir con el contenido del archivo `.sha256` de la versión.

## Privacidad

- La lectura y la edición funcionan sin conexión.
- Tus documentos se quedan en tu equipo. Solo se sube lo que tú elijas guardar en Notas en la Nube.
- Si usas la IA, se envía lo que escribes para pedirlo y, si pides cambios en un diagrama o una ecuación, también ese contenido. No se envían tus documentos.
- MDView usa internet para iniciar sesión, la nube, la IA y buscar actualizaciones. Esa búsqueda no envía tus documentos ni datos de tu cuenta.
