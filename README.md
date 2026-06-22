# Controlador Lógico para Microondas (VHDL / FPGA)

**Autores:** Arkaitz Díez González y Héctor Sánchez  
**Tecnologías:** VHDL, Intel Quartus Prime, ModelSim  
**Hardware Objetivo:** Familia Altera Cyclone IV (DE0-Nano)

Este repositorio aloja el diseño, desarrollo y validación del controlador lógico completo para un horno microondas comercial. El sistema ha sido descrito íntegramente mediante el lenguaje de descripción de hardware VHDL, orientado a su síntesis y despliegue sobre una FPGA.

A diferencia de un desarrollo de software secuencial tradicional, este proyecto modela el comportamiento del sistema mediante diseño digital concurrente, garantizando respuestas inmediatas a nivel de ciclo de reloj frente a las interacciones del usuario o las alertas de los sensores.

## ⚙️ Arquitectura y Características Principales

El núcleo del controlador se fundamenta en una **Máquina de Estados Finitos (FSM)** robusta, encargada de orquestar las transiciones seguras entre los distintos modos de operación (Espera, Cocinando, Pausa y Ajustes).

* **Modulación de Potencia (PWM):** Se ha implementado un sistema de Modulación por Ancho de Pulso para gestionar los distintos niveles de potencia del magnetrón, incluyendo un modo específico para descongelación.
* **Gestión de Tiempo en Tiempo Real:** Lógica de temporización precisa para la cuenta atrás de cocción y el mantenimiento del reloj del sistema.
* **Interrupciones de Seguridad Prioritarias:** El diseño incorpora lógica combinacional de alta prioridad conectada al sensor de la puerta y al detector de temperatura excesiva. Cualquier apertura accidental interrumpe el magnetrón de forma crítica, previniendo riesgos independientemente del estado actual de la FSM.
* **Interfaz de Usuario:** Gestión de entradas mediante pulsadores (Start, Stop), decodificación de señales de un encoder rotativo para el ajuste de tiempo, y control de salidas visuales (displays, iluminación interior y estado del ventilador).

## 📁 Contenido del Repositorio

El código fuente y el entorno de desarrollo se distribuyen empaquetados en archivos de archivo de Quartus (`.qar`), acompañados de la memoria técnica.

* `PLANTILLA_uOndas.qar`: Proyecto principal de Quartus que contiene la síntesis RTL, la asignación de pines y las descripciones VHDL del controlador.
* `PLANTILLA_uOndas_ParaBancoDePruebas.qar`: Entorno aislado con los *Testbenches* automatizados (Self-checking) diseñados para validar las transiciones de estado y la lógica PWM bajo condiciones límite.
* `Trabajo Final.pdf`: Memoria detallada del proyecto, incluyendo flujogramas operativos, esquemas de bloques y conclusiones de las pruebas.

## 🛠️ Cómo inspeccionar el proyecto

Dado que se trata de un proyecto de descripción hardware, la visualización de los esquemas RTL y la simulación de ondas requieren de herramientas específicas:

1. Instale [Intel Quartus Prime](https://www.intel.com/content/www/us/en/software/programmable/quartus-prime/overview.html) (La edición *Lite* gratuita es suficiente).
2. Para restaurar el código, abra Quartus y diríjase a `Project -> Restore Archived Project...`
3. Seleccione cualquiera de los archivos `.qar` proporcionados.
4. Para ejecutar los bancos de pruebas y observar los cronogramas de las señales, se recomienda inicializar la simulación a través de **ModelSim** o **Questa**.
