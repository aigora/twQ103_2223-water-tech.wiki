
Hacemos una breve introducción de nuestro programa Water Tech y a continuación le damos la posibilidad de trabajar con 3 ficheros dependiendo del mes de aguas de Lavapiés que quiera utilizar. Si el numero elegido no esta en el intervalo 1-3, el programa le vuelve a pedir el mes que elija.

![image](https://github.com/aigora/twQ103_2223-water-tech/assets/101093979/cf69ab5f-1ef9-46e9-8a05-cfae9d82b59e)

Una vez eliges el fichero con el que vas a trabajar, hemos creado una función en la que se abre en modo lectura y se guarda en la main como vector de estructuras. Además esta función también te imprime los datos del fichero para que los puedas ver en la aplicación.

![image](https://github.com/aigora/twQ103_2223-water-tech/assets/101093979/1a123478-563a-4f10-aa97-10431860ff97)

A continuación se abre el menú de opciones con todas las funcionalidades que se pueden realizar.

![image](https://github.com/aigora/twQ103_2223-water-tech/assets/101093979/27cc82d3-ebbe-4df6-841d-434d12be4b82)

La primera función sirve para mostrar los datos de una fuente en específico introducida por el usuario. Para ello el usuario introduce el nombre de la fuente, que se guarda en la variable numero_de_fuente, después con un bucle for y con una sentencia if, utilizando la función strcmp que compara la fuente introducida por el usuario con el fichero, se imprime por pantalla los datos de esa fuente.

![image](https://github.com/aigora/twQ103_2223-water-tech/assets/101093979/cacb19ac-f332-44da-8f2d-4bb78ef6eaa5)

La segunda función sirve para que se muestren los valores máximos y mínimos de todos los parámetros del fichero y sus fuentes correspondientes. Para ello se ha creado el mismo bucle para cada parámetro en el que se recorre todos ellos y se queda con el valor máximo y mínimo.

![image](https://github.com/aigora/twQ103_2223-water-tech/assets/101093979/0d5fd87a-ed60-4b49-8772-97aa6719c66d)

La tercera función sirve para comparar dos fuentes del mismo fichero. Para ello el usuario introduce que dos fuentes quiere comparar y por medio de bucles for y sentencias if-else se imprime por pantalla el valor más alto de cada parámetro de las dos fuentes. Si tienen el mismo valor también se imprime por pantalla que ambos valores son iguales.

![image](https://github.com/aigora/twQ103_2223-water-tech/assets/101093979/99dc43d5-b175-4a85-9617-08b6c93b90ca)
![image](https://github.com/aigora/twQ103_2223-water-tech/assets/101093979/19892fbd-0017-46b4-b90a-897868816ba0)
![image](https://github.com/aigora/twQ103_2223-water-tech/assets/101093979/649988a6-5c64-4cf5-8ca2-c3c212b0059e)

La cuarta función sirve para conocer la potabilidad de la fuente que quiera el usuario y determinar si es potable o no en base a una fórmula que nos hemos inventado nosotros, pero es para demostrar que si se tuviesen los datos necesarios se podría saber si es potable o no.

![image](https://github.com/aigora/twQ103_2223-water-tech/assets/101093979/a61d5a17-b3c8-4f13-bed1-a7f60855c46e)

La quinta función sirve para calcular la media de cada parámetro del fichero. Para ello con un bucle for recorremos todo el fichero sumando los valores de cada parámetro y luego se divide entre el número de fuentes.

![image](https://github.com/aigora/twQ103_2223-water-tech/assets/101093979/236c74bd-35ca-4e21-bf26-5e06508b011d)

La sexta función sirve para añadir nuevas fuentes en los ficheros. Para ello primero se pide al usuario que indique cuantas fuentes va a añadir y que introduzca los valores de cada parámetro de cada fuente añadida. Después se abre el fichero en modo escritura y habiendo cambiado después del bucle for el tamaño del mismo, el fichero se crea con las nuevas fuentes.

![image](https://github.com/aigora/twQ103_2223-water-tech/assets/101093979/da179603-f305-4748-82d1-ab3f670357bc)
![image](https://github.com/aigora/twQ103_2223-water-tech/assets/101093979/69d78ac1-1d4a-4d50-858f-c0398dff80e6)

Finalmente la última opción es la de salir. 
Las seis primeras funciones están dentro de un bucle do-while para que puedas seleccionarlas infinitamente hasta que selecciones la opción 7.


 
