# Descripción
Se realizó un programa a través de un microcontrolador que permite decodificar un número de 8 bits, el cual se mostrará a través de un display de 7 segmentos.  
# Objetivo
El objetivo de la práctica es hacer uso de las operaciones básicas con los puertos de E/S, siendo la operación de la suma la principal a destacar en este entorno el resultado de la suma este se deberá mostrar de manera hexadecimal, también como el uso de operaciones que están orientadas a bit, además de entender más en concreto cómo funciona el lenguaje ensamblador. 
#Materiales
* Protoboard
![](https://github.com/A01733377/Practica1_LaboratorioMicrocontroladores/blob/master/Practica1.X/Saved%20Pictures/protoboard.jpg)
* PIC18F4550
![](https://github.com/A01733377/Practica1_LaboratorioMicrocontroladores/blob/master/Practica1.X/Saved%20Pictures/PIC18.jpg)
* Dip switch 8 botones (2 por 4)
![](https://github.com/A01733377/Practica1_LaboratorioMicrocontroladores/blob/master/Practica1.X/Saved%20Pictures/dip_switch.jpg)
* Display de 7 segmentos
![](https://github.com/A01733377/Practica1_LaboratorioMicrocontroladores/blob/master/Practica1.X/Saved%20Pictures/display.jpg)
* Resistencias
![](https://github.com/A01733377/Practica1_LaboratorioMicrocontroladores/blob/master/Practica1.X/Saved%20Pictures/resistencia.jpg)
# Desarrollo
1. Lo primero a realizar fue determinar las entradas y salidas del programa, que en este caso utilizamos al Puerto B como entrada y al Puerto D como salida.
![](https://github.com/A01733377/Practica1_LaboratorioMicrocontroladores/blob/master/Practica1.X/Saved%20Pictures/1.png)
2. Después realizamos todos los casos posibles que pueden pasar, tanto el número como el resultado de la suma de manera hexadecimal, igualmente se comentó cada línea de código como se muestra en la siguiente imagen.
![](https://github.com/A01733377/Practica1_LaboratorioMicrocontroladores/blob/master/Practica1.X/Saved%20Pictures/2.png)
3. Mandar los diferentes casos que podíamos obtener a la salida del display con el código en binario de lo que queríamos que mostrará el display en cada caso.
![](https://github.com/A01733377/Practica1_LaboratorioMicrocontroladores/blob/master/Practica1.X/Saved%20Pictures/4.png)
4. Después de realizar el código lo que se hizo fue la simulación en Proteus para corroborar que nuestro programa hacia lo que le habíamos indicado. En la imagen de abajo se puede observar la "n" la cual fue nuestro signo para mostrar un resultado fuera del rango ya que el máximo numero a sumar es 15 o F en hexadecimal.
![](https://github.com/A01733377/Practica1_LaboratorioMicrocontroladores/blob/master/Practica1.X/Saved%20Pictures/1234.jpeg)
5. En la siguiente imagen se muestra la "A", es el resultado de la suma de dos números (cinco y cinco) representados de manera binaria mediante la entrada en el Puerto B.
![](https://github.com/A01733377/Practica1_LaboratorioMicrocontroladores/blob/master/Practica1.X/Saved%20Pictures/A.png?raw=true)
# Preguntas & Resultados
1. ¿Se presentó algún problema al usar sólo 4 pines del puerto para leer cada uno de los números?  De ser así, ¿Cómo lo solucionaste?
R = El único conflicto que se tuvo fue buscar un método para lograr que los bits que estaban en los 4 bits más significativos, se fueran a los menos significativos. Esto se logro a través del comando swap que logra hacer este intercambio.
2.  Menciona algún otro problema presentado y la forma de solucionarlo
R = También encontramos una manera mas fácil de representar el resultado de cada caso, al principio lo estábamos haciendo con los comandos de BSF y BCF, pero para ahorrar líneas de código descubrimos que es mucho mas rápido usar el comando "MOVLW 00111111B", con esa línea de código se muestra la salida en el display en este caso es el "0".
# Video Final
En el siguiente video se muestra la demostración de forma física.
**https://youtu.be/EcQ2tKJSoEw**



