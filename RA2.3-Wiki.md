# Monitoreo de Nivel de Tanque de Líquido – Lógica Combinacional (Ladder)
**Curso:** Automatización y control de procesos | **Estudiante:** Giovanni Andrea Raffa Fiorello  
**Fecha:** Abril 2026 | **Universidad:** Universidad de La Sabana

---

## Tabla de Contenidos
1. [Planteamiento del Problema](#1-planteamiento-del-problema)
2. [Descripción del Sistema](#2-descripción-del-sistema)
3. [Tabla de Verdad y Diseño Lógico](#3-tabla-de-verdad-y-diseño-lógico)
4. [Diseño Ladder en CODESYS](#4-diseño-ladder-en-codesys)
5. [Diseño del HMI en CODESYS](#5-diseño-del-hmi-en-codesys)
6. [Simulación y Validación en CODESYS](#6-simulación-y-validación-en-codesys)
7. [Esquema del Circuito en Hardware](#7-esquema-del-circuito-en-hardware)
8. [Implementación en OpenPLC](#8-implementación-en-openplc)
9. [Validación con Hardware Real](#9-validación-con-hardware-real)
10. [Conclusiones](#10-conclusiones)
11. [Referencias](#11-referencias)

---

## 1. Planteamiento del Problema

¿Cómo puede la automatización industrial utilizarse para monitorear los niveles de un tanque de líquido químico, reduciendo así el consumo de energía y el desperdicio de líquido?

En la industria química, el monitoreo manual de niveles de tanques es costoso, impreciso y propenso a errores humanos. La automatización mediante lógica Ladder implementada en un PLC permite detectar en tiempo real el estado del tanque (vacío, nivel bajo, nivel correcto, desbordamiento o fallo de sensor), activando las señales de alerta correspondientes sin intervención humana continua.

---

## 2. Descripción del Sistema

El sistema monitorea el nivel de un tanque de líquido químico utilizando tres sensores binarios y cinco indicadores luminosos. Los sensores están posicionados físicamente en distintas alturas del tanque, lo que impone una restricción física: si el sensor superior detecta líquido, los inferiores también deben detectarlo. Cualquier combinación que viole esta restricción física se considera un error de sensor.

**Entradas (Sensores):**
| Variable | Descripción |
|----------|-------------|
| B1 | Sensor de tanque vacío (parte inferior) |
| B2 | Sensor de nivel mínimo de llenado (parte media) |
| B3 | Sensor de desbordamiento (parte superior) |

**Salidas (Indicadores):**
| Variable | Descripción |
|----------|-------------|
| H1 | Nivel de llenado correcto |
| H2 | Nivel de llenado demasiado bajo |
| H3 | Nivel de llenado demasiado alto |
| H4 | Tanque vacío |
| H5 | Error – señal de sensor defectuoso |

> ⚠️ **Nota:** Si una combinación de señales es físicamente imposible debido a un sensor defectuoso, H5 se activa. El caso en que los tres sensores leen 0 (tanque vacío) **no** se considera un error.

---

## 3. Tabla de Verdad y Diseño Lógico

### Tabla de Verdad
| B3 | B2 | B1 | Estado | H1 | H2 | H3 | H4 | H5 |
|----|----|----|--------|----|----|----|----|-----|
| 0 | 0 | 0 | Tanque vacío | 0 | 0 | 0 | 1 | 0 |
| 0 | 0 | 1 | Nivel muy bajo | 0 | 1 | 0 | 0 | 0 |
| 0 | 1 | 1 | Nivel correcto | 1 | 0 | 0 | 0 | 0 |
| 1 | 1 | 1 | Desbordamiento | 0 | 0 | 1 | 0 | 0 |
| 0 | 1 | 0 | ❌ Imposible | 0 | 0 | 0 | 0 | 1 |
| 1 | 0 | 0 | ❌ Imposible | 0 | 0 | 0 | 0 | 1 |
| 1 | 1 | 0 | ❌ Imposible | 0 | 0 | 0 | 0 | 1 |
| 1 | 0 | 1 | ❌ Imposible | 0 | 0 | 0 | 0 | 1 |

De las 8 combinaciones posibles con 3 bits, solo 4 son físicamente válidas. Las otras 4 indican fallo de sensor y activan H5.

### Ecuaciones Booleanas
* **H4** = /B3 · /B2 · /B1 → Tanque vacío: ningún sensor activo
* **H2** = /B3 · /B2 · B1 → Solo el sensor inferior activo
* **H1** = /B3 · B2 · B1 → Sensores inferior y medio activos
* **H3** = B3 · B2 · B1 → Los tres sensores activos
* **H5** = (B3·/B2) + (B2·/B1) + (B3·/B1) → Combinación físicamente imposible

---

## 4. Diseño Ladder en CODESYS

El programa Ladder fue desarrollado en CODESYS usando variables globales declaradas en el GVL (Global Variable List). Se implementaron 5 redes (rungs), una por cada salida del sistema.

**Variables globales (GVL):**

```
VAR_GLOBAL
B1 : BOOL; (* Sensor tanque vacío - parte inferior )
B2 : BOOL; ( Sensor nivel mínimo - parte media )
B3 : BOOL; ( Sensor desbordamiento - parte superior )
H1 : BOOL; ( Nivel correcto )
H2 : BOOL; ( Nivel muy bajo )
H3 : BOOL; ( Nivel demasiado alto )
H4 : BOOL; ( Tanque vacío )
H5 : BOOL; ( Error - sensor defectuoso *)
END_VAR
```

**Descripción de cada rung:**

| Rung | Lógica | Salida |
|------|--------|--------|
| 1 | /B1 · /B2 · /B3 | H4 – Tanque vacío |
| 2 | B1 · /B2 · /B3 | H2 – Nivel muy bajo |
| 3 | B1 · B2 · /B3 | H1 – Nivel correcto |
| 4 | B1 · B2 · B3 | H3 – Desbordamiento |
| 5 | (B3·/B2) + (B2·/B1) + (B3·/B1) | H5 – Error |

> 📷 **[Insertar captura del programa Ladder completo en CODESYS]**

> 📷 **[Insertar captura del GVL con las variables declaradas]**

---

## 5. Diseño del HMI en CODESYS

El HMI fue diseñado en CODESYS Visualization e incluye los siguientes elementos:

- **3 switches interactivos** vinculados a las variables B1, B2 y B3, que permiten simular el estado de los sensores durante la simulación
- **5 lámparas indicadoras** vinculadas a H1, H2, H3, H4 y H5, con colores diferenciados para cada estado
- **Etiquetas de texto** descriptivas para cada elemento

**Colores de las lámparas:**
| Lámpara | Color | Estado |
|---------|-------|--------|
| H1 | Verde | Nivel correcto |
| H2 | Amarillo | Nivel muy bajo |
| H3 | Rojo | Desbordamiento |
| H4 | Gris | Tanque vacío |
| H5 | Rojo intenso | Error de sensor |

> 📷 **[Insertar captura del HMI en modo diseño]**

> 📷 **[Insertar captura del HMI en modo simulación con una combinación activa]**

---

## 6. Simulación y Validación en CODESYS

La simulación se realizó usando el simulador virtual **CODESYS Control Win V3**, sin necesidad de hardware físico. Se probaron las 8 combinaciones posibles de sensores:

| Prueba | B3 | B2 | B1 | Resultado esperado | Resultado obtenido |
|--------|----|----|----|--------------------|-------------------|
| 1 | 0 | 0 | 0 | H4 = TRUE | ✅ Correcto |
| 2 | 0 | 0 | 1 | H2 = TRUE | ✅ Correcto |
| 3 | 0 | 1 | 1 | H1 = TRUE | ✅ Correcto |
| 4 | 1 | 1 | 1 | H3 = TRUE | ✅ Correcto |
| 5 | 0 | 1 | 0 | H5 = TRUE | ✅ Correcto |
| 6 | 1 | 0 | 0 | H5 = TRUE | ✅ Correcto |
| 7 | 1 | 1 | 0 | H5 = TRUE | ✅ Correcto |
| 8 | 1 | 0 | 1 | H5 = TRUE | ✅ Correcto |

> 📷 **[Insertar captura del HMI en simulación mostrando H4 activo (estado inicial)]**

> 📷 **[Insertar captura del HMI mostrando H1 activo (B1 y B2 encendidos)]**

> 📷 **[Insertar captura del HMI mostrando H5 activo (combinación de error)]**

---

## 7. Esquema del Circuito en Hardware

El circuito fue montado en una protoboard de 400 puntos conectada a un Arduino UNO R3 compatible (chipset CH340). Los pulsadores simulan los sensores del tanque y los LEDs simulan los indicadores luminosos.

**Mapeo de pines:**

| Variable | Tipo | Pin Arduino | Dirección OpenPLC |
|----------|------|-------------|-------------------|
| B1 | Entrada (pulsador) | Pin 2 | %IX0.0 |
| B2 | Entrada (pulsador) | Pin 3 | %IX0.1 |
| B3 | Entrada (pulsador) | Pin 4 | %IX0.2 |
| H1 | Salida (LED verde) | Pin 8 | %QX0.0 |
| H2 | Salida (LED amarillo) | Pin 9 | %QX0.1 |
| H3 | Salida (LED rojo) | Pin 10 | %QX0.2 |
| H4 | Salida (LED gris/blanco) | Pin 11 | %QX0.3 |
| H5 | Salida (LED rojo) | Pin 12 | %QX0.4 |

**Componentes utilizados:**
| Componente | Cantidad | Función |
|------------|----------|---------|
| Arduino UNO R3 (compatible CH340) | 1 | Ejecución del runtime de OpenPLC |
| Pulsadores | 3 | Simular sensores B1, B2, B3 |
| LEDs (rojo, verde, amarillo, blanco) | 5 | Indicadores H1 a H5 |
| Resistencias 220Ω | 5 | Limitación de corriente para LEDs |
| Resistencias 10kΩ | 3 | Pull-down para entradas |
| Protoboard 400 puntos | 1 | Montaje del circuito |
| Cables jumper macho-macho | 20 | Conexiones |
| Cable USB tipo A-B | 1 | Programación y alimentación |

> 📷 **[Insertar foto del circuito montado en la protoboard]**

> 📷 **[Insertar esquema del circuito — diagrama de conexiones]**

---

## 8. Implementación en OpenPLC

El programa Ladder fue replicado en **OpenPLC Editor v4** y compilado para la placa **Arduino UNO R3**. El firmware generado fue cargado directamente al Arduino mediante el puerto serial COM3.

**Variables declaradas en OpenPLC:**

| Variable | Clase | Tipo | Dirección |
|----------|-------|------|-----------|
| B1 | Input | BOOL | %IX0.0 |
| B2 | Input | BOOL | %IX0.1 |
| B3 | Input | BOOL | %IX0.2 |
| H1 | Output | BOOL | %QX0.0 |
| H2 | Output | BOOL | %QX0.1 |
| H3 | Output | BOOL | %QX0.2 |
| H4 | Output | BOOL | %QX0.3 |
| H5 | Output | BOOL | %QX0.4 |

**Proceso de carga:**
1. Se diseñó el Ladder en OpenPLC Editor replicando la lógica de CODESYS
2. Se seleccionó **Arduino UNO** como dispositivo target
3. Se seleccionó el puerto **COM3**
4. Se compiló y cargó exitosamente — el sketch ocupa solo 2468 bytes (7%) de la memoria del Arduino

> 📷 **[Insertar captura del Ladder en OpenPLC Editor]**

> 📷 **[Insertar captura de la tabla de variables en OpenPLC]**

> 📷 **[Insertar captura del log de compilación exitosa]**

---

## 9. Validación con Hardware Real

Con el firmware cargado en el Arduino, se probaron las 4 combinaciones válidas presionando los pulsadores físicos:

| Prueba | Pulsadores activos | LED encendido | Resultado |
|--------|-------------------|---------------|-----------|
| Tanque vacío | Ninguno | H4 | ✅ Correcto |
| Nivel muy bajo | B1 | H2 | ✅ Correcto |
| Nivel correcto | B1 + B2 | H1 | ✅ Correcto |
| Desbordamiento | B1 + B2 + B3 | H3 | ✅ Correcto |

> 📷 **[Insertar foto del hardware mostrando H4 encendido (tanque vacío)]**

> 📷 **[Insertar foto del hardware mostrando H1 encendido (nivel correcto)]**

> 🎥 **[Insertar enlace al video de demostración]**

---

## 10. Conclusiones

- La lógica combinacional Ladder permite implementar de forma clara y eficiente el monitoreo de niveles de un tanque industrial, traduciendo directamente las ecuaciones booleanas en redes de contactos y bobinas.

- CODESYS demostró ser una herramienta poderosa para el diseño y simulación de programas PLC, permitiendo verificar el correcto funcionamiento de la lógica antes de implementarla en hardware real.

- OpenPLC permitió validar la solución en hardware real con un Arduino UNO, demostrando que las herramientas open-source son una alternativa viable y económica a los PLCs industriales tradicionales.

- La detección de errores de sensor mediante la señal H5 es un ejemplo práctico de cómo los sistemas de automatización pueden incluir mecanismos de seguridad y diagnóstico, mejorando la confiabilidad del proceso.

- El proyecto integró exitosamente el ciclo completo de desarrollo: diseño lógico → simulación → implementación en hardware → validación.

---

## 11. Referencias

[1] OpenPLC Project, "OpenPLC Runtime," *openplcproject.com*, 2024. [Online]. Available: https://openplcproject.com

[2] CODESYS GmbH, "CODESYS Development System," *codesys.com*, 2024. [Online]. Available: https://www.codesys.com

[3] Arduino, "Arduino UNO Rev3 Datasheet," *arduino.cc*, 2024. [Online]. Available: https://store.arduino.cc/products/arduino-uno-rev3

[4] K. Stouffer, J. Falco, and K. Scarfone, "Guide to Industrial Control Systems (ICS) Security," *NIST Special Publication 800-82*, National Institute of Standards and Technology, 2023. [Online]. Available: https://doi.org/10.6028/NIST.SP.800-82r3

[5] M. P. Groover, *Automation, Production Systems, and Computer-Integrated Manufacturing*, 4th ed. Pearson, 2022.

[6] G. Giannini, "RA2.3 – Monitoreo de Nivel de Tanque," *GitHub Wiki*, 2026. [Online]. Available: https://github.com/gianni28/RA2.3/wiki/RA2.3-Wiki