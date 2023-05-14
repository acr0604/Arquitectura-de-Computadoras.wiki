## Introduccion:

En esta actividad se comenzara a ver la forma en la que operan y se configuran los pines de propósito
general (GPIO) de la Rasperry.

Comenzamos por definir a los pines como salidas digitales y para
ello se programará un contador ascendente/descendente de 0 a F con un display de 7 segmentos. 

Por lo tanto, se deberan definir al menos 7 pines de propósito general como salidas y conectar cada una
de a un display de siete segmentos. 

## Metodologia:

Se utilizara el display a 7 segmentos, la Raspberry pi4, junto con 7 jumpers para la transferencia correcta de señales desde la raspberry al display de 7 segmentos. una vez conectados todos los pines incluidos los 3.3V y la GND procedemos a cargarle el codigo, el cual esta desarrollado en python para mejor compresion de los compiladores dentro de Raspbian.

los pines a conectar seran el 6, 12,13,19,20,21,y 26
el 12 nos permitira cambiar de ascendente a descendente siendo este un if en el codigo.

asi se declrararon las conexiones y a cuales pines iban:
 `GPIO.setup(13,GPIO.OUT) #a`		
 `GPIO.setup(6,GPIO.OUT)  #b`
 `GPIO.setup(26,GPIO.OUT) #c` 
`GPIO.setup(16,GPIO.OUT) #d`
 `GPIO.setup(20,GPIO.OUT) #e`
 `GPIO.setup(21,GPIO.OUT) #f`
 `GPIO.setup(19,GPIO.OUT) #g`
 `GPIO.setup(12,GPIO.IN)  #ascendente/descendente`

`if GPIO.input(12) == GPIO.LOW` si es bajo entonces contamos ascendente y si es alto viceversa

## ESTA IMAGEN ES SOLO UNA REPRESENTACION NO ES LA CONEXION REAL
![image](https://github.com/acr0604/Arquitectura-de-Computadoras/assets/122131509/a9a76a1a-5d7c-4a2a-959f-2526d6e1edb5)

## Resultados:




Video:[Video de Funcion](https://drive.google.com/file/d/1ahHJq6RbHg8yZT0S08qhKQjgg6kWXYSP/view?usp=sharing)