# SudArch

Sudachi 1.0.15 (emulador de Nintendo Switch derivado de yuzu) adaptado a Arch Linux, con la interfaz rediseñada.

## Qué cambia respecto a Sudachi

**Arch Linux**

- Compila con las versiones actuales de Arch (GCC 16, Qt 6.12, fmt 12, Boost 1.92, FFmpeg 9, OpenSSL 4, SDL3) y usa las librerías del sistema en lugar de copias incluidas.
- No descarga nada durante la compilación: las pocas dependencias que no están en los repositorios van en `externals/`.
- El paquete instala la regla de udev para los Joy-Con y el mando Pro, el lanzador, el icono y los tipos de archivo.

**Interfaz**

- Biblioteca en cuadrícula con carátulas, además de la lista clásica.
- Búsqueda, orden (nombre, tiempo de juego, tamaño) y botón para añadir carpetas en la cabecera.
- Favoritos primero, marcados con una estrella.
- Temas Sudachi Dark (por defecto) y Sudachi Light, iguales en cualquier escritorio aunque uses qt6ct o Kvantum.
- Iconos vectoriales, nítidos en pantallas HiDPI.

Si ya usabas Sudachi, se conserva el tema que tenías. Para ver el nuevo: *Emulación → Configurar → General → Interfaz → Tema*.

## Instalar

```sh
git clone <url-del-repositorio> sudarch
cd sudarch/packaging/arch
makepkg -si
```

## Compilar sin empaquetar

Con las dependencias del `PKGBUILD` instaladas:

```sh
cmake -B build -G Ninja -DCMAKE_POLICY_VERSION_MINIMUM=3.5
cmake --build build
./build/bin/sudachi
```

Añade `-DSUDACHI_TESTS=ON` (requiere `catch2`) para compilar las pruebas.

## Aviso legal

Necesitas las claves y el firmware de tu propia consola; este proyecto no los incluye ni indica dónde conseguirlos. No lo uses con juegos que no hayas obtenido legalmente.

Nintendo Switch es una marca de Nintendo. Este proyecto no está afiliado a Nintendo.

Licencia GPL-3.0-or-later. El código procede de [yuzu](https://en.wikipedia.org/wiki/Yuzu_(emulator)) y Sudachi; consulta `LICENSE.md` y `LICENSES/`.
