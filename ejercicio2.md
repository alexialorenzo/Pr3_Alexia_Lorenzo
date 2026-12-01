```{mermaid}
%%| label: fig-flujo
%%| fig-cap: "Esquema general de telemetría via WiFi"
flowchart LR
    A(["Sensor de tempreatura"]) --> B(["Microcontrolador"])
    C(["Sensor de humedad"]) --> B
    D(["Sensor de presión"]) --> B
    B --> E(["WiFi"])
    E --> F(["Servidor"])
```

```{mermaid}
%%| label: fig-flujo
%%| fig-cap: " Proceso de desarrollo de hardware"
flowchart TD
    A(["Inicio"]) --> B["Definir requisitos"]
    B --> C["Diseño de circuito y PCB"]
    C --> D["Montaje y programación"]
    D --> E{"¿Funciona?"}
    E -- Si --> F["Documentación"]
    E -- No --> C
    F --> G(["Fin"])
    style A fill:#F9D43A,color:#000,stroke:none
    style B fill:#3D7CC9,color:#fff,stroke:none
    style C fill:#3D7CC9,color:#fff,stroke:none
    style D fill:#3DA85A,color:#fff,stroke:none
    style E fill:#D63B3B,color:#fff,stroke:none
    style F fill:#8E44AD,color:#fff,stroke:none
    style G fill:#8E44AD,color:#fff,stroke:none
```

