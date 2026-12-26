# Houdini Desktop · Historial de cambios

Todas las versiones de Houdini Desktop, de la más nueva a la más antigua. Cada una dice qué trae de nuevo, qué se ha
mejorado y qué se ha arreglado.

El número de versión es la fecha y la hora de la compilación: **1.26.1211.0051** es del 11 de diciembre de 2026 a las
00:51. Cuanto más alto, más nueva. La que tienes instalada sale en **Configuración → Acerca de**, y el programa te
avisa solo cuando hay una nueva.

## 1.26.1226.1016 · 26 de diciembre de 2026

### ✨ Novedades

- **PCF 2001: dorsales del 1 al 99 (MANAGER.EXE, apartado «Dorsales», casilla «Dorsales del 1 al 99», apagada por
  defecto).** De fábrica el juego llega al 50. Con la casilla, la pantalla Dorsales del juego tiene 99 botones en
  vez de 50, y al incorporar un jugador el juego respeta su dorsal hasta el 99. La idea viene también del mod
  «Ligas del Mundo» de queque.
- **PCF 2001: cupo de extranjeros por liga** (en «Comunitarios por liga», una casilla por liga): con ella marcada,
  en esa liga cuentan como extranjeros todos los jugadores de fuera del país menos los de su lista. Los mods que ya
  tenían excepciones siguen igual. También parte de «Ligas del Mundo», de queque.

### 🔧 Mejoras

- **PCF 2001, Rusia (liga nueva de prueba):**
  - los partidos de las dos divisiones rusas se juegan: cada una tiene su propio calendario con sus clubes;
  - Rusia se puede elegir en la pantalla de inicio y en las demás listas de países del juego (Clasificación,
    Buscar equipo, Las competiciones…);
  - en la liga rusa, los propios rusos ya no cuentan como extracomunitarios;
  - plazas europeas: Rusia ya no recibe un club de Copa de Europa de más, y ningún club ruso puede salir repetido
    entre la Copa de Europa, la Intertoto y la UEFA.
- **CSV por país:** buscador de país o equipo (escribiendo un equipo, va a su país y lo deja elegido) y desplegable de
  equipos en el que se puede escribir. (Altza en el foro.)

### 🐛 Arreglos

- **PCF 2001, «Acabar el 15 de junio»:** con esta opción la partida se cerraba hacia la jornada 33 con «La
  aplicación no puede continuar». La Copa de la Liga empezaba el 8 de mayo, una semana antes que la de fábrica, y
  ahora empieza el 15 de mayo como ella. Ninguna fecha se puede poner antes del 15/05. Si tu mod tenía el calendario
  viejo, Houdini lo marca y lo rehace al guardar el ejecutable.
- **CSV por país:** la nota de ayuda ya no enseña las etiquetas `<b>` en crudo. (Altza en el foro.)
- **PCF 7, Euromanager con la 1ª RFEF:** la pantalla de elegir equipo ya no se descoloca.

### ⚠️ Limitaciones conocidas de Rusia (prueba)

- **El número de plazas europeas rusas no es exacto.** Además de las que gana por su liga, Rusia conserva las
  plazas fijas que el juego le reserva como país sin liga, así que puede tener alguna de más (en las pruebas, 5 o 6
  clubes en vez de 4), sobre todo en la UEFA.
  Lo que sí está arreglado es que ningún club ruso salga repetido.
- **La plaza de «campeón de Copa» de la liga rusa la decide la Copa de Portugal.** Rusia no tiene copa propia y esa
  parte del juego es una copia de la de Portugal: si el campeón portugués ya está clasificado, la plaza pasa al
  siguiente ruso de la tabla.
- **Bandera y gráficos de la liga rusa, los de Portugal**, como en la versión anterior.

## 1.26.1224.0955 · 24 de diciembre de 2026

### ✨ Novedades

- **PCF 2001: Rusia, liga nueva de prueba (MANAGER.EXE, apartado «Liga nueva (prueba): Rusia», casilla «Añadir la liga de Rusia (prueba técnica)», apagada por defecto).**
  Añade Rusia con dos divisiones de 18, que funcionan como las de Portugal: se elige al empezar partida y sale en la
  pantalla de inicio. Juegan los clubes rusos de tu mod, de mejor a peor media. Para tener los de la liga actual,
  marca la casilla y haz después «Actualizar todo» con «Ampliar la base de datos». Hoy la fuente trae la 1ª rusa, así que la
  2ª se completa con clubes de Polonia, República Checa y Hungría, que no juegan en ninguna liga. Hace falta
  **empezar partida nueva**: las guardadas antes de activarlo no se pueden cargar. La bandera y los gráficos de la
  liga son, de momento, los de Portugal. Es una prueba: si algo falla en el juego, contadlo en el foro.
- **PCF 2001: más reglas de MANAGER.EXE, todas apagadas por defecto:**
  - plazas para la Copa de Europa, la UEFA y la Intertoto, de 0 a 4 por país;
  - premios de la Copa de Europa y de la UEFA, de ×0,5 a ×4, cada copa por separado;
  - fin de temporada antes de la Intertoto: las 16 fechas de la Copa de la Liga, editables, con un calendario que
    acaba el 15 de junio;
  - calendario propio de la Serie C1 (grupos A y B) y de la Primera argentina.
- **Créditos:** la idea de estas reglas y de la liga nueva parte del mod «Ligas del Mundo» de queque, de
  pcfutbolmania. El código es de Houdini.

### 🐛 Arreglos

- **Alineación en 5.0 y 6.0:** el banquillo se separa en «Convocados (n/5)», puestos 12 a 16, y «No convocados». Al
  mover a un jugador, la lista ya no vuelve arriba. (Altza en el foro.)
- **Tema oscuro:** el texto de la fila seleccionada sale en blanco en todas las tablas, no casi negro sobre el azul.
  (Altza en el foro.)

## 1.26.1223.2309 · 23 de diciembre de 2026

### 🐛 Arreglos

- **Alineación: la formación del desplegable llega a la táctica.** Elegir una formación en el desplegable de
  Alineación pone ya el dibujo de la táctica (sin cambiar quién juega) y se ve al momento en Táctica. Antes ese
  desplegable solo valía para «Once por media»: si lo cambiabas sin pulsar el botón, la táctica seguía con el dibujo
  de antes. «Once por media» coloca a los mejores en esa formación y «Ordenar por puesto» recoloca a los de ahora.
  (Aviso de Altza en el foro.)

## 1.26.1223.2041 · 23 de diciembre de 2026

### 🔧 Mejoras

- **Alineación en PCF 6.0, 6.0 Oro y 5.0 Oro: cada castigo del juego con su marca.** En la columna «En la táctica»,
  ✗ en rojo quiere decir que la demarcación no encaja en el hueco (15 puntos menos de moral) y ¾ en ámbar, que encaja
  (la moral no baja) pero el hueco es de otra línea (media a ¾). Antes los dos salían con el mismo ✗ y parecía que
  fallaba la demarcación aunque el juego no bajara la moral. Debajo se cuenta cuántos pierden moral y cuántos juegan
  con la media a ¾. Además, cuando el hueco vale para la línea del jugador, la columna enseña la suya (antes salía
  «DEF ✓» al lado de un centrocampista). (Aviso de Altza en el foro.)
- **Indicadores con colores más vivos** en el tema claro y en el oscuro. (Petición de Altza en el foro.)

## 1.26.1223.1426 · 23 de diciembre de 2026

### 🐛 Arreglos

