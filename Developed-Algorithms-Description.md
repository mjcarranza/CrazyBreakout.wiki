## For client:
se realizo la implementacion de hilos para el manejo de las instruciones sin que el juego se quede estacado stucked, y se realiz[o un pequenio algoritmo de manera que se logre conectar al servidor mediante sockets.

para la conexion con el servidor se implemento un algoritmo que permie estar en constante comunicacion, y en caso de que se elimine el cliente o el servidor, el juego no responde.

se implemento un algoritrmo que permite visualizar cada uno de los componentes del juego en unainterfaz grafica y si es el caso, permite eliminarlos de la misma de ser necesario.

para cada uno de los componentes, se realizaron sus respectivas clases de forma que cuando sea necesario se cree un nuevo objeto sin verse afectado por los objetos creados con anterioridad.
