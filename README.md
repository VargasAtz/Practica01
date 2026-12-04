# 💡 Práctica: Control de encendido y apagado digital mediante pulsadores (Pull-Up interno) en ESP32

---

## 📋 Descripción

En esta práctica se desarrolla un sistema embebido basado en **ESP32** capaz de controlar el encendido y apagado de un actuador visual (**LED**) mediante dos interruptores pulsadores (**SW1** y **SW2**) configurados con resistencias **Pull-Up internas**. 

Este circuito representa la etapa base de lógica de control digital para el accionamiento independiente de múltiples cargas (LED, motor DC y foco) mediante microcontrolador.

La práctica integra:
- 🔘 Lectura de entradas digitales con lógica inversa (*Active-Low*).
- 🧲 Configuración de resistencias `INPUT_PULLUP` internas del ESP32.
- 💡 Control de salidas digitales (`OUTPUT`).
- 🧩 Uso de macros de preprocesador (`#define`) en C/C++ para legibilidad del código.
- 🖥️ Depuración de eventos mediante Monitor Serial.
- 🧪 Simulación mediante **Wokwi**.

---

## 🎯 Objetivo

Implementar un sistema de control digital *Set/Reset* (encendido/apagado) utilizando un **ESP32**, dos botones pulsadores y un LED indicador, comprendiendo la arquitectura eléctrica de los pines GPIO utilizados.

Al finalizar la práctica, el estudiante será capaz de:
1. Configurar pines GPIO como entradas digitales con resistencia pull-up interna (`INPUT_PULLUP`).
2. Conectar pulsadores directamente a tierra (`GND`) sin necesidad de resistencias externas.
3. Comprender el comportamiento de los pines de arranque (*strapping pins*) como el **GPIO 2** al configurarse como salida.
4. Implementar macros en C/C++ para abstraer operaciones de lectura y escritura en hardware.
5. Visualizar el estado de las pulsaciones a través del Monitor Serial.
6. Escalar la lógica de control hacia cargas de mayor potencia (motores y focos mediante etapas de aislamiento/potencia).

---

## 🧰 Material requerido

### Hardware

| Componente | Especificación | Cantidad |
| :--- | :--- | :---: |
| **ESP32 DevKit** | Módulo ESP32-WROOM-32 (38 pines) | 1 |
| **LED** | Diodo emisor de luz (Color rojo) | 1 |
| **Resistencia** | 1 kΩ (1000 Ω) limitadora de corriente | 1 |
| **Pulsadores (*Pushbuttons*)** | 2 pines / 4 pines (1 rojo para ON, 1 amarillo para OFF) | 2 |
| **Protoboard** | Tablero de pruebas | 1 |
| **Cables Dupont** | Macho-Macho / Macho-Hembra | Varios |
| **Cable USB** | Micro-USB para programación y alimentación | 1 |

---

## 🔌 Diagrama de conexión

### 🔘 Pulsadores SW1 y SW2 (Entradas Digitales)

Los pines **GPIO 21** y **GPIO 19** cuentan con resistencias *pull-up* internas que se habilitan por software mediante `INPUT_PULLUP`. Esto mantiene el estado lógico en `HIGH` (3.3 V) mientras los botones están en reposo y permite conectarlos directamente a `GND` al presionarlos, ahorrando componentes externos.

| Pulsador | Función | Terminal 1 | Terminal 2 |
| :--- | :--- | :--- | :--- |
| **SW1 (Rojo)** | Encendido (`ON`) | **GPIO 21** | **GND** |
| **SW2 (Amarillo)** | Apagado (`OFF`) | **GPIO 19** | **GND** |

```text
           ESP32 (Interno)
         ┌─────────────────┐
         │      3.3 V      │
         │        │        │
         │     [R_int]     │  (Pull-Up Interno ~45 kΩ)
         │        │        │
         │  GPIO 21 / 19 ──┼──────┐
         └─────────────────┘      │
                                 │  SW1 / SW2
                                 │
         ┌─────────────────┐      │
         │       GND ──────┼──────┘
         └─────────────────┘
```

