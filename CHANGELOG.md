# Houdini Desktop · Historial de cambios

Todas las versiones de Houdini Desktop, de la más nueva a la más antigua. Cada una dice qué trae de nuevo, qué se ha
mejorado y qué se ha arreglado.

El número de versión es la fecha y la hora de la compilación: **1.26.1211.0051** es del 11 de diciembre de 2026 a las
00:51. Cuanto más alto, más nueva. La que tienes instalada sale en **Configuración → Acerca de**, y el programa te
avisa solo cuando hay una nueva.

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