- **Plantilla: el orden no se rehacía tras actualizar un equipo.** Al actualizar, los jugadores nuevos entran en los
  mismos huecos que los de antes, y la Plantilla los seguía ordenando con los datos de la plantilla anterior hasta
  reiniciar la app. Ahora, al pulsar Puesto, Dorsal o Media se reordena con los datos de ahora, y después de
  actualizar el orden se rehace solo. (Aviso de Altza en el foro.)

## 1.26.1223.1311 · 23 de diciembre de 2026

### 🔧 Mejoras

- **Alineación en PCF 6.0, 6.0 Oro y 5.0 Oro con la regla del propio juego.** En Equipos → Alineación, el ✓/✗ de cada
  titular sale ahora de cómo lo decide el juego: cada demarcación tiene su zona del campo y, si el hueco de la táctica
  no cae dentro, el jugador pierde 15 puntos de moral. Además, si el hueco es de otra línea (un defensa en un hueco de
  medio, por ejemplo), el juego le deja la media a ¾. Al pasar el ratón por encima, el editor dice cuál de las dos
  falla. Es el caso del lateral derecho puesto en la izquierda, que antes daba por bueno. Comprobado dentro del juego
  con la moral de la pantalla de Alineación. (Aviso de Altza en el foro.)
- **«Ordenar por puesto» y Actualizar plantillas** colocan el once con esa regla en esas ediciones.
- **PCF 5.0 Oro: aviso de un fallo del juego.** Por un error del propio juego, nunca da por buenos a porteros,
  laterales derechos ni centrales derechos: pierden 15 de moral los pongas donde los pongas. El editor lo explica para
  que no pierdas el tiempo moviéndolos.

## 1.26.1223.1023 · 23 de diciembre de 2026

### 🔧 Mejoras

- **Medias por valor de mercado, con la edad.** En la app de escritorio la media de cada jugador sale de su valor de
  mercado. Ese valor lleva la edad dentro: a igual nivel, un chaval vale mucho más que un veterano, así que los jóvenes
  salían por encima de lo que son y los veteranos muy por debajo (Courtois 81, Szczęsny 62). Ahora la media tiene en
  cuenta la edad del jugador en la temporada que se actualiza, con la misma proporción que usan las medias originales
  de PCF 6.0 y PCF 2001: Courtois sale con 86, Rüdiger con 80 y Lamine Yamal con 92. Además, la media que enseña el
  juego queda a dos puntos de la calculada (antes podía irse hasta nueve). Los demás atributos siguen variando de un
  jugador a otro. (Aviso de gigantix en el foro.)
- **Actualizar: fuera la casilla «Medias reales».** En la app de escritorio no cambiaba nada. Ahora el diálogo dice
  cómo se calculan las medias.

### 🐛 Arreglos

- **Explorar contaba los jugadores de las plantillas antiguas.** En un mod con la base ampliada, Explorar enseñaba los
  jugadores que traía el juego (19.411 en un 6.0 ampliado a 940 equipos) aunque, una vez actualizados, los equipos
  tuvieran plantillas más largas y el mod llenara las 22.060 fichas que admite el juego. Ahora cuenta los jugadores que
  hay de verdad. Y «Ampliar la base» deja sitio para que los equipos crezcan al actualizarlos: solo crea los que
  caben una vez actualizado todo. (Aviso de gigantix en el foro.)

## 1.26.1222.2156 · 22 de diciembre de 2026

### ✨ Novedades

- **Alineación: la demarcación de cada jugador, en todas las ediciones.** La columna «Puesto» enseña ahora la
  demarcación concreta (lateral derecho, medio centro organizador, delantero centro…) también en PCF 4.0, 5.0 y 6.0,
  no solo en 7, 2000 y 2001. En esas ediciones el ✓ de «En la táctica» solo mira la línea del hueco (defensa, medio o
  delantero), no el lado, y la leyenda de encima de la lista ya lo dice. (Petición de Altza en el foro.)

### 🐛 Arreglos

- **La app pedía actualizar en cada arranque.** La 1.26.1222.1741 llevaba dentro el número de la versión anterior y
  se creía desactualizada. Al instalar esta, el aviso deja de salir. (Aviso de Altza en el foro.)
- **Jugadores jóvenes con medias bajísimas al actualizar sin medias de EA.** Al actualizar sin «medias reales» o una
  temporada en la que no hay datos de EA, a los jugadores muy jóvenes se les ponía un tope por edad aunque su valor de
  mercado dijera otra cosa: Lamine Yamal salía con 58 y Endrick con 62, y acababan entre los no convocados. El tope es
  solo para los canteranos sin valor de mercado; con valor, cuenta su valor. Además, la edad se mide en la temporada
  que se actualiza. (Aviso de gigantix en el foro.)
- **Mac: la app no arrancaba en macOS 12 y 13.** La parte gráfica que lleva dentro pedía macOS 14.4 o más nuevo, y en
  Ventura no hacía nada al abrirla. Vuelve a funcionar desde macOS 12 (Monterey). (Aviso de julifos en el foro.)

## 1.26.1222.1741 · 22 de diciembre de 2026

### ✨ Novedades

- **Alineación: cada titular, en su puesto, como lo ve el juego.** La lista de Alineación tiene una columna nueva,
  «En la táctica», con la línea del hueco que ocupa cada titular y un ✓ o un ✗. En PCF 7, 2000 y 2001 es la regla
  del propio juego, sacada de su ejecutable: la línea es el color de la fila en su pantalla de Táctica, y el ✗ sale
  justo en los jugadores a los que el juego pone el triángulo rojo y la moral a 94. Eso pasa cuando su demarcación
  (la primera de su ficha: lateral derecho, media punta izquierda…) no encaja en el sitio que ese hueco ocupa en la
  táctica. En las demás ediciones, el ✗ marca a quien juega en un hueco que no es de su línea. Arriba se cuenta cuántos
  hay con ✗ (la leyenda de encima de la lista lo explica), la columna «Puesto» enseña la demarcación de cada jugador, y el botón **Ordenar por puesto** recoloca el once para que encajen todos los que se pueda, sin cambiar
  quién juega; luego, «Guardar cambios». (Petición de Altza y gigantix en el foro.)

### 🐛 Arreglos

- **«Once por media» y «Actualizar plantilla» dejaban jugadores fuera de su puesto, sobre todo en PCF 2000 y 2001.**
  El once se colocaba siempre como portero, defensas, medios y delanteros por orden, pero en muchas tácticas los
  huecos no van en ese orden, así que quedaban medios en huecos de delantero y al revés. Ahora cada titular va donde
  el juego lo da por bueno. Sobre la base de fábrica, el juego marca con triángulo a la mitad de jugadores que antes:
  de 4.973 a 2.629 en PCF 7, de 5.194 a 2.570 en 2000 y de 7.371 a 3.562 en 2001. Ningún equipo queda peor que
  de fábrica. (Aviso de gigantix y Altza en el foro.)
- **PCF 7: las formaciones de «Once por media» son ahora las del juego.** Las diez que traía Houdini eran una
  cuadrícula con cada jugador fijo en un punto, y el 4-4-2 no era el que pone el botón del juego: el juego marcaba
  con triángulo a todo el once, portero incluido. Ahora son las del propio juego, con los delanteros en los huecos 8
  y 9, como en su 4-4-2.
- **PCF 2000 y 2001: los jugadores sin ficha con el club ya no entran en el once.** «Once por media» podía meter en
  el once a un jugador sin ficha con el club (Litmanen en el Barcelona de 2001, por ejemplo). El juego no lo alinea,
  así que al bajar el mod los de detrás subían un hueco y volvían a quedar medios en huecos de delantero. Ahora se
  quedan fuera del cálculo, y en la lista de Alineación salen al final, como en el juego.

