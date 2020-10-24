_EN CONSTRUCCIÓN_

# Introducción
Cuando pensamos en una placa basada en microcontrolador para nuestros proyectos lo primero que pensamos es en usar Arduino. Es sencilla de usar, barata y ofrece gran cantidad de E/S digital y analógico.

Pero Arduino tiene sus limitaciones. Una de ellas es la velocidad, las placas Arduino basadas en AVR corren a 16 MHz. Suficiente para un amplio rango de aplicaciones, pero demasiado lento para otras.

Arduino ofrece un número considerable de E/S digital y analógico que satisfacen la mayoría de necesidades. Pero si queremos añadir WiFi necesitamos añadir componentes externos o usar una placa Arduino de la familia MKR que tiene WiFi incorporado. 

Aunque la familia MKR de Arduino es una buena opción, en esta serie de artículos nos centraremos en una alternativa más económica: la ESP8266 

# Introduciendo ESP8266
La gama [ESP8266](https://www.espressif.com/en/products/hardware/ESP8266/overview) es en realidad una serie de microcontroladores producidos por Espressif Systems en Shangai. Hay disponibles varios módulos basados en ESP8266 de coste muy bajo.

En la figura podemos encontrar el pinout de la placa que veremos: [ESP-WROOM-32](https://es.aliexpress.com/item/4000343057472.html?spm=a2g0s.9042311.0.0.87e463c0axFuLx)
![ESP-WROOM-32 pinout](https://components101.com/sites/default/files/component_pin/ESP8266-Pinout.png)

El ESP8266 es una actualización del chip [ESP8266](https://www.espressif.com/en/products/hardware/esp8266ex/overview) (usado en placas como la Wemos [D1 mini](../../../Wemos-D1-mini/wiki)). El ESP8266 introduce una serie de mejoras respecto al ESP8266. Ofrece tanto Bluetooth BLE (Bluetooth Low Energy) como WiFi (el 8266 sólo tiene WiFi). Es más rápido y de doble núcleo. Es capaz de operar en modo potencia-ultra-baja, lo que le permite consumir muy poca batería.

Otras características del módulo ESP8266:
* Hasta 18 ADC (entradas analógicas) con 12-bit de resolución
* Dos DAC (Digital Analog Converter)
* 10 sensores capacitativos (sensor de contacto)
* Cuatro canales SPI
* Dos interfaces I2C
* Dos interfaces I2S (para audio digital)
* Tres UARTs para comunicaciones serie
* Hasta 8 canales IR de control remoto
* Hasta 16 canales de LED PWM (pulse width modulation)
* Sensor integrado efecto HAL (sensor de campo magnético)
* Pre-amplificador analógico de potencia-ultra-baja

Hay que tener en cuenta que algunos pines del ESP8266 comparten las funcionalidades anteriormente mencionadas, así que no todas ellas están disponibles simultáneamente.

# Módulos ESP8266
Hay una gran variedad de módulos basados en el chip ESP8266, de la misma forma que hay varios módulos Arduino basados en chip AVR (Arduino UNO, nano, etc.).

La mayoría de estas placas están basadas en el chip ESP8266-WROOM.

Las placas ESP8266 DEV KIT y ESP8266 NODEMCU son bastante populares y disponibles en Amazon y Aliexpress.

Adafruit tiene la placa [HUZZAH32](https://www.adafruit.com/product/3405).

Sparkfun tiene la placa [ESP8266-Thing](https://www.adafruit.com/product/3405).

Y luego está la placa [ESP8266-Cam](https://es.aliexpress.com/item/33015018296.html?spm=a2g0o.cart.0.0.2ed13c00HDuzSO&mp=1) que integra una pequeña cámara de vídeo y microSD junto con el chip ESP8266. Esta placa requiere un adaptador FTDI para poder programarla ya que no dispone de USB integrado.

Es importante entender que aunque estas placas comparten características no todas tienen el mismo "pinout". En nuestros experimentos, me referiré a la función del pin (i.e. GPIO 4) en lugar del número de pin. Esto permitirá usar otras placas a las que uso yo.

# Programando el ESP8266
El ESP8266 se puede programar desde diferentes entornos de desarrollo. Se puede programar tanto en C++ (como en Arduino) o en MicroPython.

Para obtener el máximo de características del ESP8266 Espressif provee del [Espressif IoT Development Framework](https://docs.espressif.com/projects/esp-idf/en/stable/index.html), o ESP-IDF.

Para principiantes, la mejor forma de comenzar es usando el [IDE de Arduino](https://www.arduino.cc/en/main/software). Aunque no es el mejor entorno para el ESP8266, tiene la ventaja de ser una aplicación que conocemos muy bien y fácil de programar.

Usaremos el entorno Arduino para nuestros experimentos.

# Comenzando con el IDE Arduino
Antes de poder usar el IDE de Arduino con una placa ESP8266 necesitamos añadir las placas ESP8266 al gestor de placas (Arduino IDE Board Manager).

# Añadir ESP8266 al Gestor de Placas de Arduino
Para instalar las placas ESP8266 sigue estos pasos:
* Abre el IDE Arduino. Asegúrate de usar la versión 1.8 o superior.
* Haz clic en el menú Archivo en la barra superior del menú.
* Haz clic en Preferencias. Se abrirá el cuadro de diálogo Preferencias.
* Deberías estar en la pestaña Ajustes del cuadro de diálogo Preferencias.
* Busca el apartado “Gestor de URLs Adicionales de Tarjetas”.
* Si ya hay texto en ese cuadro de texto añade una coma al final de este y continúa con el siguiente paso.
* Pega el siguiente enlace en el cuadro de texto – https://arduino.esp8266.com/stable/package_esp8266com_index.json
* Haz Clic en el botón OK para guardar los cambios.

Debería quedar algo así:
![](https://github.com/pensactius/ESP8266-intro/blob/main/wiki/arduino-preferencias.PNG)

A continuación deberás usar esta nueva entrada para descargar las placas ESP8266 al IDE de Arduino:
* En el IDE de Arduino haz clic en el menú Herramientas.
* Busca el apartado de Placa: (i.e. Placa: Arduino/Genuino Uno).
* Se abrirá un submenú cuando selecciones la entrada Placa:.
* En la parte superior del submenu aparece Gestor de Tarjetas... Haz clic en éste para abrir el cuadro de diálogo Gestor de Tarjetas.
* En el filtro de búsqueda teclea “ESP8266”.
* Deberías encontrar “ESP8266 by Espressif Systems”. Selecciona esta entrada y haz clic en el botón Instalar.
* Esto instalará las placas ESP8266 en el IDE de Arduino.

Ahora en el apartado de Placa: deberás ver las placas basadas en ESP8266. Deberás seleccionar la correspondiente (o una equivalente). Nosotros trabajaremos con la placa ESP_WROOM-32D, así que seleccionaremos `"ESP8266 DEV Module"`.

# Conexiones para los Experimentos
Para los próximos experimentos usaremos el siguiente conexionado (extraído de la página *dronebotworkshop.com*). Como se mencionó antes, nos referimos a los pines por su nombre GPIO, no por por los números en la placa, pues puede variar en las diferentes placas ESP8266.

![Conexiones experimentos](https://i0.wp.com/dronebotworkshop.com/wp-content/uploads/2020/04/ESP8266-hookup.jpeg?w=768&ssl=1)

La resistencia para proteger el LED será la típica de 220 o 330 ohms. El cuadradito de color naranja es un sensor de tacto. Cualquier objeto metálico conectado con un cable bastará. Aunque si quieres, por ahora, lo puedes ignorar. Por ahora, únicamente necesitaremos el LED, así que si quieres puedes ignorar las conexiones `GPIO 0` y `GPIO 4`.

# Hola Mundo - Parpadeo ESP8266
Vamos a realizar el típico proyecto "Hola Mundo" para microcontroladores: un LED que parpadea. El clásico programa *Blink* para ESP8266 sería el siguiente:
```c++
int ledPin = 2;

void setup() {
  pinMode(ledPin, OUTPUT);  
  Serial.begin(115200);
}

void loop() {
  Serial.println("ENCENDIDO");
  digitalWrite(ledPin, HIGH);
  delay(1000);

  Serial.println("APAGADO");
  digitalWrite(ledPin, LOW);
  delay(500);

}
```
Hemos usado el GPIO 2 porque en algunas placas ESP8266 está conectada a un LED interno (como sucede con en placas Arduino con el pin 13). Aunque no siempre es el caso, en nuestra placa, por ejemplo no hay LED interno y hemos tenido que conectar un LED externo al GPIO 2 mediante su correspondiente resistencia.
Además hemos hecho uso del monitor serie para mostrar el estado del LED. Fíjate que hemos usado una velocidad de transferencia mayor. Es común en placas ESP8266 usar velocidades serie de 115200 baudios.

# Subir el programa
Después de teclear el programa deberás compilarlo y subirlo a la placa ESP8266. Con las placas basadas en Arduino es tan simple como pulsar el botón *Subir* y ambos se ejecutan automáticamente. Con placas basadas en ESP, no obstante, es posible que requieran de un paso adicional.

Comienzas igual, dándole al botón de *Subir* y comienza la compilación. Observarás que tarda algo más en compilar programas para ESP8266 que para Arduino. Observa el estado en la parte inferior del IDE de Arduino. Cuando finalice el proceso de compilación aparecerá el mensaje `"Conectando"`, seguido de unos puntos.

Cuando veas esto, pulsa el botón BOOT (a veces pone *IO0*) y mantenlo apretado hasta que aparezca el progreso de subida.

![BOOT, EN](https://i1.wp.com/dronebotworkshop.com/wp-content/uploads/2020/04/ESP8266-buttons.jpg?w=768&ssl=1)

Cuando el programa termine de subirse a la placa puede que necesites pulsar el botón *ENABLE* o *RESET* (algunas placas no necesitan este paso).

En el caso de la placa que estamos usando no ha sido necesario ninguno de los pasos anteriores. Al igual que con un Arduino normal, el programa se compila y sube automáticamente en cuanto pulsamos *Subir*, así que depende de la placa que sea necesario o no.

Si todo ha ido bien, deberías ver el LED parpadear y por el monitor serie deberías ver los mensajes "ENCENDIDO", "APAGADO" alternando, según el estado del LED.
