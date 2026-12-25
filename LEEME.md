# Veintiuno

Juego de preguntas para jugar con amigos, cada uno desde su móvil, por equipos con un solo móvil o tú solo. Cada pregunta tiene como respuesta un número del 0 al 10: vas pidiendo preguntas, sumas lo que crees que vale cada una y te plantas cuando creas que estás cerca de 21. Al final, el líder desvela las respuestas una a una y se ve quién se ha pasado.

- **Jugar:** https://ericrechevfx-cmyk.github.io/veintiuno/
- **Archivos:** `index.html` (el juego), `preguntas.js` (el banco de preguntas), `temas.js` (las preguntas exclusivas de cada tema) y `catala.js` (la traducción al catalán de todas las preguntas).
- **Idiomas:** castellano y catalán.

No tiene servidor propio: los móviles se conectan entre sí (WebRTC) y usan el servidor gratuito de PeerJS solo para encontrarse, igual que The Mind.

## Cómo se juega

1. Uno pulsa **Crear sala**: le sale un código de 4 letras. Esa persona es el **líder**.
2. Los demás abren el enlace, ponen su nombre y el código. También pueden escanear el **código QR** del líder o abrir el enlace de **Invitar**.
3. El líder elige el modo, el tema y la dificultad, y pulsa **Empezar**.
4. En cada pregunta marcas cuánto crees que es (0 a 10) y eliges **Otra pregunta** o **Me planto**.
5. Cuando todos se han plantado, el líder pulsa **Siguiente** para desvelar las respuestas una a una.
6. Se juegan las rondas que queráis: los puntos se van sumando hasta que el líder pulsa **Terminar y ver la clasificación**.

### Modos

| Modo | Cómo funciona |
|---|---|
| Todos juntos | Todos reciben las mismas preguntas a la vez. Cada uno decide en secreto cuándo plantarse. |
| Cada uno | Cada jugador recibe sus propias preguntas y va a su ritmo. |
| Equipos | Igual que «Cada uno», pero cada móvil es un equipo. Al entrar se pone el nombre del equipo («Pepe y Juan»); en la sala se puede cambiar con **Cambiar nombre**. |

### Jugar solo

En la portada, **Jugar solo**: eliges tema y dificultad y juegas tú contra las preguntas, ronda tras ronda, sumando puntos. También sirve para jugar todo un grupo como un único equipo con un solo móvil. No hace falta sala ni internet una vez cargada la página.

### Un solo móvil (equipos por turnos)

En la portada, **Por equipos**: se escriben los equipos («Pepe y Juan», «Sergio y Rodrigo»…), el tema y la dificultad. Os pasáis el móvil por turnos: cada equipo ve su pregunta, marca cuánto cree que es y pide otra o se planta. No hace falta sala ni internet una vez cargada la página.

### Idioma

El botón **Castellano / Català** está en la portada, en la sala y, durante la partida, en **Salir**. Cada móvil recuerda el suyo: en una misma sala, unos pueden jugar en catalán y otros en castellano con las mismas preguntas. La primera vez sale en catalán si el navegador está en catalán, y si no, en castellano.

### Temas

Además de **De todo**, se puede jugar solo con preguntas de un tema:

