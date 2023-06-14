//Alberto Chavez Rojas
//A01231730

## Introduccion:
   El fin de este proyecto es principalmente para utiizar el conocimiento aprendido de UART, I2C, GPIO, etc.
Por consiguiente se mediran 5 variables diferentes con multiples sensores estas variables seran mandadas a una nube de datos en tiempo real, seran mostrados en un display OLEd y una matriz de LEDs.

## Metodologia:
   Se utilizaron los siguientes Sensores:
   1. HC-SR04 - Mide distancia
   2. DHT11   - Mide Temperatura y Humedad 
   3. KY-026  - Detecta Flama o fuego
   4. LM-393  - Detecta Luz

   cada sensor se conecto a un respectivo GPIO, el OLED va conectado a los pines que estan asignados como SCL y SDA, el Ultrasonico esta conectado al GPIO trig = 11 y echo = 8, el DHT11 esta conectado al GPIO 4
KY-026 esta conectado al GPIO 6 y por ultimo el LM-393 esta conectado al GPIO 26, cabe aclarar que los pines a los que van conectados tienen otro numero no son los de los GPIO. Por ultimo se conecto un arduino a la Raspberry Pi con el fin de utilizarlo como la seccion del serial, esta parte del circuito es para mostrar en la Matriz de LEDs las mediciones del sensor activo, unicamente 1 sensor debe estar activo a la vez, para esto se utilizaron radio botones.
   A continuacion se muestran las conexiones de la raspberry:
       
![WhatsApp Image 2023-06-14 at 12 38 59 PM](https://github.com/acr0604/Arquitectura-de-Computadoras/assets/122131509/8f970ce1-6490-461d-977a-b107c85281de)


   Se creo una interfaz para el usuario para que decidiera cual sensor estaria activo, cada sensor utilizar una forma diferente para mostrar sus datos, en el caso de Temperatura Distancia y Humedad se exigio que fuera en una lista la cual se representaria con una column view dentro de QT designer, esta lista tambien muestra la hora y fecha de medicion del sensor en ese momento que se recibio el valor, en el caso del sensor que mide flama se utilizo un progress bar el cual se ilumina completamente a la hora de detectar flama, y para finalizar el de luz lo representa con un 0 en el caso de no detectar, y un uno en el caso de detectar, todo esto se manda a mostrar en el OLED con sus respectivas unidades asi como en la columna donde se muestra Temperatura, Humedad y Distancia.

   Por ultimo y para terminar, todos los datos se mandan a una base en tiempo real de Firebase, esta base de datos te muestra los valores recibidos de manera instantanea para poder visualizarlos desde cualquier lugar al que tengas acceso a firebase.


## Resultados:

                           La Siguiente imagen muestra los Resultados en Firebase
![image](https://github.com/acr0604/Arquitectura-de-Computadoras/assets/122131509/1ae78cc3-0bc4-4e85-b936-4e5fe89814b3)

                           La siguiente imagen muestra los resultados obtenidos en la matriz de LEDs
![image](https://github.com/acr0604/Arquitectura-de-Computadoras/assets/122131509/0f88e38b-8468-4a4b-ae9b-78ddeb2dae55)

                           La siguiente imagen muestra el Diagrama de Conexion de la Matriz de LEDs
![image](https://github.com/acr0604/Arquitectura-de-Computadoras/assets/122131509/9c8f09ab-d604-4de4-84b8-8ea14e63d0a3)


                           La siguiente imagen muestra los resultados en el OLED
![WhatsApp Image 2023-06-14 at 12 11 49 PM](https://github.com/acr0604/Arquitectura-de-Computadoras/assets/122131509/13dd65e3-7901-43a6-9ceb-c5e120b8ee1f)


## Presentacion y Video:
   presentacion: https://www.canva.com/design/DAFknoB8MXM/uOaBni71dyR6uJb1wouUOg/edit?utm_content=DAFknoB8MXM&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton

   Video: https://drive.google.com/file/d/1ARdzIhEHwrmdbWUj91E3XZjRq0VLcFqI/view?usp=sharing

## Conclusion:
   Para concluir, este proyecto fue muy retador a la hora de fabricarlo, programarlo y conectarlo, se empezaron con diferentes iteraciones hatsa que se fue perfeccionando, lo mas complicado de este proyecto fue la Matriz de led para que pudiera recibir los valores y que no estuviera mostrando mal los datos, otra de las cosas complicadas fueron las conexiones ya que algunos de los cables que es tenian estaban desgastados hasta el punto que no mandaban bien los datos por una falla interna del cable por lo que se tuvieron que remplazar por nuevos.
