El presente proyecto consitió en la creación de una aplicación de escritorio que fuera capaz de consumir un dataset de canciones y así poder reproducirlas, además de visualizar su metadata. El dataset se obtuvo del siguiente repositorio: https://github.com/mdeff/fma , donde se encuentran los archivos CSV con la metadata y las colecciones de los archivos de audio, que pueden ser usados con la licencia Creative Commons.

La interfaz de la aplicación permite cargar la biblioteca de canciones y mostrarlas agrupadas por artista. También existe la posibilidad de mostrar todas las canciones existentes. Como en cualquier otro sistema de reproducción de música, se puede seleccionar la canción que se desee escuchar, y reproducirla, pausarla, adelantarla o atrasarla, así como pasar a la siguiente o anterior canción en la lista.

Para asegurar una buena experiencia de usuario, la aplicación es escalable de manera que para que no se sature la memoria del cliente, se paginan las canciones que se muestran en el ListView de la GUI. En memoria se mantienen solo 3 páginas: actual, anterior y próxima, las cuales se definen dinámicamente dependiendo de la acción de scrolling del usuario.

También existe la opción de no paginación, donde se cargan todas las canciones disponibles en los archivos CSV leídos. La cantidad de recursos de memoria consumidos se muestra en todo momento.