### 💡 LED Indicador (Salida Digital)

El **GPIO 2** es un pin de arranque (*strapping pin*) del ESP32. Al configurarlo como salida (`OUTPUT`) en el código, no interfiere con el proceso de inicio del microcontrolador y permite controlar directamente el diodo LED en serie con una resistencia limitadora de **1 kΩ**.

| Componente | Pin / Terminal | Conexión |
| :--- | :--- | :--- |
| **Resistencia 1 kΩ** | Terminal 1 | **ESP32 GPIO 2** |
| **Resistencia 1 kΩ** | Terminal 2 | **Ánodo (+) del LED** |
| **LED Rojo** | Cátodo (-) | **ESP32 GND** |

```text
ESP32 GPIO 2 ────[ 1 kΩ ]────( + ) LED ( - )──── GND
```

---

## 🔗 Conexión completa

```text
                         ESP32
                 ┌───────────────────┐
                 │                   │
                 │           GPIO 21 ├───────────┐
                 │                   │          │  SW1 (Rojo - ON)
                 │           GPIO 19 ├───────────┼───────┐
                 │                   │           │       │  SW2 (Amarillo - OFF)
                 │               GND ├───────────┴───────┘
                 │                   │
                 │                   │
                 │            GPIO 2 ├────[ 1 kΩ ]────( + ) LED ( - ) ────┐
                 │                   │                                    │
                 │               GND ├────────────────────────────────────┘
                 │                   │
                 └───────────────────┘
```

---

## 📚 Configuración del proyecto

### PlatformIO (`platformio.ini`)

Este proyecto utiliza el núcleo estándar de Arduino para ESP32 sin requerir librerías externas adicionales:

```ini
[env:esp32dev]
platform = espressif32
board = esp32dev
framework = arduino
monitor_speed = 115200
```

---

## 💻 Código

Archivo: `src/main.cpp`

```cpp
#include <Arduino.h>

// ==========================================
// DEFINICIÓN DE PINES Y MACROS
// ==========================================
#define LED 2
#define SW1 21
#define SW2 19

#define PRENDE_LED digitalWrite(LED, HIGH)
#define APAGA_LED  digitalWrite(LED, LOW)
#define PRESSED(x) digitalRead(x) == 0

// ==========================================
// SETUP
// ==========================================
void setup() 
{
    Serial.begin(115200);

    // Configuración de salida y entradas con Pull-Up interno
    pinMode(LED, OUTPUT);
    pinMode(SW1, INPUT_PULLUP);
    pinMode(SW2, INPUT_PULLUP);
}

// ==========================================
// LOOP
// ==========================================
void loop() 
{
    // Evaluación del botón de encendido (SW1)
    if (PRESSED(SW1)) 
    {
        PRENDE_LED;
        Serial.println("Boton 1 pulsado");
        delay(100);
    }

    // Evaluación del botón de apagado (SW2)
    if (PRESSED(SW2)) 
    {
        APAGA_LED;
        Serial.println("Boton 2 pulsado");
        delay(100);
    }
}
```

---

## 🖥️ Resultado esperado

### Comportamiento físico / simulación
- **Estado inicial:** El LED permanece apagado (`LOW`).
- **Al presionar SW1 (Botón rojo):** El LED se enciende (`HIGH`) y mantiene su estado aunque se suelte el botón.
- **Al presionar SW2 (Botón amarillo):** El LED se apaga (`LOW`).

### Monitor Serial (`115200 baudios`)

```text
Boton 1 pulsado
Boton 2 pulsado
Boton 1 pulsado
```

---

## 🧪 Simulación en Wokwi

La práctica puede simularse utilizando los siguientes componentes en Wokwi:
- `board-esp32-devkit-c-v4`
- `wokwi-pushbutton` (x2)
- `wokwi-led` (Rojo)
- `wokwi-resistor` (1000 Ω)
- `wokwi-gnd`

