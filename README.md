# StepCounter - Contador de Pasos en Android

Aplicación móvil nativa para Android desarrollada en **Kotlin** que utiliza el sensor de hardware del dispositivo (`Sensor.TYPE_STEP_COUNTER`) para contabilizar los pasos diarios del usuario. La aplicación calcula el progreso del día guardando un punto de partida (*baseline*) local mediante `SharedPreferences` y permite reiniciar el conteo manualmente.

## Requisitos previos
* **Android Studio** con JDK 17 o superior.
* Un **dispositivo físico Android** (Android 7.0 / API 24 o superior) con sensor podómetro integrado y **Depuración USB** activada *(los emuladores generalmente no simulan este sensor de hardware)*.

## Pasos para ejecutar el proyecto
1. Clona este repositorio:
   ```bash
   git clone [https://github.com/tu-usuario/StepCounter.git](https://github.com/tu-usuario/StepCounter.git)