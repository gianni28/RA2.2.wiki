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

---

## 2. Descripción del Sistema
El sistema monitorea el nivel de un tanque de líquido químico utilizando tres sensores binarios y cinco indicadores luminosos.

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

### Ecuaciones Booleanas
* H4 = /B3 · /B2 · /B1
* H2 = /B3 · /B2 · B1
* H1 = /B3 · B2 · B1
* H3 = B3 · B2 · B1
* H5 = (B3·/B2) + (B2·/B1) + (B3·/B1)

---

## 4. Diseño Ladder en CODESYS
> 🔧 *Sección en progreso – se agregarán capturas del programa Ladder en CODESYS.*

---

## 5. Diseño del HMI en CODESYS
> 🔧 *Sección en progreso – se agregarán capturas del HMI una vez implementado.*

---

## 6. Simulación y Validación en CODESYS
> 🔧 *Sección en progreso – se documentarán los resultados de la simulación.*

---

## 7. Esquema del Circuito en Hardware
> 🔧 *Sección en progreso – se agregará el diagrama del circuito tras el montaje.*

**Componentes utilizados:**
| Componente | Cantidad | Función |
|------------|----------|---------|
| Arduino UNO R3 (compatible) | 1 | Ejecución del runtime de OpenPLC |
| Pulsadores (switches) | 3 | Simular sensores B1, B2, B3 |
| LEDs (rojo, verde, amarillo) | 5 | Indicadores H1 a H5 |
| Resistencias 220Ω | 5 | Limitación de corriente para LEDs |
| Resistencias 10kΩ | 3 | Pull-down para entradas |
| Protoboard 400 puntos | 1 | Montaje del circuito |
| Cables jumper | 20 | Conexiones |

---

## 8. Implementación en OpenPLC
> 🔧 *Sección en progreso – se documentará la configuración de OpenPLC y el programa Ladder.*

---

## 9. Validación con Hardware Real
> 🔧 *Sección en progreso – se agregarán fotos y resultados de las pruebas con hardware.*

---

## 10. Conclusiones
> 🔧 *Sección en progreso – se escribirán las conclusiones tras la implementación completa.*

---

## 11. Referencias
> 🔧 *Se completarán las referencias en formato IEEE.*