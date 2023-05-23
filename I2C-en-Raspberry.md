## Introduccion:

Se analizara el I2C. Se requiere de un programa en Python que permita comunicar una pantalla OLED de 128 x 32 pixeles a través de los módulos pre existentes en los repositorios de Adafruit. una vez conectada la pantalla se procurara fabricar una imagen.

## Metodologia:
En esta actividad se utilizara la pantalla Oled de 128x64 mencionada anteriormente, la Raspberry y se conectaran a los siguientes puertos:
* 5V
* GND
* SCL
* SDA
una vez conectados estos se instalara la libreria adecuada para poder hacer uso de la pantalla utilizando el siguiente comando:
> pip3 install adafruit-circuitpython-ssd1306


una vez instalado el codigo a utilziar despeja la siguiente imagen dentro del OLED


![image](https://github.com/acr0604/Arquitectura-de-Computadoras/assets/122131509/32476121-e489-4ef7-83b2-b33eca75d92e)
 
Como se menciono anteriormente aqui mostraremos las 2 lineas de codigo necesarias para la implementacion principalmente:
`draw.line((24, 33, 26, 33), fill=0,width=7)`
`draw.line((32, 28, 34, 28), fill=0,width=3)`

## Resultados:

[VIDEO OLED](https://drive.google.com/file/d/1h_SA9QXWL_WqMu2l-H4SusKOMsSAcZa8/view?usp=sharing)