| Tema | Qué entra |
|---|---|
| Cine | Películas, sagas, actores y Óscar. |
| Series | Series de siempre, de plataformas y dibujos animados. |
| Música | Grupos, cantantes, Eurovisión, instrumentos y solfeo. |
| 60, 70, jazz y swing | La música de los años 60 (Beatles, Rolling Stones, Woodstock, Motown…), la de los 70 (ABBA, Led Zeppelin, Pink Floyd, música disco…) y el jazz clásico y el swing (Miles Davis, Louis Armstrong, Glenn Miller, Sinatra…), con algo de España, a partes iguales. Sus preguntas nuevas solo salen aquí; las de esa época que ya había en Música y en el banco general salen también aquí. |
| Videojuegos | Mario, Pokémon, Minecraft, Fortnite, consolas… |
| Anime | Dragon Ball, Naruto, One Piece, Pokémon, Doraemon, Ghibli… Todas sus preguntas son exclusivas: el anime solo sale aquí. |
| Películas de fantasía | El Señor de los Anillos, Harry Potter, Star Wars y otras sagas (Narnia, Dune, Piratas del Caribe…), a partes iguales. Sus preguntas nuevas solo salen aquí; las de estas sagas que ya había en Cine y en el banco general salen también aquí. |
| El Señor de los Anillos | Solo lore: la historia de la Tierra Media de Tolkien (personajes, pueblos, batallas, anillos, Edades antiguas), sin estrenos, actores ni rodajes. Todas sus preguntas salen también en Películas de fantasía y ninguna en «De todo». Las de la Tierra Media que no son de lore (las películas como producción, Tolkien, los videojuegos) siguen solo en Películas de fantasía. |
| Juego de Tronos | Solo lore de las series 'Juego de Tronos' y 'La Casa del Dragón': nada que venga solo de los libros, y sin temporadas, episodios, actores ni rodajes. Sus preguntas nuevas solo salen aquí; las de lore que ya había en Series y en el banco general salen también aquí. |
| Michael Jackson | Los Jackson 5, 'Thriller', el moonwalk, sus vídeos, sus giras y su vida. Sus preguntas nuevas solo salen aquí; las suyas que ya había en Música salen también aquí. |
| Parques de atracciones | Montañas rusas y atracciones: sobre todo de España (PortAventura, Ferrari Land, Parque Warner, Parque de Atracciones de Madrid, Tibidabo…), luego de Europa y lo más famoso del resto del mundo. Todas sus preguntas son exclusivas. |
| Perfumes | Perfumería masculina (los grandes perfumes de hombre, sus casas y sus perfumistas, los clásicos españoles) y los conceptos del oficio: notas, concentraciones, familias olfativas, materias primas e historia. Todas sus preguntas son exclusivas. |
| Cultura pop | Cine, series, música, videojuegos y famosos, a partes iguales. |
| Deporte | Fútbol, tenis, baloncesto, Juegos Olímpicos y récords. |
| Ciencia y animales | Animales, cuerpo humano, espacio y tecnología. |
| Geografía e historia | Países, capitales, historia y actualidad. |
| Trampas y récords | Preguntas trampa, acertijos, récords y números enormes. |

Junto a cada tema sale cuántas preguntas tiene. Cada tema tiene además sus **preguntas exclusivas**, que solo salen jugando ese tema: en «De todo» no aparecen. Así, jugando a Música salen muchas más preguntas de música que en una partida de todo mezclado.

En los temas que mezclan varias cosas, cada parte sale **a partes iguales**: cada pregunta se saca de la parte que menos ha salido en la partida, así que no hay rachas de lo mismo. Las partes son:

- **Cultura pop:** cine, series, música, videojuegos y famosos.
- **Ciencia y animales:** animales, cuerpo humano, y ciencia y tecnología.
- **Geografía e historia:** geografía, e historia y actualidad.
- **Trampas y récords:** trampas, récords, números enormes y acertijos.
- **Películas de fantasía:** la Tierra Media, Harry Potter, Star Wars y otras fantasías.
- **60, 70, jazz y swing:** años 60, años 70, y jazz y swing.

Las partes se definen con `g` en `TOPICS`, en `index.html`.

### Dificultad

| Nivel | Qué preguntas salen |
|---|---|
| Fácil | Sobre todo las que sabe casi todo el mundo. |
| Variada | Alguna fácil y muchas de las que te hacen dudar entre dos o tres números. |
| Difícil | Casi todas son datos que no sabes y tienes que deducir («¿cuántos presidentes del monte Rushmore llevan barba?»). |

Los puntitos de cada carta (●●○) indican la dificultad de esa pregunta.

### Puntos por ronda

- Tu suma si no pasas de 21.
- 21 exacto: 30 puntos.
- Si te pasas: 0.
- +2 por cada respuesta que clavas (aunque te pases).

## Cosas a tener en cuenta

