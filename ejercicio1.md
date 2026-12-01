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
Dado que el microcontrolador alterna periódicamente entre los estados de *Deep Sleep*, lectura de sensores por bus I2C y transmisión RF durante un periodo total $T = 3600$ s, la carga eléctrica acumulada en cada ciclo se obtiene integrando la corriente instantánea $i(t)$ y discretizándola según los tres modos del perfil de consumo:
$$ Q_{\text{ciclo}} = \int_{0}^{T} i(t)\,dt = \sum_{k=1}^{3} I_k\,\Delta t_k \tag{1}$$
donde $I_k$ representa la corriente media y $\Delta t_k$ el tiempo activo de cada estado operativo ($15\ \mu\text{A}$ durante $3590$ s, $12$ mA durante $2$ s y $120$ mA durante $8$ s).

### Transitorio de estabilización en el regulador LDO
Al despertar del modo *Deep Sleep* para activar el transceptor RF, el condensador de desacoplo $C_{\text{dec}}$ situado a la salida del regulador LDO responde exponencialmente hasta estabilizar la línea de alimentación en $V_{\text{CC}} = 3{,}3$ V (sin exceder nunca el límite absoluto de $3{,}6$ V):
$$ v_C(t) = V_{\text{CC}}\left(1 - e^{-\frac{t}{R_{\text{LDO}}\,C_{\text{dec}}}}\right) + V_0\,e^{-\frac{t}{R_{\text{LDO}}\,C_{\text{dec}}}} \tag{2}$$
siendo $V_0$ la tensión inicial previa al pulso de corriente y $R_{\text{LDO}}$ la resistencia equivalente de salida del regulador.

### Balance de enlace radioeléctrico en exteriores
La potencia recibida $P_{\text{rx}}$ en la estación base tras propagarse la trama de telemetría en espacio libre a una distancia $d$ y frecuencia portadora $f$ viene determinada por la expresión logarítmica de Friis:

$$ P_{\text{rx}} = P_{\text{tx}} + G_{\text{tx}} + G_{\text{rx}} - 20\log_{10}\left(\frac{4\pi d f}{c}\right) - L_{\text{ext}} \tag{3}$$

donde $P_{\text{tx}}$ es la potencia emitida por el módulo inalámbrico, $G_{\text{tx}}$ y $G_{\text{rx}}$ son las ganancias de antena, $c$ es la velocidad de la luz en el vacío y $L_{\text{ext}}$ agrupa las pérdidas adicionales por atenuación ambiental en exteriores.

### Cálculo del punto de rocío a partir del sensor digital
A partir de la temperatura ambiente $T_{\text{amb}}$ (en $^{\circ}$C) y la humedad relativa $HR$ (en %) adquiridas por el sensor digital, el firmware estima la temperatura del punto de rocío $T_d$ mediante la aproximación logarítmica de Magnus-Tetens ($\alpha = 17{,}62$ y $\beta = 243{,}12\ ^{\circ}\text{C}$):

$$ T_d = \frac{\beta\left[\ln\left(\frac{HR}{100}\right) + \frac{\alpha\,T_{\text{amb}}}{\beta + T_{\text{amb}}}\right]}{\alpha - \left[\ln\left(\frac{HR}{100}\right) + \frac{\alpha\,T_{\text{amb}}}{\beta + T_{\text{amb}}}\right]} \tag{4}$$

### Criterio de autonomía mínima de la batería LiPo
Finalmente, considerando una batería LiPo de capacidad nominal $C_{\text{bat}}$ (en mAh), una profundidad de descarga segura DoD, el rendimiento energético $\eta_{\text{LDO}}$ y la corriente media horaria $I_{\text{media}} = Q_{\text{ciclo}}/T$, el tiempo de operación autónoma sin aporte solar debe cumplir:

$$ A_{\text{días}} = \frac{C_{\text{bat}}\,\eta_{\text{LDO}}\,\text{DoD}}{24\,I_{\text{media}}} \geq 365 \tag{5}$$



