# Preguntas de Reflexión — Proyecto StepCounter

### 1. Sensor dedicado vs. acelerómetro
* **Ventajas del sensor dedicado (`TYPE_STEP_COUNTER`):** Utiliza un coprocesador de bajo consumo integrado en el hardware del dispositivo, permitiendo contar pasos continuamente en segundo plano sin mantener activa la CPU principal ni drenar la batería. Además, emplea algoritmos calibrados por el fabricante que filtran falsos positivos (como vibraciones en vehículo o movimientos bruscos de la mano), logrando mayor precisión que una detección manual.
* **Alternativa si no existe el sensor:** Implementaría un detector de respaldo utilizando el acelerómetro (`Sensor.TYPE_ACCELEROMETER`), aplicando un filtro de paso bajo y detectando picos en la magnitud del vector de aceleración ($a = \sqrt{x^2 + y^2 + z^2}$) dentro de la frecuencia normal de caminata humana (1 a 3 pasos por segundo), informando al usuario que el consumo energético será mayor[cite: 1].

### 2. Permiso en tiempo de ejecución
* **¿Por qué es un permiso sensible?** Desde Android 10 (API 29), `ACTIVITY_RECOGNITION` se clasifica como permiso peligroso porque los patrones de actividad física revelan información privada sobre los hábitos diarios del usuario, sus horarios de descanso, nivel de sedentarismo e incluso posibles condiciones de salud o movilidad.
* **Diseño de pantalla ante el permiso:** Antes de invocar el cuadro de diálogo del sistema, mostraría una vista explicativa (*rationale*) indicando que el permiso solo se usa para leer el podómetro de forma local y que ningún dato sale del teléfono. Si el usuario lo rechaza, mostraría un mensaje claro en la pantalla explicando por qué el conteo está inactivo junto con un botón para reintentar o abrir directamente los **Ajustes de la aplicación** (`Settings.ACTION_APPLICATION_DETAILS_SETTINGS`)[cite: 1].

### 3. Un contador acumulado
* **Cómo lo resuelve `StepStore`:** Dado que `TYPE_STEP_COUNTER` devuelve el acumulado total desde el último encendido del teléfono, `StepStore` guarda en `SharedPreferences` la fecha del día (`yyyy-MM-dd`) y la lectura inicial del sensor (`baseline`), calculando los pasos diarios mediante la resta `totalSinceBoot - baseline`.
* **Casos que no cubre bien:**
    * **Reinicios a mitad del día:** Si el usuario lleva 3,000 pasos y reinicia el celular, el sensor vuelve a 0; `StepStore` detecta `totalSinceBoot < baseline` y reinicia `baseline` a 0, perdiendo los 3,000 pasos previos al reinicio.
    * **App cerrada durante horas:** Si el teléfono se reinicia por la mañana, el usuario camina todo el día sin abrir la app y la abre por la noche, el valor nocturno se guarda como `baseline` inicial y el contador mostrará 0 pasos.
    * **Cambio de huso horario:** Al viajar entre zonas horarias, `SimpleDateFormat` con la zona local puede adelantar o atrasar el corte de día antes de cumplirse 24 horas reales.
* **Solución para un historial confiable:** Utilizaría una base de datos local con **Room (SQLite)** para registrar deltas periódicos mediante un **Worker (`WorkManager`)** programado por horas y un `BroadcastReceiver` que escuche los eventos del sistema (`ACTION_BOOT_COMPLETED` y `ACTION_SHUTDOWN`) almacenando marcas de tiempo en UTC[cite: 1].

### 4. Privacidad y batería
* **Ventajas del almacenamiento local:** Garantiza privacidad total por diseño (los datos biométricos y de movimiento nunca abandonan el dispositivo), elimina costos de servidor y permite que la app funcione sin conexión a internet y con mínimo impacto en la batería.
* **Decisiones para sincronizar con un servidor:**
    1. **Seguridad y transporte:** Transmitir los datos cifrados bajo HTTPS (TLS) con tokens seguros (OAuth 2.0 / JWT) y cifrado en reposo en el backend.
    2. **Minimización de datos:** Sincronizar únicamente totales agregados por hora o por día en lugar de lecturas continuas del sensor en tiempo real.
    3. **Optimización de batería:** Agrupar los envíos en segundo plano mediante `WorkManager` configurando restricciones para ejecutarse solo con conexión Wi-Fi y cuando la batería no esté en nivel crítico[cite: 1].

### 5. Mejoras y a quién ayuda
* **Funciones a agregar:** Una **meta diaria configurable** con indicador visual de progreso, un **historial semanal** con gráfica de barras, cálculo de **distancia estimada (km) y calorías**, y recordatorios suaves tras periodos prolongados de inactividad.
* **Público objetivo y adaptación de diseño:** Sería especialmente útil para **adultos mayores** o personas en **rehabilitación física** que requieren monitorear su movilidad diaria de forma segura. Para ellos, adaptaría la interfaz con alto contraste de color, tipografía grande y legible, ausencia de submenús complejos (toda la información en una pantalla principal), retroalimentación háptica/sonora al alcanzar la meta y botones amplios fáciles de presionar[cite: 1].