- El móvil del líder es la "mesa": tiene que tener la página abierta. Si recarga, la partida sigue.
- Se puede entrar con la partida empezada: juegas desde la siguiente ronda.
- Si alguien se va a mitad de ronda, el líder puede tocar su nombre arriba y **plantarlo** para seguir.
- El móvil del líder recuerda qué preguntas han salido, para no repetirlas en partidas siguientes hasta que se acaben las de ese tema.

### Tipos de pregunta especiales

- **A lo grande:** el dato es un número enorme, pero se contesta en decenas, cientos o miles, redondeando. «¿Cuántos cientos de metros mide la torre Eiffel?» → 330 m → **3**.
- **Trampa:** la respuesta obvia no es la buena (casi siempre es 0). «¿Cuántas veces dice Sherlock Holmes "Elemental, querido Watson" en los libros?» → **0**. En la tarjeta no pone que sea trampa: lleva la categoría de su tema (Cine, Historia, Animales…) y la etiqueta `trampa`, que la mete también en el tema «Trampas y récords».
- **Récords:** récords mundiales absurdos. «¿Cuál es el récord de huevos apilados uno encima de otro?» → **4**.

## Añadir preguntas

Cada pregunta en `preguntas.js` es una línea: `["Categoría", "Pregunta", respuesta, "Explicación", dificultad]`. La categoría decide en qué tema sale (los temas y sus categorías están en `TOPICS`, en `index.html`). Si una pregunta de otra categoría también encaja en un tema, añade un sexto campo con sus etiquetas separadas por espacios: `cine`, `series`, `musica`, `videojuegos`, `deporte`, `pop` (famosos), `trampa` (preguntas trampa: así no se delatan con la categoría), `tierramedia`, `potter`, `starwars` y `fantasia` (sagas que salen también en Películas de fantasía) o `mj` (sale también en Michael Jackson), `tronos` (sale también en Juego de Tronos) o `a60`, `a70` y `jazz` (salen también en 60, 70, jazz y swing). Por ejemplo, un récord de atletismo: `["Récords", "…", 10, "…", 2, "deporte"]`.

Las preguntas exclusivas de un tema van en `temas.js`, en la lista de su tema (`cine`, `series`, `musica`, `retro` (60, 70, jazz y swing), `videojuegos`, `anime`, `fantasia`, `anillos`, `tronos`, `michael`, `parques`, `perfumes`, `pop`, `deporte`, `ciencia`, `mundo`), con el mismo formato de cinco campos. Si una exclusiva también encaja en otro tema, puede llevar un sexto campo con etiquetas: así sale en los dos temas, pero nunca en «De todo». La respuesta tiene que ser un número entero del 0 al 10 (si el dato es más grande, pregunta en decenas, cientos o miles y di «redondeando»), y la dificultad 1 (fácil), 2 (media) o 3 (difícil). Si un dato puede cambiar con el tiempo, pon el año en la pregunta ("hasta 2025…").

### El catalán

Las preguntas se escriben en castellano en `preguntas.js` y `temas.js`, y su traducción va en `catala.js`, una por línea: `"identificador":["Pregunta","Explicación"]`. El identificador se calcula con el texto de la pregunta en castellano, así que, si cambias ese texto, cambia también. Una pregunta sin traducir sale en castellano: al jugar en catalán, la consola del navegador lista las que faltan con su identificador.

La respuesta tiene que ser la misma en los dos idiomas. Si la pregunta depende de una palabra en castellano (letras, refranes, canciones…), en catalán se deja esa palabra en castellano y se avisa.

Los nombres propios de ficción **no se traducen**: títulos de películas, series, libros y canciones, personajes, y lugares y objetos de sus mundos van como en castellano (Rayo McQueen, 'El Rey León', Poniente, Tierra Media, Estrella de la Muerte). Sí van en catalán los países, las ciudades y los personajes históricos (Alemanya, Nova York, Cristòfor Colom).

Los textos de la pantalla están en `index.html`, por parejas: `T("castellano","català")`; los nombres y las descripciones de temas, modos y dificultades llevan su versión en `ca:[…]`, y las categorías de las cartas están en `CATS_CA`.