## 1.26.1221.1138 · 21 de diciembre de 2026

### ✨ Novedades

- **Actualizar un club con las mismas opciones que un país.** «⟳ Actualizar plantilla» (en la ficha del equipo y en
  Herramientas → Actualizar plantillas) abre ahora un diálogo como el de «Actualizar país»: eliges si traer las medias
  reales y las fotos (y su fondo), la temporada y, en PCF 7, 2000 y 2001, si conservar a los jugadores que ya están en
  la base y reutilizar fichas de libres. El equipo se queda en su división. (Petición de Altza en el foro.)

### 🐛 Arreglos

- **España en temporadas antiguas: equipos repetidos o fuera de su división.** En la 97-98 el Atlético Madrileño no
  se reconocía como el filial del Atlético y otro equipo de Segunda acababa con su nombre (el filial salía dos veces),
  y el CD Badajoz se quedaba fuera de Segunda porque se tomaba por el club refundado en 2012. Las listas de temporadas
  pasadas que ya estaban guardadas se vuelven a pedir una vez con el arreglo. (Aviso de Altza en el foro.)

## 1.26.1220.2114 · 20 de diciembre de 2026

### 🐛 Arreglos

- **«Descargar mod» daba «error 500» al final si el nombre del mod llevaba tildes o eñes** (por ejemplo «Fútbol»).
  El ZIP se preparaba bien, pero fallaba al entregarlo. Ahora se descarga con su nombre tal cual. (Aviso de eboke
  en el foro.)

## 1.26.1220.1623 · 20 de diciembre de 2026

### ✨ Novedades

- **Alineación: doble clic en un jugador abre su ficha.** Funciona en la lista, en las camisetas del campo y en el
  banquillo. Si tienes intercambios sin guardar, pregunta antes de salir. (Sugerencia de Altza en el foro.)

## 1.26.1219.2117 · 19 de diciembre de 2026

### 🐛 Arreglos

- **PCF 5.0 y 6.0: «Crear jugador» decía que no quedaban fichas libres cuando sí quedaban.** Al contar las fichas de
  jugador ocupadas se sumaban también las de los jugadores que cada equipo tenía en el juego original y que ya no
  están, porque se fueron al actualizar a la temporada nueva. Un mod con la base ampliada a 61 países y 19.411
  jugadores salía con las 22.060 fichas ocupadas. Ahora solo cuentan los jugadores que de verdad están en algún
  equipo: vale para crear jugadores, pasarlos a un club, ampliar países y actualizar plantillas. Basta con abrir el mod
  con esta versión; no hay que volver a actualizarlo.

## 1.26.1219.1410 · 19 de diciembre de 2026

### ✨ Mejoras

- **Alineación más despejada.** «Once por media» se queda solo en la barra, junto a la formación. «Dorsales 1-11 al
  once» y «Numerar por posición» siguen ahí, juntos en el menú «Dorsales».
- **Las ventanas de abrir y guardar recuerdan la carpeta.** Se abren en la última carpeta de la que elegiste algo, en
  vez de empezar siempre en tu carpeta personal: escudos, camisetas, tipografías, imágenes en bloque, ISO, importar
  mods y guardar ficheros.

### 🐛 Arreglos

- **«Crear jugador» con el mod lleno dice por qué no puede.** Si la base ampliada a muchos países ha gastado todas las
  fichas de jugador que admite PCF 5.0/6.0, salía el aviso genérico «algo ha fallado». Ahora explica el motivo y cómo
  liberar sitio: borrar los equipos añadidos que no uses (Equipos → Explorar → Libres → «Borrar los añadidos») o
  ampliar menos países.

## 1.26.1218.1210 · 18 de diciembre de 2026

### 🐛 Arreglos

- **PCF7: la partida ya no se cierra al empezar una temporada por un grupo de 2ª B con huecos.** El MANAGER.EXE
  guarda una reserva fija de 5 equipos para sustituir a los filiales que tienen que dejar la 2ª B. De fábrica son los
  5 clubes españoles sin liga, pero en un mod esos códigos pueden ser equipos que ya juegan. El juego los metía en una
  segunda plaza y, cuando subían, el grupo se quedaba con huecos: al arrancar la liga siguiente, «el manager no ha
  podido continuar». Ahora, al generar el mod, la reserva apunta a clubes que de verdad no juegan ninguna liga. Las
  partidas ya empezadas llevan la reserva vieja dentro: hay que empezar una nueva con el mod generado otra vez.

## 1.26.1217.1111 · 17 de diciembre de 2026

### 🐛 Arreglos

- **«Equipación del simulador» vuelve a salir en PCF 5.0 y 6.0.** La pestaña de Gráficos → Escudos y equipaciones
  desaparecía en todas las instalaciones, porque dependía del catálogo de equipaciones prehechas, que la app no lleva.
  Ahora sale siempre que el juego tenga la equipación del simulador: puedes ver la 1ª y la 2ª, descargarlas, editar el
  dibujo e importarlas.
- **Escudos que se actualizaban transparentes.** Con la fuente «Transfermarkt en vivo», escudos con zonas blancas como
  el del Real Valladolid llegaban con el blanco borrado y en el juego salían transparentes. Ahora esos huecos se
  rellenan de blanco también cuando los rodea un borde suavizado.

## 1.26.1216.1400 · 16 de diciembre de 2026

### ✨ Mejoras

- **El dibujo de la táctica ya no amontona a los jugadores (PCF7, PCF2000 y PCF2001).** Estos juegos guardan 40
  posiciones por jugador, una por cada zona del balón, y la pestaña Táctica pintaba la media de las 40. Dos jugadores
  que se cruzan de banda acababan con la misma media y salían uno encima del otro, aunque en el partido nunca
  coincidan: el 8 y el 11 del Tenerife de fábrica, por ejemplo. Ahora cada disposición pinta una situación real del
  partido: **Normal**, con el balón en el centro del campo; **Repliegue**, la misma sin el balón; y **Ataque**, con
  el balón pasado el medio campo. Arrastrar sigue moviendo lo mismo que antes, y la ficha queda donde la sueltas. En
  PCF2001 los clubes con fichas pegadas en el dibujo pasan de 53 a ninguno.

## 1.26.1216.1144 · 16 de diciembre de 2026

### 🐛 Arreglos

- **«Elegir club» no encontraba nada en temporadas pasadas.** Con Transfermarkt como fuente, buscar «Fútbol Club
  Barcelona» con la 98-99 decía «Sin resultados»: solo se miraban los clubes ya descargados de esa temporada, y en la
  app al principio no hay ninguno. Ahora se busca en Transfermarkt y sale cualquier club, con su plantilla de la
  temporada elegida.

## 1.26.1215.2101 · 15 de diciembre de 2026

### ✨ Mejoras

- **Media del equipo en la plantilla.** Como en el editor web, en la pestaña Plantilla de cada equipo tienes «Media
  del equipo: 77 → [número] Aplicar», con «y el resto» y «Restaurar medias»: sube o baja la media de toda la
  plantilla de una vez. Antes solo estaba en Club → Datos del club, al final del formulario.

### 🐛 Arreglos

- **PCF 6.0 Oro con otro año: pantallas con los colores revueltos.** Al descargar un mod con el año de la temporada
  cambiado, el `manager.exe` llevaba reescritas las dos rutinas que calculan el día de la semana, y el juego arrancaba
  con la pantalla de inicio y las siguientes descompuestas. Ahora el `manager.exe` sale igual que el del editor web,
  que va bien. Afecta a 5.0 y 6.0; en PCF 2001 la segunda rutina también se deja como la trae el juego. Vuelve a
  descargar el mod para tener el `manager.exe` bueno.
