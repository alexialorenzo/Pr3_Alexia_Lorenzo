### Ejercicio 4.1:  Depuración de sintaxis JSON en Visual Studio Code
Bloque de código corregido:
```json
{
    "frecuencia_mhz": 868.1,
    "protocolo": "LoRaWAN",
    "ganancia_antena_dbi": 2.15,
    "sf_permitidos": [7, 9, 12]
}
```

### Ejercicio 4.2: Ampliación y modelado del JSON NODO-TELEMETRIA-01
```json
{
    "nodo_id": "NODO-TELEMETRIA-01",
    "ubicacion": "Laboratorio de Electrónica",
    "activo": true,
    "bateria_v": 3.72,
    "tension_regulada_nominal": 3.3,
    "limite_maximo_absoluto_alimentacion": 3.6,
    "velocidad_puerto_serie": 115200,
    "medidas": {
        "temperatura_c": 23.4,
        "humedad_rel": 58.1,
        "historial_5min": [23.1, 23.2, 23.4]
    },
    "perfil_consumo": [
        { "estado": "deep sleep", "corriente_ma": 0.015, "duracion_s": 3590 },
        { "estado": "lectura de sensores", "corriente_ma": 12, "duracion_s": 2 },
        { "estado": "transmision RF", "corriente_ma": 120, "duracion_s": 8 }
    ],
    "fallo_sensor": null
}
```
