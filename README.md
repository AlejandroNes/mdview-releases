# MDView para escritorio

MDView es una app para **leer y editar archivos Markdown (`.md`)** con una presentación cuidada. Funciona sin conexión y trabaja directamente con tus archivos: no los copia ni los sube a ningún servidor.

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

## Comprobar la descarga (opcional)

Cada versión incluye un archivo `.sha256`. En Terminal:

```bash
shasum -a 256 ~/Downloads/MDView-*.dmg
```

El resultado debe coincidir con el contenido del archivo `.sha256` de la versión.

## Privacidad

- La lectura y la edición funcionan sin conexión.
- Tus documentos nunca se suben a ningún servidor.
- Solo se usa internet si eliges iniciar sesión o crear documentos con IA.