- **PCF7 con otro año: el día de la semana ya no se corrige solo.** Es el mismo tipo de retoque en el código del
  juego y no está probado en partida, así que al cambiar el año ya no se aplica. La casilla «Corregir el día de la
  semana» sigue junto al año, marcada como en pruebas, para quien quiera probarla.
- **Temporadas pasadas en PCF7, 2000 y 2001: fotos de Dinamic.** Con «Conservar a los jugadores que ya están en la
  base» (marcada por defecto en las temporadas pasadas), esos jugadores se quedaban con la foto del juego original
  aunque marcaras «Fotos»: al pasar un PCF7 a la 95-96 casi toda la plantilla salía con las fotos de siempre. Ahora
  también reciben la foto de hoy. Si no se encuentra ninguna, conservan la de Dinamic, nunca la silueta.

## 1.26.1215.0032 · 15 de diciembre de 2026

### 🆕 Novedades

- **CSV de un solo equipo.** En Herramientas → CSV por país puedes elegir un equipo en vez de todo el país: el ZIP trae
  solo sus filas. Se vuelve a subir igual, con su país elegido.

### 🐛 Arreglos

- **ISO de PCF 4.0 y 5.0 que no se reconocían.** Si la base del CD no era exactamente la que conozco (otra tirada,
  como la 4.5), la ISO se quedaba solo con el PCF 3.0 que trae al lado y no decía nada. Ahora sale también, avisando
  de que su base es distinta, y se usa tal cual si el editor la puede abrir.
- **CD de PCF 5.0 Oro y 6.0 Oro:** ahora dicen que también traen PCF 4.0 (recortado, sin las fotos de estadios ni los
  escudos grandes) y, el de 6.0 Oro, PCF 5.0 comprimido dentro de su instalador. Ninguno de los dos se puede usar
  desde ese CD; para editarlos hace falta la ISO de su propio CD.
- **Temporadas pasadas: filiales con la plantilla del primer equipo.** Si un filial no estaba en las fuentes, se
  buscaba por su nombre y podía quedarse con el primer equipo: el Athletic B de la 97-98 salía con la plantilla
  entera del Athletic. Ahora solo vale un filial de verdad, de su país y de su club (Bilbao Athletic, Real Madrid
  Castilla, Atlético Madrileño, Barcelona Atlètic, Deportivo Fabril, Deportivo Aragón, Rayo Cantabria, Sporting
  Atlético, Sevilla Atlético, Valencia Mestalla, Betis Deportivo, Valladolid Promesas…); si no hay ninguno seguro, el
  equipo conserva la que tenía.
- **Barcelona B, Real Madrid B y Atlético B no se actualizaban:** la búsqueda en Transfermarkt llevaba las comillas
  del nombre del juego («"B"») y fallaba.
- **«Actualizar una selección de equipos…» iba siempre con la temporada actual:** ahora usa la temporada elegida.
- En temporadas pasadas, el aviso de los equipos que no se actualizan ya no dice «no hay plantilla actual»: dice que
  Transfermarkt no tiene su plantilla de esa temporada. Pasa con muchos equipos de 2ª B de los 90.

## 1.26.1214.1113 · 14 de diciembre de 2026

### 🆕 Novedades

- **Actualizar con temporadas pasadas.** Con Transfermarkt como fuente, en «Actualizar» puedes elegir cualquier
  temporada desde la 90-91 para armar un mod retro: plantillas, dorsales y entrenadores de esa temporada en todos
  los países a la vez. Las medias salen del valor de mercado de la época (las de EA son las de hoy) y las fotos son
  las actuales del jugador. También se puede elegir la temporada al sincronizar una plaza con un club y al volver a
  buscar las fotos de una plantilla. El selector ya existía, pero en la app no aparecía nunca.

## 1.26.1213.1937 · 13 de diciembre de 2026

### 🆕 Novedades

- **PCF 7: Serie A con 20 equipos.** En MANAGER.EXE hay un ajuste nuevo para que la Serie A se juegue con 20
  equipos: 38 jornadas, clasificación de 20 y descienden los cuatro últimos. Al activarlo eliges los dos equipos
  que entran, de cualquier país, entre los que no juegan ninguna liga; pasan a ser italianos. Desde entonces la
  Serie A tiene 20 plazas en Competiciones y en «Actualizar», y el calendario sigue el orden de la lista y el año
  del mod. Funciona con cualquier Serie A, también con la de tu mod: el parche original solo aceptaba la suya y
  daba «incompatible» con todas las demás.
- **PCF 7: 1ª RFEF.** Otro ajuste convierte la 2ª B en la 1ª RFEF: dos grupos de 20 en vez de cuatro, y suben
  directos los dos primeros de cada grupo. Los equipos españoles que se quedan sin liga pueden jugar la Copa del
  Rey y sustituir a un filial que baje; esa reserva se hace sola al descargar con los equipos de tu mod.
- Los dos vienen de la v7.9 del editor HTML de PCF 7 que comparte la comunidad, comprobados byte a byte. Las
  partidas guardadas con la estructura anterior dejan de servir.

### 🐛 Arreglos

- **Plantilla, Gráficos del equipo, Entrenador y Actualizar seguían en el equipo anterior.** Si elegías otro equipo
  en la ficha del equipo y volvías a una de esas pantallas, seguía enseñando el de antes (por ejemplo, tras quitar
  un jugador duplicado y pasar al siguiente equipo) y había que cerrar el mod y volver a abrirlo. Ahora siguen al
  equipo elegido; en Actualizar, el botón de actualizar el equipo ya no apunta al anterior.

**Repaso general de la aplicación.** He revisado Houdini pantalla a pantalla en las siete ediciones; esto es lo
que estaba mal:

- **Datos que se perdían o se guardaban en el sitio equivocado**
  - Si se cambiaba de equipo mientras llegaba una respuesta lenta, esa respuesta se pintaba, o se guardaba, en el
    equipo nuevo. Pasaba en la ficha del jugador, en el entrenador, en la plantilla y en los gráficos (escudo,
    camiseta, foto desde internet). Ahora cada respuesta solo vale para el equipo que la pidió.
  - Si el disco estaba lleno o el antivirus bloqueaba un fichero, el mod no se guardaba y no se avisaba. Ahora
    se reintenta y, al cerrar, Houdini avisa de los mods que no se han podido guardar antes de salir.
  - La altura, el peso, el dorsal y el slot ocupan un byte en el fichero: si se ponía más de 255, se guardaba
    otro número sin avisar (una altura de 300 quedaba en 44). Ahora no se puede pasar de 255, y en la lista de
    la plantilla el dorsal ya no se queda en 99.
  - Lo escrito en la lista de la plantilla se perdía al pasar a Fichas. En «Mejores jugadores» se perdía al
    buscar, filtrar u ordenar. En los nombres de cantera y de país se perdía al elegir otro país o idioma. Ahora
    se pregunta antes.
  - PCF 3: dos cambios rápidos en las tablas de competiciones podían escribir en el campo equivocado.
  - PCF 4: los colores de la equipación sin guardar se perdían al cambiar de equipo. Ahora se pregunta si
    guardarlos.
  - «Aplicar al juego» con el juego abierto dejaba unos ficheros nuevos y otros viejos. Ahora, si no puede
    cambiarlos todos, no cambia ninguno y lo dice.
  - Si al volver a preparar un juego fallaba el último paso, la base anterior desaparecía. Ahora se recupera.
