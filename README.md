# PES Editor CAM PSP · Android y Windows

Editor de cámaras para **PES 2014 (PSP)**, disponible para **Android (APK)** y **Windows (EXE portable)**, y también utilizable directamente en el navegador. Abres tu `EBOOT`, eliges ángulo, zoom y otros ajustes de cámara, y guardas un `EBOOT` modificado o exportas un pack con muchas variantes listas para usar.


> Herramienta comunitaria, gratuita y sin fines de lucro. Lee la sección [Política y créditos](#política-y-créditos).

---

## Contenido

- [Descargas](#descargas)
- [Qué hace](#qué-hace)
- [Versiones compatibles](#versiones-compatibles)
- [Cómo usarlo](#cómo-usarlo)
- [Recorrido por la interfaz](#recorrido-por-la-interfaz)
- [Guía de los ajustes](#guía-de-los-ajustes)
- [Exportar un pack](#exportar-un-pack)
- [Imágenes de vista previa](#imágenes-de-vista-previa)
- [Restaurar el EBOOT original](#restaurar-el-eboot-original)
- [Registros y mensajes](#registros-y-mensajes)
- [Preguntas frecuentes](#preguntas-frecuentes)
- [Política y créditos](#política-y-créditos)

---

## Descargas

Ve a la sección **Releases** del repositorio y descarga el archivo de tu plataforma. Cada versión publica ambos archivos juntos, con el mismo número:

| Plataforma | Archivo | Cómo usarlo |
|---|---|---|
| **Android** | `PES-EDITOR-CAM_vX.Y.Z_Android.apk` | Ábrelo en el teléfono y acepta **instalar apps desconocidas**. Es una APK de depuración, firmada con clave de prueba, para uso personal. Los archivos se guardan en `Documentos/PES_CAM`; si Android lo impide, se usa `Android/data/com.pes.editorcam/files/PES_CAM` y, como último recurso, se abre el menú de compartir. La exportación en *Carpeta sin comprimir* también escribe en esas rutas. |
| **Windows** | `PES-EDITOR-CAM_vX.Y.Z_Windows.exe` | Portable: haz doble clic, no se instala. SmartScreen puede avisar porque el archivo no está firmado: **Más información → Ejecutar de todas formas**. |


---

## Qué hace

- **Abre tu EBOOT** (encriptado o ya desencriptado; si hace falta, lo desencripta solo) y reconoce automáticamente la versión del juego.
- **Modifica la cámara de juego**: ángulo, zoom y tamaño del balón, entre otros ajustes.
- **Guarda** un EBOOT modificado con **Guardar como…**.
- **Exporta packs** con muchas combinaciones de ángulo y zoom, cada una en su propia carpeta, con su imagen de vista previa.
- **Restaura** un EBOOT modificado a sus valores originales.
- Permite usar **tus propias imágenes de vista previa** y compartir una copia de la herramienta con ellas incrustadas.

---

## Versiones compatibles

Esta versión (`solo PES 2014`) reconoce estas ediciones del juego:

| Versión |
|---|
| PES 2014 (Europa) · En, Nl, Sv, Ru, Tr |
| PES 2014 (Europa) · Es, Pt |
| PES 2014 (Europa) · Fr, De |
| PES 2014 (Europa) · It, El |
| PES 2014 (USA) · En, Fr, Es, Pt |

Si abres un archivo que no es PES 2014, la herramienta lo avisa y no permite guardar ni exportar. Si la coincidencia es dudosa, puedes elegir la versión manualmente en el selector de la cabecera.

La pantalla **Ajustes** (menú ☰) incluye una sección de *Ajustes experimentales* protegida, que habilita versiones adicionales del juego (PES 5 a PES 14). Se desbloquea con una contraseña que gestiona la comunidad.

---

## Cómo usarlo

1. **Abre la herramienta**: instala la APK en Android, ejecuta el `.exe` en Windows, o abre `index.html` en tu navegador.
2. Pulsa **Abrir EBOOT** y selecciona el archivo de tu juego. Verás en la barra de estado la versión reconocida.
3. En la pestaña **Cámaras predefinidas**, ajusta ángulo, zoom y demás opciones. La imagen de arriba muestra una vista previa de esa combinación.
4. Pulsa **Guardar como…** para descargar el EBOOT modificado, o ve a **Exportar pack** para generar varias variantes a la vez.
5. Sustituye el EBOOT del juego por el generado (en PPSSPP o en tu consola). **Haz siempre una copia del original antes.**

---

## Recorrido por la interfaz

Un vistazo rápido a cada apartado de la app (capturas desde Android; en Windows y en el navegador es igual).

<p align="center"><img src="docs/img/01-pantalla-principal.jpg" width="300"></p>

### 1. Cabecera

<img src="docs/img/02-cabecera.jpg" width="360">

- **☰ Menú**: abre el panel lateral con Ajustes, Acerca de, Ver registros e Información de la versión.
- **Abrir EBOOT**, **Guardar como…** y **Restaurar original**: abrir tu archivo, guardar el modificado y devolverlo a sus valores de fábrica.
- **Selector de versión**: elige a mano la edición del juego si el reconocimiento automático no acierta.
- La barra de debajo indica la versión reconocida y el archivo abierto.

### 2. Pestañas

<img src="docs/img/03-pestanas.jpg" width="360">

- **Cámaras predefinidas**: ajustas una sola cámara y guardas un EBOOT.
- **Exportar pack**: generas muchas variantes de una sola vez.

### 3. Vista previa y cámara

<img src="docs/img/04-vista-previa-camara.jpg" width="360">

- La **vista previa** va arriba para verla mientras mueves los controles. Con **Cambiar imagen de vista previa** y **Quitar** usas tu propia imagen; el texto de al lado indica si es la original o la tuya.
- **Ángulo**, **Zoom** y **Balón**: los tres controles principales de la cámara.

### 4. Ajustes de la cámara

<img src="docs/img/05-ajustes-camara.jpg" width="360">

- **Tamaño del balón según zoom** y **Corregir gradas / clipping**: interruptores que adaptan el balón al zoom y evitan que las gradas se corten.
- **LOD**: nivel de detalle a distancia.
- **Pantalla**: formato de pantalla, con atajos de **5:4** a **32:9** (16:9 es el original).
- **Cámara libre detrás de la portería**: activa una cámara más libre en esa zona.

### 5. Tipo de ángulo y de movimiento

<img src="docs/img/06-tipo-angulo-movimiento.jpg" width="360">

- **Tipo de ángulo**: *Estático*, *Dinámico Full* o *Ambos*.
- **Tipo de movimiento**: aparece con el modo dinámico (*Dinámico UP*, *Dinámico Down* o *Ambos*).
- El texto de abajo recuerda que los tipos de cámara que elijas aquí se activan luego en el menú de exportar.

### 6. Exportar pack

<img src="docs/img/07-exportar-variantes.jpg" width="360">

La tabla de **variantes estáticas** cruza zooms (filas) y ángulos (columnas). Marca las casillas que quieras o toca una cabecera para marcar una fila o columna entera.

<img src="docs/img/08-exportar-opciones.jpg" width="360">

- **Todo**, **Nada** y **Pack clásico**: atajos de selección.
- Nombre del EBOOT, nombre del ZIP o carpeta y **formato de exportación**.
- Opciones para incluir la imagen de vista previa en cada carpeta o también sueltas.
- **Generar** crea el pack y muestra el progreso (por ejemplo, *Escribiendo 13/92*).

<img src="docs/img/09-exportar-resultado.jpg" width="360">

Al terminar se indica el formato, el número de variantes, el tamaño y dónde quedó guardado el archivo (en Android, `Documentos/PES_CAM`).

### 7. Menú lateral

<img src="docs/img/10-menu-lateral.jpg" width="360">

- **Ajustes**: apariencia, imágenes de vista previa y ajustes experimentales.
- **Acerca de**: créditos y enlaces de la comunidad.
- **Ver registros**: historial de avisos y errores, con el número de mensajes.
- **Información de la versión**: versión de la app, plataforma, fecha de actualización y ediciones del juego compatibles.

### 8. Ajustes y apariencia

<table><tr>
<td><img src="docs/img/11-ajustes-oscuro.jpg" width="300"></td>
<td><img src="docs/img/12-ajustes-claro.jpg" width="300"></td>
</tr></table>

- **Modo oscuro / Modo claro**: cambia el tema de toda la interfaz.
- **Tamaño del texto** y **Tamaño de los iconos**: del 70 % al 140 %. En Android empiezan en 85 %; la interfaz se adapta al instante y la elección se recuerda.
- **Restablecer apariencia**: vuelve a los valores por defecto.
- Debajo: gestión de **imágenes de vista previa** y los **ajustes experimentales** protegidos.

---

## Guía de los ajustes

### Cámara

| Control | Para qué sirve |
|---|---|
| **Ángulo** | Elige entre *Ángulo 1*, *2*, *3 (defecto)*, *4*, *5* y *Vista desde arriba*. |
| **Zoom** | Desliza entre valores predefinidos: 200, 300, 400, 500, 600, 700, 800, 900, 1000, 1100, 1300 y 1430 (**Normal**, el valor original). |
| **Balón** | Escala el tamaño del balón entre 50 % y 200 %. En 100 % queda en automático. |

### Ajustes

| Opción | Qué hace |
|---|---|
| **Tamaño del balón según zoom** | Adapta el balón al zoom elegido para que se vea proporcionado. Si lo desactivas, el control *Balón* queda inactivo. |
| **Corregir gradas / clipping** | Corrige que las gradas u otros elementos se corten o aparezcan mal al usar cámaras más cercanas o lejanas. |
| **LOD** | Calidad del nivel de detalle: *Normal*, *Media*, *Alta*, *Muy alta* y *Máxima*. Cuanto más alta, más detalle a mayor distancia (puede afectar al rendimiento). |
| **Restaurar proyección original** | Solo aparece si el archivo tiene la proyección modificada por un parche; permite devolverla a su valor original. |
| **Pantalla** | Cambia el formato de pantalla (ancho 480 × alto variable). Incluye marcas y atajos de relación de aspecto, de **5:4** a **32:9**; el valor por defecto es **16:9**. |
| **Cámara libre detrás de la portería** | Activa una cámara más libre al jugar detrás de la portería (si el código no se encuentra en el archivo, se omite y se registra). |
| **Tipo de ángulo** | **Estático**: la cámara se mantiene siempre en un ángulo fijo. **Dinámico Full**: exporta solo cámaras con movimientos dinámicos. **Ambos**: incluye las dos. |
| **Tipo de movimiento** | Para el modo dinámico: **Dinámico UP**, **Dinámico Down** o **Ambos**. |

> Con **Ambos**, *Guardar como…* guarda una sola variante (la estática o la UP). Usa **Exportar pack** para incluir también las demás.

---

## Exportar un pack

La pestaña **Exportar pack** genera, de una sola vez, un EBOOT por cada combinación de ángulo y zoom que marques en las tablas.

- **Variantes estáticas** y, según el modo elegido, **variantes dinámicas** (UP y/o Down). Las celdas sin versión dinámica aparecen desactivadas.
- Haz clic en una **cabecera de fila o columna** para marcar o desmarcar una fila o columna completa.
- Atajos: **Todo**, **Nada** y **Pack clásico** (zooms 600 a 1100 y Normal para los ángulos 1 a 5, más la vista desde arriba en zoom 700).

### Opciones de salida

| Campo | Descripción |
|---|---|
| **Nombre del EBOOT** | Nombre del archivo dentro de cada carpeta (por defecto `EBOOT.OLD`). |
| **Nombre del ZIP/Carpeta** | Nombre del pack (por defecto `PACK_CAMARAS_PSP`). |
| **Formato de exportación** | **ZIP comprimido**, **ZIP sin compresión** o **Carpeta sin comprimir**. |
| **Incluir imagen de vista previa dentro de cada carpeta** | Añade la imagen junto al EBOOT de cada variante. |
| **Incluir también imágenes sueltas fuera de las carpetas** | Copia además las imágenes en la raíz del pack. |

### Estructura del resultado

Cada variante queda en una carpeta con su nombre, que contiene su EBOOT y, si lo activaste, su imagen:

```
PACK_CAMARAS_PSP/
├── Normal - Angulo 3 Default/
│   ├── EBOOT.OLD
│   └── Normal - Angulo 3 Default.jpg
├── Zoom 800 Ang 1/
│   ├── EBOOT.OLD
│   └── Zoom 800 Ang 1.jpg
├── Zoom 600 Ang 2 Dinamic UP/
│   └── ...
└── ...
```

Los nombres siguen el patrón `Zoom <valor> <ángulo>` y `Normal - <ángulo>`; las variantes dinámicas añaden el sufijo `Dinamic`, `Dinamic UP` o `Dinamic Down`.

---

## Imágenes de vista previa

La herramienta incluye imágenes de vista previa para muchas combinaciones. Si falta alguna, o prefieres las tuyas:

- **Cambiar imagen de vista previa** y **Quitar** actúan sobre la combinación seleccionada.
- En **Ajustes** (menú ☰) puedes **Importar varias por nombre…**, **Descartar mis cambios de imágenes** y **Guardar HTML con mis imágenes**, que descarga una copia de la herramienta con tus imágenes incrustadas para compartirla.
- Tus imágenes se guardan en el almacenamiento del propio navegador (IndexedDB). No se comparten entre navegadores o dispositivos distintos.

---

## Restaurar el EBOOT original

Con un EBOOT modificado abierto, **Restaurar original** devuelve zoom, balón, gradas/clipping, LOD, portería y proyección a sus valores de fábrica y guarda el resultado.

Algunas variantes de **formato de pantalla** aplicadas como instrucción no se pueden revertir; en ese caso la herramienta lo avisa en los registros. Por eso conviene **guardar siempre una copia del EBOOT original**.

---

## Registros y mensajes

La opción **Ver registros** del menú ☰ abre un historial con avisos, errores e información (versión reconocida, ajustes omitidos, resultado de la exportación, etc.). Desde ahí puedes **Copiar** o **Limpiar**. Si algo no funciona, copiar el registro es lo más útil para reportar el problema.

---

## Preguntas frecuentes

**¿La herramienta incluye el juego o el EBOOT?**
No. Debes usar tu propia copia del juego.

**¿Se sube mi archivo a algún servidor?**
No. Todo se procesa localmente en tu dispositivo, tanto en el navegador como en la APK y el EXE.

**¿Por qué dice "Este EBOOT no es PES 2014"?**
Porque el archivo no coincide con ninguna de las versiones compatibles. Prueba con otra edición del juego o elige la versión manualmente si la coincidencia fue dudosa.

**¿Se puede deshacer un cambio?**
Sí, con **Restaurar original**, aunque algunos ajustes de pantalla no son reversibles. Guarda siempre una copia del original.

---

## Política y créditos

Este programa nace del conocimiento libre que la propia comunidad ha compartido. Los recursos provienen de **@BRPes**, junto con los descubrimientos de **@rafasoccer** y **@tutorival**, y la implementación y conocimientos extra de **@Pro Evolution Hub**.

No es un producto: es una herramienta comunitaria de modding para PES en PSP.

- Cualquier recurso obtenido con este programa debe **compartirse de forma gratuita** con toda la comunidad.
- **No se tolera** su uso para meter sus recursos en juegos, parches o versiones con fines de lucro.
- Si mejoras algo, compártelo. Si encuentras un fallo, repórtalo.
- Al usarlo te comprometes a **dar crédito** a quienes corresponda, **compartir los recursos gratis** y **no lucrar** con el trabajo ajeno.

Quien observe un mal uso puede reportarlo por medio de la comunidad de WhatsApp, YouTube o Discord.

**Comunidad de WhatsApp:** https://chat.whatsapp.com/Bs9d2OddEeGEIfYD0szdRU

Gracias por ser parte de esto y por mantener vivo el espíritu del modding libre en PES para PSP.

**FreeToPes**

---

*Última actualización de la herramienta: 30 de noviembre de 2026.*
