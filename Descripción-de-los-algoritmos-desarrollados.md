**Patrón de Diseño: Facade**

Puesto a que el sistema desarrollado implica una compleja red de relaciones entre varias clases, se decidió crear una clase que actúe como _facade_ (clase MainWindow), de manera que sea esta la que maneje los procesos de instanciación y llamados de métodos importantes para facilitar el manejo de parte del cliente, y liberarle responsabilidades. En este caso, el cliente correspondería a la clase Main, que es el punto de entrada para ejecutar el programa.

***

**Patrón de Diseño: Singleton**

Cada vez que el REST API obtiene una petición, se genera una instancia de la clase del servicio al cual se accede. Por lo tanto, hay muchas instancias que deberán de acceder a los árboles que almacenan la información del server. Estos árboles deberán de almacenar la información de forma estática por lo que deberían de tener una única instancia. Para solucionar el problema de las múltiples intancias de las clases del server con cada petición, se utilizó un patrón de diseño creacional de tipo Singleton en cada uno de los árboles (AVL, Binario y Splay) para que cada vez que se necesite manejar la información de cada árbol, se acceda a una única instancia general.




# Patrón de Diseño: Observer