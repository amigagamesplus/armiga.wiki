# Bienvenido a la Wiki de ARMIGA 🕹️

> **Distribución Linux ultraligera basada en Buildroot optimizada para emulación integral de Commodore Amiga en consolas Anbernic.**

ARMIGA es un sistema operativo minimalista diseñado por y para entusiastas de la escena retro. Su objetivo principal es ofrecer una experiencia de emulación de Commodore Amiga pura, directa e instantánea mediante **RetroArch** y el núcleo **PUAE 2021**, con una interfaz temática "Workbench" en C/SDL3 y un rendimiento gráfico optimizado mediante el driver Panfrost.

---

## 📌 Navegación rápida de la Wiki

| Sección | Descripción |
| :--- | :--- |
| 🚀 **[[Instalación y Primeros Pasos|Instalacion-y-Primeros-Pasos]]** | Cómo flashear la imagen, colocación de BIOS/Kickstarts, ROMs y ajuste de variantes de pantalla (RG40XX H v2, RG35XX H rev6). |
| 🎮 **[[Guía de Usuario y Controles|Guia-de-Usuario-y-Controles]]** | Mapa de botones físicos, atajos globales de brillo/volumen, menús, acceso directo al último juego y Modo Desarrollador. |
| ⚙️ **[[Configuración de RetroArch y PUAE|Configuracion-de-RetroArch-y-PUAE]]** | Arquitectura de archivos de configuración (`armiga.cfg`, plantillas, control de versiones `ARMIGA_CFG_VERSION`). |
| 📜 **[[Herramientas y Scripts ARexx|Herramientas-y-Scripts-ARexx]]** | Verificación de Kickstarts por hash MD5, test de integridad de disco y herramientas de diagnóstico. |
| 🏗️ **[[Arquitectura del Sistema|Arquitectura-del-Sistema]]** | Esquema de particiones A/B, SquashFS de solo lectura, rollback automático (`S02bootcheck`), Stack gráfico SDL3 + Panfrost y ZRAM. |
| 🛠️ **[[Compilación y Desarrollo|Compilacion-y-Desarrollo]]** | Guía para compilar ARMIGA localmente con Buildroot o mediante flujos de trabajo en GitHub Actions. |
| ❓ **[[Preguntas Frecuentes y Troubleshooting|Preguntas-Frecuentes-y-Troubleshooting]]** | Resolución de problemas de pantalla, recuperación ante fallos de arranque y consejos de mantenimiento. |

---

## 💻 Hardware y Dispositivos Soportados

ARMIGA está diseñado específicamente para el SoC **Allwinner H700**:

| Componente | Especificación Técnica |
| :--- | :--- |
| **Dispositivos Oficiales** | Anbernic RG40XX H, Anbernic RG40XX V |
| **Dispositivo Experimental** | Anbernic RG35XX H (requiere selección de DTB correspondiente) |
| **SoC** | Allwinner H700 (ARM64 Cortex-A53 quad-core @ 1.42GHz / Boost a 1.512GHz en modo Máximo Rendimiento) |
| **GPU** | ARM Mali-G31 MP2 con driver libre Panfrost (fijada a 648 MHz) |
| **Memoria RAM** | 1 GB LPDDR4 con 512 MB de ZRAM swap (LZ4, swappiness 100) |
| **Pantalla** | IPS 4.0" / 3.5" (640×480 píxeles, relación de aspecto clásica 4:3) |
| **Conectividad** | WiFi RTL8821CS (SDIO) con soporte SSH Dropbear integrado |
| **Almacenamiento** | Tarjeta MicroSD (Esquema MBR con particionado A/B + datos exFAT autoexpandible) |

---

## 🌟 Características Destacadas

- **Arranque instantáneo y seguro (A/B)**: Sistema dual con actualización OTA sin riesgo; si una actualización o arranque falla 3 veces consecutivas, el sistema realiza rollback automático a la versión estable previa.
- **Rootfs inmutable (SquashFS + zstd)**: Sistema a prueba de corrupción ante apagados repentinos. La configuración y los juegos residen en una partición persistente `amiga_data`.
- **Launcher "Workbench" en C/SDL3**: Interfaz visual rápida y ligera inspirada en la paleta clásica de AmigaOS, bilingüe (Español/Inglés) con soporte de carátulas, historial de últimos juegos y scripts de mantenimiento.
- **Gráficos por aceleración KMS/DRM**: Pila moderna basada en SDL3 y Mesa Panfrost (libgallium), sin la sobrecarga de un servidor X11 o Wayland tradicional.
- **Perfiles de energía y control LED**: Control dinámico de governors de CPU/GPU, atenuación automática de pantalla para ahorro de batería e iluminación reactiva RGB en joysticks analógicos.
