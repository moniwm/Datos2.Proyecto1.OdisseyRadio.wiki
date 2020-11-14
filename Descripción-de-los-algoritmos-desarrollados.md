## **Paginación**
El sistema de carga de la metadata de canciones está diseñado para que sea escalable, de manera que no se resienta el cargar una cantidad grande de canciones, en términos de desempeño. Esto se logra paginando la lista enlazada que maneja la información de cada uno de los tracks. Para esto, se van a cargar en la lista únicamente la cantidad de canciones que correspondan a las que estén en: la página actual, la anterior y la siguiente. El tamaño de cada página tiene relación directa con la cantidad de canciones que el usuario sea capaz de observar en la ventana del ListView. Así, para ir rotando las canciones y que la lista conserve su tamaño, se implementa un scroll infinito con el cual se activa el evento que analiza cuáles canciones ir cambiando, una vez que el scroll bar llegue a alguno de los límites de la ventana. El tamaño de las paǵinas podrá variar si el usuario decide alargar o acortar la ventana de manera que la cantidad de canciones visible cambie también.

***

## **Lectura de la memoria utilizada**
Para llevar un control de los cambios en el desempeño del sistema cuando se utiliza la paginación con respecto a los momentos en los que no se usa, se hace una lectura de la memoria utilizada por la lista enlazada. Se recorre la lista obteniendo el tamaño en bytes de cada nodo que la contiene para desplegar así el valor total en pantalla.

## **Patrón de Diseño: Facade**

Puesto a que el sistema desarrollado implica una compleja red de relaciones entre varias clases, se decidió crear una clase que actúe como _facade_ (clase MainWindow), de manera que sea esta la que maneje los procesos de instanciación y llamados de métodos importantes para facilitar el manejo de parte del cliente, y liberarle responsabilidades. En este caso, el cliente correspondería a la clase Main, que es el punto de entrada para ejecutar el programa.

***

## **Patrón de Diseño: Singleton**

Se creó una clase llamada OS, la cual se encarga de hacer una lectura del sistema operativo con el cual se esté ejecutando el programa, validando si el sistema corresponde a una distro de Linux, o por otro lado, corresponde a MacOS. Esta clase es accesada desde varios puntos del programa para conocer su valor, y en función de este, tomar distintas decisiones para acoplarse de una manera correcta al sistema operativo utilizado. Así, habrían muchas instancias distintas de esta clase; por lo que se decidió implementar un patrón de diseño creacional de tipo Singleton para que cada vez que se necesite manejar la información sobre el sistema operativo, se acceda a una única instancia general.

***

## **Patrón de Diseño: Observer**

Se utiliza un objeto de la clase QMediaPlayer del framework de Qt para acceder a los archivos de audio .mp3 y así poder reproducir las canciones. Luego, se necesita acceder a información importante como el tiempo que lleva la canción reproduciéndose y la duración total para implementar métodos como el movimiento del slider o el desplegar en la GUI dichos valores del tiempo. Sin embargo, el objeto de QMediaPlayer tarda algunos instantes en setear el valor de la duración de la canción, por lo que los otros algoritmos que dependen de este valor no deberían de ejecutarse hasta que el valor esté listo. Para logar saber el momento en que el objeto QMediaPlayer logra asignar dicho valor, se implementó un patrón de diseño observer, en el cual la clase DurationSubject es la encargada de hacer la subscripción del elemento QMediaPlayer, que será notificado cuando ocurra el cambio.
