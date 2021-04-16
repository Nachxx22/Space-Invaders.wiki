Welcome to the Space-Invaders wiki!
¨Space Invaders es un juego en el que el jugador puede controlar una nave que se mueve horizontalmente en la parte inferior de la pantalla con el fin de eliminar a todos los invasores. Los invasores son hileras de enemigos que avanzan de arriba hacia abajo en la pantalla y se mueven de lado a lado.¨

Para crear el Timer se creó un método llamado "delaySegundo", el cual su función es retrasar la ejecución en un segundo, dentro de dicho método se crea un try catch para que no se genere errores. Una complicación fue que no aparece en formato 00:00.

Para crear el puntaje se probó de dos formar, primero dibujando un String en la interfaz y la otra forma fue creando un label e irlo actualizando cada vez que se tenía que aumentar el puntaje.

Por otro lado para la creación de las balas, se manejó mediante el uso de listas, donde hay variables (también listas), que guardan las coordenadas; ¨xS¨, la cual guarda la posición horizontal de la nave en el instante que se hace un ¨click¨ y ¨yS¨, en esta se almacena la posición vertical de la nave más una constante para crear la ilusión de que la bala sale desde la nave, a esta ultima coordenada se le irá restando una constante, lo cual sirve para crear ¨el movimiento ascendente.¨ Además también se realizó una condición para que las balas solo se dibujen dentro de la pantalla, al salir de estos márgenes la bala se deja de dibujar. 