- **Fallos al usar la app**
  - Ya no pueden abrirse dos Houdini a la vez: se pisaban los autoguardados de los mismos mods. Al abrir el
    segundo, sale el que ya estaba abierto.
  - Al cerrar con una tarea larga en marcha, el programa seguía vivo sin ventana. Ahora se cierra del todo.
  - Si se abría un mod mientras otro seguía cargando, se quedaba abierto el que acababa último. Ahora se queda el
    último que pediste.
  - En los diálogos de progreso y en el de actualizaciones, Esc y la X no cancelaban.
  - Los errores al abrir o guardar un fichero en Windows (permisos, OneDrive) cerraban la operación sin decir
    nada.
  - PCF 5.0/6.0: doble clic en «Duplicados» daba error en vez de abrir la ficha.
  - PCF 4: la tecla Supr quitaba jugadores aunque esa edición no lo permite.
  - PCF 3: después de intercambiar la división de dos equipos, la ficha enseñaba el otro equipo.
  - Un valor del fichero que no estaba en las opciones dejaba el desplegable vacío. Ahora sale con «(del
    fichero)».
  - «Dorsales 1-11» y «Dorsales por orden» no tenían en cuenta la alineación cambiada y sin guardar.
  - En el editor hexadecimal, escribir en la columna de texto cambiaba bytes que no se habían tocado.
  - En Actualizar, el botón se quedaba en «Importando…» si la tarea se había lanzado o terminado desde Tareas.
    Y ya no se puede cambiar la fuente de datos con una actualización en marcha: quedaba con dos fuentes mezcladas.
  - «Reanudar» una actualización de una temporada pasada seguía con la temporada actual: la mitad de los equipos
    quedaban de una y la otra mitad de otra.
  - En Competiciones, un arrastre o un clic mientras se guardaba otro cambio parecía hecho y no se guardaba. Si
    guardar un participante fallaba, el desplegable enseñaba lo que no se había guardado.
  - En el editor de textos .GRC el cursor saltaba al final con cada tecla.
  - Las listas de equipos de cada pantalla no se enteraban de los equipos nuevos, renombrados o movidos hasta
    volver a abrir el mod.
- **Modo oscuro:** avisos y notas con texto claro sobre fondo casi blanco, ilegibles. Ahora siguen el tema.
- **Linux:** los puntos de restauración (y los cambios del editor hexadecimal) podían no volver a abrirse.
- **Linux:** en distribuciones sin `libxcb-cursor`, Houdini no arrancaba («could not load the Qt platform plugin
  xcb»). Ahora la AppImage la lleva de respaldo.
- **Windows:** al actualizar, quedaban módulos de la versión anterior que podían cargarse en lugar de los nuevos.

## 1.26.1213.1210 · 13 de diciembre de 2026

### 🆕 Novedades

- **Nuevo mod desde la ISO del CD original, sin instalar el juego.** Al crear un mod ya no hay que buscar la
  carpeta del juego instalado: eliges la imagen (ISO, .bin/.cue, .img, .mdf o .nrg) de tu CD original y Houdini
  reconoce el juego y copia lo que necesita. Tu ISO no se toca. Si el CD trae más de un juego (las Ediciones de
  Oro traen también PCF 3.0), te pregunta con cuál vas a trabajar. Solo valen los CD originales: si la base de
  la imagen está modificada, te lo dice y no la usa. Los juegos que ya tienes listos salen debajo, para no tener
  que elegir la ISO en cada mod.
- **PCF 7, PCF 2000 y PCF 2001 también desde sus CD.** Su base va dentro del instalador del CD, y Houdini la saca
  sin ejecutar nada, en Windows, Mac y Linux:
  - **PCF 7** pide después la ISO del CD de la Extensión (o la del CD de PCF 7, si empiezas por la Extensión).
  - **PCF 2000**, igual: el CD del juego y el de la Extensión.
  - **PCF 2001** pide después la carpeta con las 13 actualizaciones oficiales (PCFACT01.exe… PCFACT12.exe y
    PCFPATCH.EXE, tal como se descargaron, o la ISO que las contiene) y las aplica en su orden con el parcheador
    original, para dejarlo en la versión 3.6. No se ejecuta ninguna: tarda medio minuto.
- **Importar un mod de un juego que aún no tienes** te pide directamente la ISO de ese juego y lo importa a
  continuación.

### ✨ Mejoras

- **Fuera «Configuración → Juegos».** Los juegos se preparan solos al crear el mod desde la ISO, así que la
  pantalla para elegir carpetas ya no hace falta. Los juegos que ya tenías listos siguen ahí: salen en «Nuevo mod».
- **PCF 7: «Corregir el día de la semana» viene marcada.** Al cambiar el año, el calendario se corrige solo;
  desmárcala solo si notas algo raro.

## 1.26.1212.1531 · 12 de diciembre de 2026

### 🆕 Novedades

- **Escudos y fotos idénticos al Escudero y al Fotero PCF, en todos los ordenadores.** Houdini lleva ahora dentro
  la misma conversión que usan el Escudero PCF y el Fotero PCF de Mourg5, así que los escudos y las minifotos que
  subas salen exactamente iguales que con sus herramientas, píxel a píxel, en Windows, Mac (Apple y Intel) y Linux.
  Antes, sin esa pieza, el programa hacía una conversión parecida pero no idéntica. No tienes que instalar nada.
- **PCF 2000 y PCF 2001: bandera animada de cualquier país.** En **Gráficos → Banderas** sale ahora la bandera
  que ondea en el juego (80×60) y se cambia como la normal. Sirve un GIF animado (se lleva a 80×60 y a los 32
  fotogramas de la máscara del juego, respetando sus tiempos) o una imagen quieta, que se pone a ondear con la
  misma forma que las de fábrica. Va como fichero suelto (`DBDAT\ANIBAND\baNNNN.gif`), así que vale también para
  los países que el juego no trae animada (de fábrica solo hay 72). Si el país sí la trae, se cambia además
  dentro de `aniband.pak`, y lo que subas desde Pantallas del juego pasa por la misma conversión.