### Estructura de archivos recomendada

```text
proyecto-control-led/
│
├── include/
├── lib/
├── src/
│   └── main.cpp
├── diagram.json
├── platformio.ini
└── README.md
```

### Archivo `diagram.json` (Wokwi)

```json
{
  "version": 1,
  "author": "Uri Shaked",
  "editor": "wokwi",
  "parts": [
    { "type": "board-esp32-devkit-c-v4", "id": "esp", "top": 0, "left": 0, "attrs": {} },
    {
      "type": "wokwi-led",
      "id": "led1",
      "top": 121.2,
      "left": 215.4,
      "attrs": { "color": "red", "flip": "1" }
    },
    { "type": "wokwi-gnd", "id": "gnd1", "top": 240, "left": 229.8, "attrs": {} },
    {
      "type": "wokwi-resistor",
      "id": "r1",
      "top": 157.55,
      "left": 115.2,
      "attrs": { "value": "1000" }
    },
    {
      "type": "wokwi-pushbutton",
      "id": "btn1",
      "top": -32.2,
      "left": 163.2,
      "attrs": { "color": "red", "xray": "1" }
    },
    {
      "type": "wokwi-pushbutton",
      "id": "btn2",
      "top": 35,
      "left": 163.2,
      "attrs": { "color": "yellow", "xray": "1" }
    },
    { "type": "wokwi-gnd", "id": "gnd2", "top": 76.8, "left": 249, "attrs": {} }
  ],
  "connections": [
    [ "esp:TX", "$serialMonitor:RX", "", [] ],
    [ "esp:RX", "$serialMonitor:TX", "", [] ],
    [ "esp:2", "r1:1", "green", [ "h0" ] ],
    [ "r1:2", "led1:A", "green", [ "v0" ] ],
    [ "led1:C", "gnd1:GND", "green", [ "v67.2", "h-38.8" ] ],
    [ "btn2:2.r", "gnd2:GND", "green", [ "h0" ] ],
    [ "btn1:2.r", "gnd2:GND", "green", [ "h29", "v67.4" ] ],
    [ "btn2:1.l", "esp:19", "green", [ "h-9.6", "v48", "h-57.6" ] ],
    [ "btn1:1.l", "esp:21", "green", [ "h-19.2", "v96" ] ]
  ],
  "dependencies": {}
}
```

---

## ⚠️ Problemas frecuentes

| Problema | Causa probable | Posible solución |
| :--- | :--- | :--- |
| **El LED no enciende** | Polaridad invertida del diodo | Verificar que el ánodo (pata larga) vaya a la resistencia y el cátodo a `GND`. |
| **El botón se activa solo (lecturas erráticas)** | Pin configurado como `INPUT` sin pull-up | Asegurar que el modo sea `INPUT_PULLUP` en `setup()`. |
| **El ESP32 no arranca al alimentarlo** | Pin de arranque forzado a nivel alto | Verificar que el GPIO 2 no reciba voltaje externo durante el reinicio. |
| **Múltiples mensajes por una sola pulsación** | Rebote mecánico (*bouncing*) | Ajustar el tiempo de `delay(100)` o implementar antirrebote con `millis()`. |
| **Monitor Serial ilegible** | Velocidad de baudios distinta | Confirmar que `monitor_speed = 115200` coincida con `Serial.begin(115200)`. |

---

## 🧠 Conceptos aprendidos

Esta práctica aplica el principio de **lógica inversa (Active-Low)** para entradas digitales y **enclavamiento por software (Set-Reset)** para salidas:

```text
PULSADOR (SW1 / SW2)                  PROCESAMIENTO                      ACTUADOR
   Reposo   ──► 3.3 V (1) ──┐
                            ├──► ESP32 (GPIO 21 / 19) ──► GPIO 2 ──► LED (ON / OFF)
   Pulsado  ──► 0.0 V (0) ──┘
```

