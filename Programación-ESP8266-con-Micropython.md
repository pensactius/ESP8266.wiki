(_extraído de [Python for Undergraduate Engineers](https://pythonforundergradengineers.com/what-is-micropython.html)_)

# Qué es Micropython 

Micropython es una versión de Python diseñada para ejecutarse en microcontroladores de bajo consumo. Normalmente Python se ejecuta en un ordenador de mesa o portátil (o también en grandes servidores). En comparación con un ordenador de mesa o portátil un microcontrolador es mucho más pequeño, barato y menos potente. Una versión "normal" de Python no podría ejecutarse en un microcontrolador, ya que Python de por sí requiere de más potencia, memoria RAM y disco duro de las que un microcontrolador puede ofrecer.

Para que Micropython pueda ejecutarse en una placa de características tan limitadas como el ESP8266, Micropython contiene únicamente un subconjunto de las funcionalidades de una versión completa de Python. Esto permite que Micropython sea muy compacto (alrededor de unos 600 KB para la versión de ESP8266) y usa muy poca memoria (tan sólo unos 16 KB según la página principal de Micropython.

Incluso existe la opción de probar Micopython de forma online con [este simulador online de Micropython](https://micropython.org/unicorn/). El emulador permite ejecutar comandos en un entorno Micropython y ver los resultados en una placa pyboard virtual.

# ¿Qué se puede hacer con Micropython?

Micropython se puede instalar en microcontroladores baratos como el ESP8266. Todo lo que puede hacer el microcontrolador lo puede hacer Micropython también. Por ejemplo usar el microcontrolador como sensor remoto para medir temperatura, humedad o intensidad de luz.
Micropython puede usarse también para hacer parpadear los LEDs, controlar matrices de LEDs, o controlar pequeñas pantallas. Micropython puede controlar motores servo, motores paso a paso y selenoides. También se puede usar para monitorizar niveles de agua, controlar robots o controlar los niveles de voltaje en sistemas embebidos.

# ¿Por qué aprender Micropython?

Python es un lenguaje de programación muy potente pero a la vez muy sencillo de aprender. Es muy común usar Python para resolver problemas de ingenería como cálculos, estadística, modelado y visualización. Pero Python de por sí es muy limitado a la hora de controlar dispositivos externos al ordenador en que se está ejecutando. Además no sería práctico dejar un portátil al aire libre para medir la temperatura o niveles de agua; pero sí podrías dejar un pequeño y barato microcontrolador junto a un sensor de temperatura o de niveles de agua. Un pequeño robot no podría transportar un pesado portátil, pero un pequeño, ligero y barato microcontrolador de bajo consumo podría controlar un simple robot. No querrías usar un portátil para controlar cada pequeño proyecto electrónico que necesites realizar, pero sí podrías usar un módulo con conexión WiFi que cuesta tan sólo 2€.