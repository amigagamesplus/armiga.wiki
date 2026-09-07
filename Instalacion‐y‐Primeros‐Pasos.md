# Instalación y Primeros Pasos

Esta guía te guiará paso a paso en el proceso de instalación de **ARMIGA** en una tarjeta MicroSD, la configuración inicial del hardware y la transferencia de Kickstarts y juegos.

---

## 💾 Requisitos Previos

1. **Dispositivo Anbernic compatible**:
   - RG40XX H (Horizontal)
   - RG40XX V (Vertical)
   - RG35XX H (Horizontal - Soporte experimental)
2. **Tarjeta MicroSD**: Mínimo recomendado de 16 GB o superior (clase 10 / U3 de marca fiable).
3. **Software de flasheo de imágenes**:
   - [Rufus](https://rufus.ie/) (Windows)
   - [balenaEtcher](https://etcher.balena.io/) (Windows, macOS, Linux)
   - O comando `dd` en Linux/macOS.
4. **Imagen oficial de ARMIGA**: Descarga la última versión desde la sección de [Releases de ARMIGA](https://github.com/amigagamesplus/armiga/releases).

---

## ⚡ Flasheo de la Imagen en la Tarjeta MicroSD

1. Conecta tu tarjeta MicroSD al ordenador mediante un lector de tarjetas.
2. Abre tu programa de flasheo (por ejemplo, **Rufus** o **balenaEtcher**).
3. Selecciona el archivo de imagen descomprimido (`.img`) de ARMIGA.
4. Selecciona la unidad correspondiente a tu tarjeta MicroSD (**¡asegúrate de no seleccionar un disco de tu sistema!**).
5. Haz clic en **Flash** / **Empezar** y espera a que termine el proceso de escritura y verificación.

---

## 🖥️ Variantes de Pantalla y Hardware Especial

ARMIGA arranca de forma predeterminada listo para las pantallas estándar de la **RG40XX H** y **RG40XX V**. Sin embargo, algunos modelos o revisiones de fábrica requieren un archivo de árbol de dispositivos (DTB) específico.

### RG35XX H (Soporte Experimental)
Si utilizas una RG35XX H, tras grabar la imagen debes cambiar el archivo de arranque:
1. Inserta la MicroSD en el PC tras el flasheo y abre la partición `boot` (formato FAT32).
2. Localiza el archivo `dtb.img` y elimínalo (o renómbralo a `dtb-rg40xx.img.bak`).
3. Renombra el archivo `dtb-rg35xx-h.img` como `dtb.img`.
4. Expulsa la tarjeta MicroSD de forma segura e insértala en tu consola.

### RG35XX H con panel revisión 6 ("rev6")
Algunas unidades de RG35XX H integran un panel de pantalla distinto. Si al encender observas artefactos, ruido gráfico o la pantalla se queda negra con sonido:
1. Apaga la consola (mantén presionado el botón Power durante 10 segundos).
2. Vuelve a abrir la partición `boot` en tu ordenador.
3. Elimina el archivo `dtb.img` actual.
4. Renombra `dtb-rg35xx-h-rev6.img` a `dtb.img`.
5. Expulsa la tarjeta y enciende de nuevo.

### RG40XX H con panel versión 2 ("v2")
Ciertas revisiones de fábrica de la RG40XX H incorporan un panel de visualización v2:
1. Si tras el primer arranque la pantalla muestra basura gráfica o no da imagen:
2. Abre la partición `boot` en el ordenador.
3. Elimina o renombra el archivo `dtb.img`.
4. Renombra `dtb-rg40xx-h-v2.img` a `dtb.img`.
5. Expulsa la tarjeta de forma segura y enciende la consola.

---

## 🚀 Primer Arranque y Expansión de Partición

1. Inserta la MicroSD en la ranura principal (TF1 / INT) de tu consola Anbernic.
2. Enciende el dispositivo.
3. En el primer arranque, el script del sistema `S40partitions`:
   - Detecta el tamaño total de tu tarjeta MicroSD.
   - **Expande automáticamente la partición `amiga_data` (exFAT)** para ocupar el 100% del espacio disponible de la tarjeta.
   - Genera los directorios predeterminados de RetroArch, Kickstarts y carpetas de ROMs.
4. Una vez completado, verás la pantalla de bienvenida del launcher "Workbench".

---

## 📂 Dónde Colocar Kickstarts y Juegos

La partición `amiga_data` está formateada en **exFAT**, lo que significa que puedes leerla y escribirla conectando la tarjeta MicroSD a cualquier ordenador con Windows, macOS o Linux, o bien conectarte mediante **SSH/SFTP** a través de la red local.

### 1. Kickstart ROMs (BIOS de Amiga)
Coloca las imágenes de BIOS Kickstart en la ruta:
```text
/media/amiga_data/retroarch/system/
```
(O al conectar la tarjeta en el PC: `retroarch/system/`)

Archivos recomendados:
- `kick34005.A500` (Kickstart 1.3 - Amiga 500)
- `kick40063.A600` (Kickstart 2.05 - Amiga 600)
- `kick40068.A1200` (Kickstart 3.1 - Amiga 1200)
- `kick40068.A4000` (Kickstart 3.1 - Amiga 4000)

> 💡 **Consejo**: Puedes utilizar la herramienta **ARexx Scripts → Kickstart checker** desde el menú de ARMIGA para validar automáticamente que los hashes MD5 de tus BIOS sean los correctos.

### 2. Juegos y Aplicaciones (ROMs)
Copia tus juegos en la carpeta:
```text
/media/amiga_data/roms/amiga/
```
Formatos soportados:
- Discos floppy: `.adf`, `.adz`, `.dms`, `.ipf`
- Discos duros e imágenes: `.hdf`, `.hdz`, `.lha`
- Listas de reproducción / lanzadores: `.m3u` (ideal para juegos multidisco)

---

## 🔄 Conexión por Red y SSH

ARMIGA incluye el servidor SSH **Dropbear** activado por defecto:
1. Conéctate a tu red WiFi desde **Configuración → Red inalámbrica**.
2. En **Diagnóstico del sistema** podrás consultar la dirección IP asignada.
3. Conéctate desde tu cliente favorito (Terminal, PuTTY, WinSCP, FileZilla):
   - **Host**: `<IP_de_tu_consola>`
   - **Puerto**: `22`
   - **Usuario**: `root`
   - **Contraseña**: *(vacía o por defecto según versión)*