# Houdini Desktop · Historial de cambios

Todas las versiones de Houdini Desktop, de la más nueva a la más antigua. Cada una dice qué trae de nuevo, qué se ha
mejorado y qué se ha arreglado.

El número de versión es la fecha y la hora de la compilación: **1.26.1210.2058** es del 10 de diciembre de 2026 a las
20:58. Cuanto más alto, más nueva. La que tienes instalada sale en **Ayuda → Acerca de Houdini**, y el programa te avisa
solo cuando hay una nueva.

## 1.26.1210.2058 · 10 de diciembre de 2026

### 🆕 Novedades

- **Importar mods del editor web.** Ahora puedes traer a la app los mods que tienes en el editor web, enteros y tal como
  los dejaste: equipos, jugadores, imágenes, fuentes, temporada y la copia de las medias para «Restaurar». El editor web
  se cierra el 1 de enero de 2027, así que es el momento de llevártelos.
  1. En el editor web, en **Mis mods**, pulsa el botón **💻** del mod. Se descarga un fichero `.houdini`.
  2. En la app, ve a **Archivo → Mis mods → Importar mod…** y elige ese fichero.

  El mod se abre al momento para seguir editándolo. Lo único que no viaja es el historial de puntos de restauración.

### ✨ Mejoras

- Si el mod es de un juego que aún no has configurado, la app te lo dice y te lleva a **Archivo → Juegos** para
  añadirlo.
- Los ficheros que no son un mod exportado del editor web, o que vienen dañados, se rechazan con un aviso claro y sin
  dejar mods a medias.

## 1.26.1210.1651 · 10 de diciembre de 2026

Primera versión de Houdini Desktop: el editor de PCF como programa para **Windows, Mac y Linux**.

### 🆕 Novedades

- **Todo el editor web en tu ordenador.** Las mismas secciones y funciones: jugadores, equipos, entrenadores,
  competiciones, tácticas, gráficos, pantallas, herramientas y descarga del mod.
- **Ediciones:** PCF 3.0, 4.0, 5.0 (original y Oro), 6.0 (original y Oro), 7, 2000 y 2001.
- **Tu juego, tu base.** El programa no trae los juegos: los lee de la carpeta donde lo tienes instalado o de la imagen
  (ISO) del CD. **Archivo → Juegos** comprueba que es la edición correcta, que está completa y que se puede abrir.
- **Tus mods se guardan en tu ordenador.** Para editarlos no hace falta conexión.
- **Actualizaciones automáticas.** El programa avisa cuando hay versión nueva y se actualiza si le dices que sí. Cada
  actualización va firmada y el programa comprueba la firma antes de instalar nada.
- **Instaladores firmados.** Windows con certificado de firma de código; Mac firmado y notarizado por Apple, para
  procesador Apple y para Intel; Linux en AppImage, un solo fichero sin instalar.
