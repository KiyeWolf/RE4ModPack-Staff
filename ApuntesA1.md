# Clase 1: Preparación del Entorno y Herramientas Base

## 1. Versiones de PC
* **RE4 (2007) — Port clásico (Ubisoft/SourceNext):** Usa archivos `.gca`. Modelos de menos polígonos, pero base de muchos mods antiguos.
* **RE4 Ultimate HD Edition (2014 — Steam):** Usa archivos `.lfs`, `.udas` y `.pack`. Es el estándar actual para *modding*. *(Versión usada en este proyecto).*

## 2. Herramientas Base (UHD)
* **`re4lfs.exe` (Descompresor LFS):** Herramienta de línea de comandos **sin interfaz gráfica**. Si hacés doble clic, la consola parpadea y se cierra.
  * *Uso:* Arrastrar y soltar (*Drag & Drop*) un archivo `.lfs` encima del icono de `re4lfs.exe`.
* **`udas_tool.exe` / `Yaz0_UDAS_unpacker.exe` (Extractor UDAS):** También funciona por *Drag & Drop* / consola para abrir los contenedores reales.
* **`re4_tweaks`:** **No es un programa ejecutable.** Se instala copiando sus archivos (`dinput8.dll` y `.ini`) dentro de la carpeta `Bin32` del juego en Steam; se carga automáticamente al iniciar `bio4.exe`.

## 3. Flujo de Extracción: Doble Empaquetado ("Muñecas rusas")
Los archivos de UHD vienen comprimidos en dos capas:
1. **Capa 1 — `.lfs` (*Linear File System*):** Compresión para ahorrar espacio.
   * `archivo.udas.lfs` → arrastrar a `re4lfs.exe` → genera `archivo.udas` (binario, todavía **no** crea carpeta).
2. **Capa 2 — `.udas` / `.pack`:** Contenedor real de los assets.
   * `archivo.udas` → arrastrar al extractor UDAS → crea la carpeta con los archivos internos.

*(Por eso al mirar las carpetas locales de Steam al principio se ven `em` y `snd`, pero faltan otras como `pl` o `bg`: están empaquetadas dentro de los `.lfs`).*

## 4. Estructura de Carpetas del Juego
* `pl` (*Player*): Modelos y texturas de Leon, Ashley, Ada, Krauser, etc.
* `em` (*Enemy*): Ganados, Dr. Salvador y jefes.
  * La serie **`em1`** corresponde a los **Ganados del pueblo**. *(En esta clase ya extrajimos `em1e`).*
* `bg` (*Background*): Mapas, iluminación y escenarios.
* `snd` (*Sound*): Efectos de sonido y música.

## 5. Glosario de Extensiones (dentro de `em1e`)
* **`.pmd`** (*Polygon Model Data*): Malla 3D y esqueleto del personaje.
* **`.tpl`, `.dds`, `.tga`**: Texturas (ropa, rostro, detalles).
* **`.bin` / `.seq`**: Datos de movimiento, animaciones o cajas de colisión.

## ✅ Estado de la Clase 1
* [x] Identificar versión: *Ultimate HD Edition (Steam)*.
* [x] Configurar herramientas (`re4lfs`, extractor `.udas`, `re4_tweaks`).
* [x] Extraer primer paquete completo (`em1e`).