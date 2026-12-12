# Houdini Desktop · Historial de cambios

Todas las versiones de Houdini Desktop, de la más nueva a la más antigua. Cada una dice qué trae de nuevo, qué se ha
mejorado y qué se ha arreglado.

El número de versión es la fecha y la hora de la compilación: **1.26.1211.0051** es del 11 de diciembre de 2026 a las
00:51. Cuanto más alto, más nueva. La que tienes instalada sale en **Configuración → Ayuda**, y el programa te
avisa solo cuando hay una nueva.

## 1.26.1212.0051 · 12 de diciembre de 2026

### 🐛 Arreglos

- **La actualización automática no se instalaba en Windows.** Al pulsar «Actualizar ahora», la app se cerraba pero el
  instalador no llegaba a arrancar: no se volvía a abrir y, al abrirla a mano, seguía pidiendo la misma
  actualización. Arreglado. **Esta vez hay que instalarla a mano** (descárgala del enlace de abajo e instálala
  encima); a partir de aquí las siguientes ya se instalan solas. Si la tienes instalada para todos los usuarios,
  Windows pedirá permiso para instalarla: es normal.

### ✨ Mejoras

- **Juegos:** si eliges una carpeta de PCF 7 **sin la extensión** (solo con la base de la temporada 98/99), la app lo
  dice tal cual: el editor trabaja con PCF 7 con la extensión y hace falta una instalación limpia con ella.
- **Juegos:** cuando una carpeta no se reconoce, el aviso dice qué ficheros de base (.FDI) ha encontrado, para poder
  ver qué pasa.
- **Herramientas → CSV por país:** la pantalla explica dónde está el listado de jugadores: en el ZIP que baja
  «Exportar…», en el fichero `jugadores.csv` (una fila por jugador, con sus medias), junto a `equipos.csv`.

## 1.26.1211.2135 · 11 de diciembre de 2026

### 🐛 Arreglos

- **El juego no se encontraba si estaba más abajo de la carpeta elegida.** En **Configuración → Juegos**, si elegías una
  carpeta que tenía el juego dos o tres niveles más abajo (por ejemplo «Archivos de programa» o una carpeta «Juegos»),
  la app decía que allí no había ningún PCF. Ahora lo busca también más abajo. Pasaba sobre todo con PCF 7, 2000 y
  2001, que no se pueden configurar con la ISO del CD.

### ✨ Mejoras

- **Juegos:** la pantalla explica que la ventana de «Elegir carpeta…» enseña solo carpetas y no ficheros, así que no
  hay que buscar el MANAGER.EXE: se entra en la carpeta del juego y se pulsa «Seleccionar carpeta».

## 1.26.1211.1433 · 11 de diciembre de 2026

### 🐛 Arreglos

- **«Importar mod…» con la lista vacía.** En **Mis mods**, el botón solo se encendía con un mod elegido en la lista, así
  que quien aún no tenía ningún mod en la app no podía importar el primero. Ahora está siempre disponible, como
  «Nuevo mod…».
- **Tablas en negro en Windows.** Con Windows en modo oscuro, la lista de **Mis mods** (y otras tablas vacías) salía con
  el fondo negro aunque el programa estuviera en el tema claro. Ahora siguen el tema del programa.

## 1.26.1211.0051 · 11 de diciembre de 2026

**Primera versión oficial de Houdini Desktop**, el editor de PCF como programa para **Windows, Mac y Linux**. Sustituye
a las versiones de prueba del 10 de diciembre (1.26.1210.*), que quedan descartadas: si instalaste alguna, desinstálala
e instala esta. Esas versiones no se pueden actualizar solas; esta es la que recibirá las actualizaciones a partir de
ahora.

### 🆕 Novedades

- **Todo el editor web en tu ordenador.** Las mismas secciones y funciones: jugadores, equipos, entrenadores,
  competiciones, tácticas, gráficos, pantallas, sonidos, músicas, textos, herramientas y descarga del mod.
- **Organizado igual que la web.** A la izquierda, el mismo menú que el editor web y con sus iconos (Explorar,
  Divisiones, Mejores jugadores, Jugadores libres, Edades, Fotos, Estadios, Duplicados, Competiciones, MANAGER.EXE,
  Hex, Gráficos, Sonidos, Músicas, Textos, Traspasar datos, Tareas, Cambios y Revisar). Cada entrada abre su pantalla
  con sus opciones en pestañas, y la ficha de un equipo lleva las suyas (Club, Jugadores, Plantilla, Entrenador,
  Historial y palmarés, Filiales, Táctica, Alineación y Mover de división).
- **Ediciones:** PCF 3.0, 4.0, 5.0 (original y Oro), 6.0 (original y Oro), 7, 2000 y 2001.
- **Tu juego, tu base.** El programa no trae los juegos: los lee de la carpeta donde lo tienes instalado o de la imagen
  (ISO) del CD. **Configuración → Juegos** comprueba que es la edición correcta, que está completa y que se puede abrir.
- **Tus mods se guardan en tu ordenador.** Para editarlos no hace falta conexión.
- **Importar mods del editor web.** En el editor web, en **Mis mods**, pulsa el botón **💻** del mod para descargar un
  fichero `.houdini`; en la app, **Mis mods → Importar mod…** y elige ese fichero. El mod llega entero, tal como lo
  dejaste. El editor web se cierra el 1 de enero de 2027.
- **Actualizar plantillas desde Transfermarkt**, desde tu propia conexión: un equipo, un país entero (botón
  **⟳ Actualizar** en la cabecera del país, en Explorar) o todo el mod. También en PCF 3.0.
- **Configuración**, arriba a la derecha, reúne **General** (tema y orden), **Fuentes** (activa Transfermarkt y pon las
  URLs de las ligas de cada mod), **Juegos** y **Ayuda**. Sin una fuente elegida, «Actualizar» queda apagado y la app
  te dice dónde activarla.
- **Actualizaciones automáticas.** El programa avisa cuando hay versión nueva y se actualiza si le dices que sí. Cada
  actualización va firmada y el programa comprueba la firma antes de instalar nada.
- **Instaladores firmados.** Windows con certificado de firma de código; Mac firmado y notarizado por Apple, para
  procesador Apple y para Intel; Linux en AppImage, un solo fichero sin instalar.

### ✨ Mejoras

- En Explorar, cada continente lleva su icono.
- El informe de **Cambios** va firmado como «Hecho con Houdini Desktop (https://pcfsite.com)».
- Temas claro y oscuro con sus propios colores, esté como esté el sistema.

### 🐛 Arreglos

- **Presidente en PCF7 y 2001.** El de los clubes españoles solo se ponía si salía en BeSoccer; ahora, si no está
  allí, se usa el de Transfermarkt, como ya pasaba en 6.0.
- Tras actualizar un equipo, su ficha se recarga sola y los textos ya no se recortan con el límite del equipo anterior.