- **Lógica *Active-Low*:** Gracias a `INPUT_PULLUP`, una lectura igual a `0` (`LOW`) indica que el circuito se cerró hacia `GND` (botón presionado), razón por la cual la macro `PRESSED(x)` evalúa `digitalRead(x) == 0`.
- **Memoria de estado:** Al no existir una instrucción `else` que apague el LED cuando se suelta `SW1`, el registro de salida del GPIO 2 retiene su estado hasta que `SW2` ejecuta `APAGA_LED`.

---

## 📊 Flujo del programa

```text
           INICIO
             │
             ▼
     Inicializar Serial
             │
             ▼
  Configurar GPIO 2 (OUTPUT)
             │
             ▼
 Configurar GPIO 21, 19 (PULLUP)
             │
             ▼
  ┌───► ¿SW1 presionado? ─── SÍ ───► Encender LED + Serial + 100 ms
  │          │
  │         NO
  │          │
  │          ▼
  │     ¿SW2 presionado? ─── SÍ ───► Apagar LED + Serial + 100 ms
  │          │
  │         NO
  │          │
  └──────────┘
```

---

## 📝 Actividad para el estudiante

Modifique el programa y el circuito para escalar la práctica hacia el control integral de múltiples dispositivos:

### Nivel 1 — Básico
1. Cambiar los mensajes del Monitor Serial para indicar el estado actual del actuador (`"LED ENCENDIDO"` / `"LED APAGADO"`).
2. Agregar un segundo LED indicador (color amarillo) en el **GPIO 4** que funcione de manera complementaria (encendido cuando el LED rojo esté apagado).

### Nivel 2 — Intermedio
1. Implementar el control mediante **un solo botón** (modo *toggle* o conmutación) utilizando una variable booleana de estado y detección de flanco de bajada.
2. Sustituir `delay(100)` por un algoritmo antirrebote (*debounce*) no bloqueante usando `millis()`.

### Nivel 3 — Integración (Sistema de 3 dispositivos)
1. Integrar el control independiente de **tres cargas**:
   - **Dispositivo 1:** LED indicador (GPIO 2).
   - **Dispositivo 2:** Motor DC (mediante driver L298N o transistor MOSFET + diodo flywheel).
   - **Dispositivo 3:** Foco de corriente alterna (mediante módulo Relevador optoacoplado).
2. Asignar pares de pulsadores o un menú por Monitor Serial para encender y apagar cada dispositivo de forma independiente.

---

## 📈 Extensión: Sistema de control de cargas (LED, Motor y Foco)

A partir de esta arquitectura base de entradas y salidas digitales, el sistema puede expandirse para gobernar cargas de baja, media y alta potencia respetando los límites de corriente de los pines del ESP32 (máx. 12–20 mA por GPIO):

```text
                                 ┌───► GPIO 2  ──► [Resistencia] ──► LED (Señalización)
                                 │
  Pulsadores ──► ESP32 (Control) ├───► GPIO 18 ──► [Transistor / Driver] ──► Motor DC
   (SW1..SWn)                    │
                                 └───► GPIO 23 ──► [Módulo Relevador] ─────► Foco AC (120 V)
```

---

## 📌 Competencias desarrolladas

- Configuración de entradas y salidas digitales en microcontroladores ESP32.
- Uso de resistencias *pull-up* internas y comprensión de pines de arranque (*strapping pins*).
- Implementación de lógica de enclavamiento *Set/Reset* por software.
- Uso de directivas de preprocesador (`#define`) para código limpio y modular.
- Simulación de circuitos electrónicos en Wokwi mediante archivos `diagram.json`.
- Depuración de sistemas embebidos mediante Monitor Serial.

---

## 👨‍💻 Autor

**Ángel de Jesús Alaniz Guerrero**
**Astrid Atzin Vargas Torres**  
**Edgar Antonio Ramirez Torres**  
Sistemas Embebidos — ESP32  
Práctica orientada al desarrollo de sistemas embebidos para el control digital de actuadores y cargas mecatrónicas.
