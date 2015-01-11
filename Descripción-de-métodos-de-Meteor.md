## Todos nuestros métodos necesitarán como parámetro una id_game que sea la id de la partida a la que se quieran referir.

**nuevaPartida(id_game)**: Crea una nueva partida, devuelve true si se consiguió false si no.

**comenzar(id_game,arrayJugadores,nIAs)**: Se comprueba que la partida tiene menos de 5 jugadores entre las IAS y los jugadores reales, se devuelve false si el número excede el máximo. Se devuelve la lista de jugadores si es correcto. Además elige aleatoriamente quién comienza el juego. El array de jugadores debe ser de la siguiente forma [[id_jugador1,nombre_jugador1],[id_jugador2,nombre_jugador2]....]

**robarFicha(id_game)**: Roba una ficha, si id = id_game es un juego existente, si no devuelve false, si no quedan piezas que extraer devuelve undefined.Si todo es valido devuelve un array con la pieza en la primera posicion y las demás posiciones del array, son arrays con las posiciones donde podemos colocar la pieza, cada array corresponde a un giro. [pieza,posiciones(giro=0),posiciones(giro=1),posciones(giro2),posiciones(giro3)].

**turnoActual(id_game)**: Devuelve el turno en el que se encuentra la partida con id = id_game, si no existe devuelve undefined.

**cambiarTurno(id_game)**: Pasa al siguiente turno de la partida id = id_game, devuelve el turno siguiente y si no existe esa partida devuelve undefined.

**eliminarPartida(id_game)**: Elimina la partida dada por id_game siempre y cuando exista su id.

**colocarPieza(id_game,pieza,posicion,giros,id_jugador)**: Coloca una pieza en la posicion dada, siendo posicion un array con coordenadas x e y([x,y]), con el numero de giros indicado(giros antihorarios). Devuelve 0 si no se consigue poner, y si se puede, devolvemos una array con las posibles posiciones de los seguidores. Si la partida no existe devolvemos undefined.

**colocarSeguidor(id_partida, id_jugador, posicion, seguidor)**: Coloca un seguidor dentro de una ficha, para ello nos hace falta el id de la partida, el del jugador que esta jugando en este momento, siendo posicion un array con coordenadas x e y([x,y]), y seguidor la posición en la ficha del 1 al 9, si no queremos poner seguidor, introduciremos un 0 en esta posición seguidor. Devuelve la lista de jugadores actualizada, y en el caso de que no exista la partida indicada, devolvemos undefined

**JugadorArtificial(id_game,id_jugador)**: Llama a la función en la que la IA Juega por si sola buscando los mejores movientos para colocar fichas. Devuelve Un Array de 7 Datos en el cual se detallan en una pagina de la wiki lo que vale cada valor.