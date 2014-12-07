Meteor.call('JugadorArtificial', idPartida, Turno().id, function (err, datos) 
{


Lo que quiera HACER LA IU con los datos.


}


datos→ Es una Array que devuelve 7 valores los cuales son:

    datos[0]: Tipo de Ficha.

    datos[1]: Numero de Giros de la Ficha

    datos[2]: Coordenada x de la ficha

    datos[3]: Coordenada y de la ficha

    datos[4]: Array de los Jugadores

    datos[5]: Tipo de Seguidor que pongo

    datos[6]: Numero del 1 al 9 donde se coloca el seguidor en relación a la Ficha