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