- **PCF 2000 y PCF 2001: foto de la pantalla del estadio para cualquier club.** La pestaña **Estadio** sale en
  todos los equipos: la foto va a `DBDAT\ESTADIOS\` con el número del equipo, a 320×240, que es la que enseña la
  pantalla «Estadio» del juego (en vez del estadio dibujado que crece con las gradas). Si el club trae foto en la
  base de datos, se cambia también. Con **Volver al original** se quita.
- **Todas las banderas en la lista.** Gráficos → Banderas enseña todos los países del juego, no solo los que
  tienen equipos en el mod (los demás, bajo «Resto de países»).
- **Escudos y banderas desde una URL.** Escribe la dirección de la imagen y se baja desde tu ordenador; la
  conversión es la de siempre (en 2000/2001, una sola imagen da el escudo pequeño y el diminuto).
- **Quitar lo que has puesto.** «Quitar escudo» en el escudo del equipo y «Quitar foto» en la ficha del jugador:
  se va lo que subiste y vuelve lo que trae el juego.
- **Entrenadores en PCF 7, 2000 y 2001.** Nueva función **Entrenadores → Buscar entrenador**, con toda la base
  (también los que no tienen equipo), filtros «Solo libres» y «Solo en varios equipos», y botones para ir a su
  equipo o traspasarlo. En la ficha del entrenador del equipo, **«Cambiar / crear entrenador…»** pone a otro de la
  base (sale de su club; si ese club se queda sin nadie, recibe al que sale) o crea uno nuevo directamente en el
  equipo.
- **Edadero avanzado.** En **Jugadores → Edades** el desplazamiento de años se puede limitar a los jugadores de
  una media, a los nacidos entre dos años o a los que elijas a mano. Además sugiere los años que hay que sumar
  para llevar el mod a la temporada actual, con un botón para usarlos. La cantera de fábrica sigue protegida.
- **Formación por equipo en 2000 y 2001.** La alineación del equipo dice qué formación tiene y deja cambiarla
  por otra de las del juego. En **Competiciones → Cambios en bloque**, la formación se puede poner desde una tabla
  con todos los equipos (filtro por nombre o país y por formación, selección múltiple) y se puede deshacer el
  último cambio.
- **Extracomunitarios: revisar antes de nacionalizar.** El botón «Revisar la lista…» enseña quién se
  nacionalizaría, con doble clic a su ficha, y deja nacionalizar a todos o solo a los elegidos. También se puede
  limitar a los jugadores de una nacionalidad.
- **Buscadores sin tildes y por palabras.** El buscador de jugadores encuentra «raul gonzalez» o «gonzalez raul»
  sin tildes (también ø, ł o ß) e incluye los libres y los jugadores sin equipo. Los desplegables de país de la
  ficha del jugador y de los cambios en bloque se pueden escribir para buscar, también sin tildes.
- **Más filtros en «Mejores jugadores»** (PCF 7, 2000 y 2001): nacionalidad del jugador, rol, pie, altura, peso y
  el mínimo y el máximo de cualquier atributo.
- **Revisar equipos en «Explorar»** (PCF 7, 2000 y 2001): los que no tienen entrenador, los que tienen varios, los
  que apuntan a un estadio que no existe, los que tienen menos de 16 inscritos y los que tienen filial.
- **Fichar sin cerrar la ventana.** «Fichar jugador» tiene la casilla «Mantener abierta» para fichar varios
  seguidos, y si el jugador no está en la base se puede crear directamente en el equipo.
- **Media de varios jugadores a la vez.** En la plantilla, «Media ±…» sube o baja la media de los jugadores
  marcados (cada uno sobre la suya) y se puede restaurar.
- **Exportación completa en CSV.** «Exportar todo el mod…» baja todos los países en un ZIP, y en PCF 7, 2000 y
  2001 el CSV trae columnas nuevas: estilo de juego, grupos de 2ªB y 3ª, filial, pie, peinado, vello facial,
  situación y dorsal secundario.
- **Códigos de jugador.** Cuando el número de jugador llega al máximo que admite la foto, se reutilizan los huecos
  libres en vez de dar la vuelta.
- **Competiciones de PCF 2001, completas.** En Competiciones → Participantes salen ahora las copas europeas e
  internacionales enteras: la Copa de Europa (1ª y 2ª ronda previa y fase de grupos), la UEFA (77 plazas), la
  Intertoto, la Supercopa de Europa, la Libertadores, la Intercontinental, las dos plazas de cada supercopa (España,
  Charity Shield e Italia) y el Trofeo de Campeones de Francia. Antes solo se podían cambiar unas pocas plazas
  sueltas; si tu mod las tenía cambiadas, se conservan. Las que el juego lleva dentro de su programa solo se
  escriben si el `manager.exe` es el que esperamos.
- **Copas sin repetidos (PCF 7, 2000 y 2001).** Al elegir un participante ya no se puede meter a un club que ya
  está en esa copa, ni a un equipo especial (selecciones, canteras, libres), ni a un filial en la Copa del Rey o en
  la de Alemania. Y si eliges a un club que ya juega otra copa que la excluye (la UEFA y la Copa de Europa, las dos
  rondas de entrada de la Copa del Rey…), se **intercambian las dos plazas** y te lo dice.
- **«Configurar copa» y «Verificar duplicados»** en Participantes. «Configurar copa» rehace la Copa del Rey, la
  F.A. Cup, la Worthington y las copas de Francia y Alemania desde tus divisiones, con la regla del juego: cada club
  entra en la ronda que le toca por su categoría, sin filiales (su sitio lo ocupa el mejor club no filial de la
  categoría de abajo) y, en la Worthington, los ingleses que juegan en Europa entran más tarde. Sobre el juego sin
  tocar da exactamente lo que trae. «Verificar duplicados» busca clubes repetidos, en dos copas que se excluyen o
  filiales donde no pueden jugar. Al actualizar las plantillas de un país, sus copas se configuran solas.
- **Copa del Rey en PCF 2000:** ya se puede ver y cambiar, y sigue a las divisiones como en 2001 y PCF 7.
- **Elegir participante, más cómodo:** el buscador tiene filtro de país con su bandera, enseña la media de cada
  equipo y en qué competiciones está ya, y marca en rojo los que ya juegan esa competición o no pueden jugarla.
- **Rondas a la vista:** en la Copa de Italia (liguilla, ronda 1 y ronda 2), la F.A. Cup, la Worthington y la Copa
  del Rey cada plaza dice en qué ronda entra el club.
- **Orden de liga y «Calendario aleatorio» (2001 y PCF 7).** En las ligas extranjeras, cuyo calendario va fijo en
  el juego, puedes **arrastrar** un equipo en Competiciones → Divisiones para cambiar su plaza y con ella sus
  partidos, o pulsar «Calendario aleatorio» para repartirlos al azar. En 2001 la lista sale en el orden de la
  primera jornada.
- **Promedios argentinos al día (2001):** al actualizar Argentina, cada club de sus tres divisiones tiene su fila de
  promedios; los que llegan empiezan a cero, como un recién ascendido, en vez de heredar los puntos del que se fue.
- **Revisar** avisa de equipos repetidos en las copas, de filiales en la Copa del Rey o la de Alemania y de la Copa
  del Rey, la F.A. Cup o la Worthington desfasadas tras recolocar divisiones, y las dos últimas se arreglan solas.

- **PCF 7: reglas del juego en «MANAGER.EXE».** La sección **MANAGER.EXE** del mod de PCF 7 (con la extensión) trae
  trece apartados nuevos para cambiar reglas que el juego lleva escritas en su programa. Se aplican al `MANAGER.EXE`
  que va en la descarga; tu juego no se toca hasta que instalas el mod.
  - **Año de comienzo:** el juego puede empezar en cualquier año entre 1999 y 2046. Se cambian los 1.160 valores
    de año del programa, también el tope del «efecto 2000», así que los nacidos después de 2000 tienen bien la
    edad. Al cambiarlo, los jugadores del mod conservan su edad (o, si lo eliges, se quedan sus fechas), y las
    plantillas que importes después se adaptan al año elegido: con el año actual, edades reales. También se
    cambia desde Competiciones → Temporada.
  - **Comunitarios:** elige qué nacionalidades cuentan como comunitarias (con atajos para la UE de los 27, el Espacio
    Económico Europeo y los países del Acuerdo de Samoa). El mod lleva un `comunitarios.txt` y el juego aprende a leerlo.
  - **Extracomunitarios:** cuántos puede tener cada equipo en la plantilla y cuántos puede alinear, competición por
    competición, o sin límite. Sustituye a los dos topes que había hasta ahora.
  - **Límite de plantilla** y **cambios por partido**.
  - **Economía:** ofertas de televisión y de vallas, e ingresos por entradas.
  - **Gradas:** cuánto tarda y cuánto cuesta ampliar el estadio.
  - **Personal técnico:** plazos del secretario técnico, del ojeador y de la cartera de fichajes, y capacidad del
    entrenador de juveniles.
  - **Mercado:** cómo busca fichajes la máquina.
  - **Progreso de jugadores:** cuánto suben los jóvenes y cuánto bajan los veteranos.
  - **Retirada y renacimiento:** a qué edad se retiran y a qué edad reaparecen.
  - **Calendario:** fechas de los amistosos de pretemporada y de las jornadas de Segunda.
  - **EuroPromanager:** el Euromanager empieza con ofertas de las cinco ligas, como un Promanager.
  - **Correcciones:** el juego ya no se queda colgado para siempre en el sorteo de selecciones, y opción de jugar
    sin CD.

  Cada ajuste comprueba antes que el `MANAGER.EXE` es el que espera; si no lo es, no aparece y no se toca nada.
  **Prueba el mod en el juego antes de repartirlo.**

- **PCF 2001: reglas del juego en «manager.exe».** La sección **MANAGER.EXE** llega también a PCF 2001, con lo
  mismo que hacía el editor de 2001 y comprobado byte a byte contra él:
  - **Año de comienzo** (2000–2100), con el día de la semana del calendario corregido. Los jugadores conservan su
    edad y las plantillas que importes después se adaptan al año.
  - **Comunitarios**, **comunitarios por liga** (excepciones en cada una de las 9 ligas) y **cupo de
    extracomunitarios por liga** (en plantilla y alineados, de 1 a 99 o sin límite; el aviso del juego cambia al
    número nuevo).
  - **Salarios y cláusulas:** el multiplicador, de 1,5 a 4,0.
  - **Corrección de `gfxwin.dll`** contra los cierres del juego, como casilla.

  Y en PCF 7, la casilla **«Corregir el día de la semana»** junto al año de comienzo.
- **Configuración → «Acerca de»** (antes «Ayuda»), ahora con los **créditos** completos: los editores y proyectos
  de la comunidad de los que hemos aprendido o portado funciones, Escudero y Fotero PCF, las fuentes de datos, el
  software libre y toda la gente del foro que prueba, reporta y propone. Gracias a todos.
- **Alineación en el campo, con camisetas (todas las ediciones):** en Equipos → Alineación, el botón «Campo»
  enseña el once sobre el campo, colocado según la táctica, cada jugador con su camiseta, su dorsal y su nombre.
  Se intercambian igual que en la lista (clic en uno y luego en otro). En la pestaña «Camiseta» se diseña la de
  cada equipo: colores, patrón, mangas, dorsal, nombre en la espalda, tipografía (también una tuya en .ttf),
  color del portero o una imagen propia. De entrada salen los colores de la equipación del simulador. Es solo
  para verlo en Houdini: no cambia nada en el juego.
- **Edadero (PCF 7, 2000 y 2001), en Jugadores → Edades:** antes de aplicar enseña a cuántos jugadores afecta y
  de qué años a cuáles; quien nació un 29 de febrero pasa al 28 si el año nuevo no es bisiesto; si algún
  jugador fuera a quedar con un año imposible no se toca nada; y hay un botón para deshacer el último.
- **Importar plantillas conservando a los que ya están (PCF 7, 2000 y 2001).** En **Actualizar** hay una casilla
  nueva, **«Conservar a los jugadores que ya están en la base»**: si un jugador de la fuente ya tiene ficha en el mod
  (mismo año de nacimiento, mismo nombre y misma nacionalidad), se lleva su ficha al equipo con sus medias, textos,
  cara y foto, y solo se le ponen al día la fecha, el dorsal y las nacionalidades. Así no se pierden las fichas de
  Dinamic ni las que hayas retocado, y nadie sale repetido en dos equipos. Viene marcada en las temporadas pasadas.
  Otra casilla, **«Reutilizar fichas de jugadores libres antiguos»** (desmarcada), hace que los que no caben en el
  equipo ocupen la ficha de un retirado sin equipo en vez de crear una nueva.

- **Fichas de PCF 7, 2000 y 2001, más completas:**
  - **Meter y sacar de la plantilla:** en Jugadores → Plantilla, marca jugadores y pulsa «Sacar de la plantilla» o
    «Meter en la plantilla». Siguen en el equipo; solo cambia si tienen ficha con el club. Arriba ves cuántos
    hay inscritos y cuántos sin ficha.
  - **Atajos en la plantilla:** Ctrl+C copia los nombres, Ctrl+T traspasa y Supr quita del equipo (pide
    confirmación). Sirven con los marcados o con las filas elegidas.
  - **Generar medias según el puesto:** en la ficha del jugador, «Según el puesto» rehace sus 15 medias con el
    reparto del juego para portero, defensa, medio o delantero, y deja la media que pongas. «Restaurar» lo
    deshace.
  - **Entrenador básico o completo:** en la ficha del entrenador, un botón lo pasa de una a otra. Si lo vuelves a
    hacer completo, recupera sus textos.
  - **Media al azar y edad del equipo:** en la ficha del equipo, una media al azar entre dos valores para todos
    los inscritos, y sumar o restar años a su edad.
  - **Presupuesto en euros:** junto al presupuesto (en millones de pesetas) sale su equivalente en euros.
  - **Ficha del estadio (2000 y 2001):** el botón «Ficha del estadio…» edita el nombre, el país, el año, las
    medidas, los aforos y la latitud. Además, dice qué clubes lo comparten: el cambio se aplica a todos ellos.
    Al cambiar de estadio, la lista enseña todos los clubes que juegan en cada uno.
  - **Pase largo:** junto al % de toque se ve el % de pase largo que resulta.
- **Aplicar al juego:** en Archivo → Descargar mod, «Aplicar al juego…» prepara el mod y lo copia en la carpeta
  del juego instalado. Antes guarda en `HOUDINI_BACKUP` (dentro de esa carpeta) una copia de cada fichero que va
  a sobreescribir. «Deshacer la última aplicación…» deja la carpeta como estaba.
- **PCF 5.0: fotos de los árbitros.** En **Pantallas del juego → Árbitros** salen las 41 fotos de los árbitros
  de 5.0 y se cambian como cualquier otro gráfico. Si ya tenías 5.0 en **Configuración → Juegos**, vuelve a
  elegir su CD o su carpeta para que se copie el fichero de los árbitros (`DBDAT\BIGARBIT.PKF`). La Edición de
  Oro de 5.0 no trae fotos de árbitros.
- **Gráficos de Infofútbol en 5.0 y 6.0.** En Pantallas del juego salen también «Infofútbol: gráficos»
  (`INFOFUT\INFOGRAF.PKF`) y «Infofútbol: fondos» (`BMP.PKF`). Ojo: el instalador del juego no los copia al
  disco duro, se quedan en el CD. Si ya tenías la edición configurada, vuelve a elegir su CD para que se copien.

### ✨ Mejoras

- **«CSV por país», a la vista.** Tiene su propia entrada en la columna de la izquierda, debajo de «Traspasar
  datos». Antes era una pestaña dentro de «Traspasar datos» y costaba encontrarla.
- **Plantillas importadas más fieles:**
  - El nombre largo sale al estilo de Dinamic, con el apellido en mayúsculas («Martin ODEGAARD»), también en
    PCF 5 y 6. Antes iba tal cual lo escribe la web.
  - Si EA no conoce al jugador, la pierna buena se toma de la columna «Pie» de Transfermarkt: decide si un central
    va a la izquierda o a la derecha y la media de «pie». Antes, sin EA, todos eran diestros.
  - «Interior derecho» e «interior izquierdo» son ahora el centrocampista de banda, igual que con EA y con la web
    en inglés.
  - Muchos más países reconocidos (Martinica, Curazao, Groenlandia, la RDA, la URSS, Zaire…). Los que el juego no
    tiene se avisan al final en vez de cambiarse en silencio por el país del equipo.
  - Letras como «ə» o «ý» ya no salen como «?», y los nombres de estadio en mayúsculas pasan a «Estadio José Zorrilla».
  - Al final de la actualización se avisa de los jugadores sin fecha de nacimiento, con la fecha incompleta o sin
    altura (a los que se les ha puesto un valor por defecto).
- **Entrenador:** si el de la fuente es el mismo que ya tenía el equipo, conserva su biografía (en las temporadas
  pasadas de 2001 se perdía). Se reconoce también al entrenador interino, y un equipo sin entrenador recibe uno.
- **Estadio y club (2000 y 2001):** un equipo sin estadio recibe uno, y al importar un club que entra en la plaza
  de otro se traen también socios, año de fundación, año del estadio, asientos, puestos de pie y medidas del campo.
- **Fotos de BeSoccer:** dos jugadores no pueden llevarse la misma foto, y con dos del mismo apellido manda la
  inicial: «I. Williams» ya no recibe la cara de Nico.
- **Escudos con sitio para la sombra en PCF 5 y 6.** El juego pinta la sombra del escudo pequeño 3 píxeles a la
  derecha y abajo (2 en el diminuto). Los escudos que conviertes dejan ahora ese hueco libre, como los de fábrica,
  y la sombra ya no se corta ni tapa el dibujo.
- **Camiseta de las clasificaciones para los equipos nuevos (PCF 5 y 6).** En las tablas de clasificación el
  juego enseña una camisetita de cada equipo. Los que añades ya no salen ahí con el escudo, sino con una camiseta a
  juego con su equipación del partido: la del catálogo si elegiste una, o dibujada con sus colores si no.
- **Doble nacionalidad en PCF 5 y 6.** Al importar, un jugador con dos nacionalidades lleva la que le da plaza
  de comunitario en el juego (la lista de 1997, con Inglaterra, Escocia, Gales e Irlanda del Norte), y la otra
  queda como país de nacimiento, como en la base original: un argentino con pasaporte italiano ya no ocupa plaza
  de extranjero. En los Apertura sigue yendo el país real.

### 🐛 Arreglos

- **Cada partido en su día al cambiar el año.** Con otro año, las fechas del calendario caían en otros días de la
  semana. Ahora en PCF 5.0 y 6.0 la liga se sigue jugando en fin de semana y las copas, desempates y
  promociones entre semana, como en el original; en PCF 2001 y PCF 7 (con «Corregir el día de la semana») se
  corrigen también los desempates y las promociones. Vuelve a descargar el mod para que lo lleve.
- **PCF 6.0: fotos de los entrenadores.** Houdini tomaba del CD el `MINIENTR.PKF` de Infofútbol en vez del de
  la base de datos, y al cambiar la foto de un entrenador lo dejaba en `DBDAT\` en lugar del bueno. Ahora usa el
  de la base de datos. Si ya tenías configurado 6.0, vuelve a elegir su CD en Configuración → Juegos.
- **PCF 5.0 y 6.0: los gráficos editados van a su carpeta.** Las fotos de los árbitros (`BIGARBIT.PKF`) y los
  fondos de pantalla de 6.0 (`fondos.pkf`) se descargaban en la carpeta principal del juego, y el juego los lee
  de `DBDAT\`, así que los cambios no se veían. Ahora van a `DBDAT\`, y los de Infofútbol (también en PCF 7)
  van a `INFOFUT\` o `INFOSURF\`. Si ya los habías cambiado, vuelve a descargar el mod.
- **Alineación de los clubes de fábrica (PCF 7, 2000 y 2001).** Desde noviembre, a partir de la segunda descarga
  de un mod se renumeraban las posiciones en la plantilla de los clubes jugables a los que la descarga les cambia
  la táctica apelotonada de Dinamic. Era el mismo fallo que en septiembre cerraba el juego al entrar en
  Alineación. Ahora todas las descargas del mismo mod salen iguales y lo de fábrica se queda como está.
- **PCF 5.0: cambiar el año ya no toca una instrucción del juego.** Al cambiar la temporada en 5.0, Houdini
  cambiaba también un número del código que valía 1996 por casualidad (una posición de memoria, no un año). Ahora
  solo se cambian años de verdad. Si tienes un mod de 5.0 con el año cambiado, vuelve a descargarlo.
- **«Aplicar al juego» con ficheros de solo lectura (Windows).** Los juegos instalados desde el CD tienen sus
  ficheros como «solo lectura», y Windows no deja reemplazarlos: aplicar el mod o deshacerlo daba error. Ahora se
  les quita ese atributo antes de escribir, y al deshacer el original vuelve tal cual.
- **PCF 5.0 y 6.0: «Procedencia (año de llegada)».** El segundo texto de la ficha del jugador se llamaba «Club de
  debut», pero es el club del que llegó y el año («Barcelona (96)»).
- **Transfermarkt bloqueado.** Cuando Transfermarkt frena la conexión, su página de comprobación se tomaba por una
  plantilla vacía y el club se quedaba «sin plantilla». Ahora no se guarda, la actualización se para con un aviso
  claro («Transfermarkt ha bloqueado la conexión») y no sigue insistiendo equipo a equipo, que alargaba el bloqueo.
- **Jugadores sin foto con la silueta gris.** La silueta de «sin foto» de Transfermarkt se ponía como si fuera la
  foto del jugador (en las temporadas antiguas, a más de la mitad de la plantilla). Ya no se pone.
- **Divisiones (PCF 7, 2000 y 2001):** ya no se puede meter en una liga a un equipo especial (Juveniles Españoles,
  Jugadores Libres, las selecciones…), que dejaba la liga con un equipo que el juego no sabe jugar.
- **Un filial que sube a Segunda o a la 2. Bundesliga** ya no se cuela en la Copa del Rey ni en la de Alemania al
  descargar el mod.
- **Copa del Rey en PCF 5 y 6 al recolocar las divisiones.** El juego decide quién juega la Copa por el hueco que
  ocupa cada equipo, y un filial podía caer en un hueco de los que la juegan mientras un club de verdad se quedaba
  en uno de los de fuera. Ahora se intercambian dentro de la misma división o grupo, y si no da para todos se avisa.
- **Aforo del estadio (PCF 7, 2000 y 2001):** al cambiar el aforo total se guardaba ese total como asientos y
  se sumaba otra vez la gente de pie. Ahora el total es la suma de sentados y de pie, y se edita cada parte.
- **Latitud del estadio:** ya no se pierde al guardar y admite el hemisferio sur (de −90 a 90).
- **Ancho y largo del campo en 2000 y 2001:** como mucho 255 metros. Más allá se guardaba un número que no
  tenía nada que ver.
- **Camisetas de 2000 y 2001:** se guardaban en la carpeta de las fotos de estadio (BIGCAMP). Ahora van a
  RIDIESC, con el tamaño del juego.
- **«Convertir a jugable»** ya no deja vacía la trayectoria del jugador; la descarga también rellena las vacías.
- **Filiales:** un equipo solo puede ser filial de un club. Tampoco puede ser filial de sí mismo ni de su propio
  filial. Si eliges un filial que ya tenía otro club, se avisa y se le quita al otro.
- **Nombres vacíos:** el nombre corto del equipo y los nombres del jugador no pueden quedar vacíos.
- **Fecha de nacimiento imposible:** ya no se puede guardar un 31 de febrero. Día, mes y año se guardan juntos.
- **Topes de la ficha del jugador:** medias de 0 a 99; dorsal, altura y peso hasta 255 en PCF 7, 2000 y 2001.
- **Toque y contragolpe:** de 0 a 100 %. Antes llegaban a 255.
- **Referencias rotas:** si un equipo apunta a un jugador, entrenador o estadio que no existe, el Revisor lo
  avisa y lo repara, y la descarga lo sanea. También avisa de nacionalidades que no están en la tabla de
  países.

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
