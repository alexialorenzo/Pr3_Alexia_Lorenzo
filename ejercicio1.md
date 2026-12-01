# Especificación Técnica: Nodo Sensor IoT Autónomo

Este documento describe la arquitectura básica de un nodo sensor inalámbrico diseñado para la monitorización ambiental en exteriores. El sistema ha sido optimizado para operar en modo ultra-low power, garantizando una autonomía superior a un año sin necesidad de mantenimiento. Bajo ninguna circunstancia debe alimentarse el módulo con una tensión superior a **3,6 V en corriente continua**.

## Principio de diseño

>"Un sistema embebido bien diseñado no se mide solo por su capacidad de cálculo, sino por la eficiencia con la que gestiona cada miliamperio durante sus ciclos de reposo."

## Componentes principales

El prototipo integra los siguientes subsistemas de hardware:
* Microcontrolador principal con conectividad inalámbrica integrada.
* Sensor digital de temperatura y humedad relativa por bus I2C.
* Regulador de tensión LDO de baja corriente de reposo.
* Batería recargable de litio-polímero (LiPo) y panel solar compacto.

## Procedimiento de puesta en marcha
Para verificar el funcionamiento inicial en laboratorio, sigue este orden:
1. Comprobar la continuidad y descartar cortocircuitos entre las líneas de alimentación ( VCC y
GND ).
2. Conectar el programador USB-UART al puerto de depuración de la placa.
3. Cargar el firmware base y abrir el monitor serie a 115200 baudios.
4. Verificar la recepción de la primera trama de telemetría.

## Perfil de consumo eléctrico
|Modo de operación|Corriente media|Tiempo activo por ciclo|
|---------|---------|---------|
|Deep Sleep|15 µA|59 min 50 s|
|Lectura de sensores |12 mA|2 s|
|Transmisión RF|120 mA|8 s|

## Referencias y esquema
Para consultar el mapa completo de pines y registros, revisa la [documentación oficial de Espressif](https://documentation.espressif.com/en/documentList?eol=false).

![Diagrama de bloques del nodo IoT — Arquitectura del sistema](nodo_iot.jpg "nodo_iot")

## Modelado matemático y balance energético
Para dimensionar correctamente la etapa de alimentación y verificar en laboratorio que el nodo supera el año de autonomía sin mantenimiento, es necesario formular las relaciones analíticas que gobiernan su consumo eléctrico, la estabilidad de la tensión regulada, el alcance radioeléctrico y el procesado de las medidas ambientales.

### Carga eléctrica consumida por el ciclo de operación
Dado que el microcontrolador alterna periódicamente entre los estados de *Deep Sleep*, lectura de sensores por bus I2C y transmisión RF durante un periodo total T = 3600 s, la carga eléctrica acumulada en cada ciclo se obtiene integrando la corriente instantánea i(t) y discretizándola según los tres modos del perfil de consumo:



