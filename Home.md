# Hola! Esta es la Wiki de mi repositorio para el TP3.

_**5) ¿Qué es una Wiki? ¿Para que suele usarse? Investigue cómo usar la Wiki de Github.**_

Las Wiki son una sección del repositorio de Github que se pueden usar para añadir documentación sobre el proyecto sobre el cuál se está trabajando o sobre los archivos del repositorio.

A diferencia del archivo README.md, que se suele usar para dar una introducción o detalles rápidos sobre el contenido del repositorio, la Wiki se usa para almacenar documentación y descripciones más extensas relacionadas a cómo se puede usar el proyecto, cómo se está desarrollando y otros elementos que forman parte de su funcionamiento y diseño.

Fuente: [About wikis - Github](https://docs.github.com/es/communities/documenting-your-project-with-wikis/about-wikis).

_**6) Explique con sus propias palabras la diferencia entre memoria estática y dinámica. ¿Cuáles son las características de cada una? ¿En qué casos se debe usar cada una?**_

Al hablar de memoria estática y memoria dinámica nos referimos a la forma en la cual se hace uso de la memoria de la computadora en los programas con los cuales estamos trabajando. Para almacenar datos y trabajar con ellos en estos programas, usamos principalmente las variables, que se alojan en la memoria. 

En este sentido, hacemos uso de la memoria estática, por ejemplo, cuando declaramos y trabajamos con variables para las cuales se reservará memoria al compilar el programa. Dicha memoria reservada no se cambiará (lo cual no quiere decir que el valor de las variables no pueda cambiar) y se mantendrá reservada en tanto dure la ejecución del programa. 

Por otro lado, usamos la memoria dinámica cuando reservamos memoria a medida que el programa se ejecuta, es decir, en tiempo de ejecución. En C, para ello, usamos generalmente la función **malloc()**. 

Entonces, la diferencia principal radica en cómo funciona y cuándo se realiza la reserva de memoria en cada caso: en el primero, se hace durante la compilación, en el segundo, durante la ejecución del programa.

Otras diferencias y criterios de uso:

- Hasta ahora, resulta más conveniente usar memoria dinámica cuando no sabemos de antemano la cantidad de memoria que será requerida para almacenar datos a medida que se ejecute el programa. Por ejemplo, en un programa en el cual el usuario vaya a ingresar un número y en base al mismo se tenga que reservar x unidades de memoria. La reserva de memoria estática suele ser usada para variables para las cuales de antemano sabemos la cantidad de memoria que requerimos, aun así cuando el valor de dichas variables pueda cambiar a medida que se ejecuta el programa.

- Otra diferencia es el uso de la memoria RAM que hace cada tipo de reserva de memoria: las reservas de memoria dinámicas usan el HEAP de la RAM, mientras que las reservas estáticas recurren al STACK.

- Una gran ventaja de la memoria reservada dinámicamente es que puede ser liberada durante el tiempo de ejecución y vuelta a reservar según sea conveniente, lo cual no es posible al trabajar con reserva de memoria estática. 

- Dependiendo de la estructura de datos con la que se trabaje, en algunos casos se suele usar reserva dinámica y en otros casos se suele usar reserva estática. El caso más común para el uso de reserva estática suele ser el de los arreglos (que también pueden ser creados de manera dinámica, mediante punteros), mientras que la reserva dinámica brinda más flexibilidad a aquellas estructuras cuyo tamaño fluctua a medida que se ejecuta el programa, como las listas enlazadas. 


