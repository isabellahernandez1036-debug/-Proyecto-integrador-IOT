## Aeris qualitas: Monitor de calidad del aire con alerta local

## Descripción del Proyecto
Este dispositivo basado en el microcontrolador ESP32 y programado en MicroPython monitorea de forma continua la presencia de humo, temperatura y humedad en espacios de estudio y zonas de común tránsito. Su objetivo es evitar las molestias y la falta de concentración causadas por alteraciones invisibles en el aire, así como evitar riesgos para la salud respiratoria.

Los datos recolectados se envían en tiempo real a la plataforma ThingSpeak para su visualización remota en la nube.

## Alertas Locales y Componentes
El sistema procesa los datos de un sensor de calidad del aire MQ-135 y un sensor de temperatura/humedad DHT22, mostrando las lecturas numéricas fijas en una pantalla OLED y activando tres estados de alerta física:

* **Estado Normal:** LED RGB Verde | Condiciones óptimas y aire limpio.
* **Estado Advertencia:** LED RGB Amarillo | Variación leve en el ambiente.
* **Estado Crítico:** LED RGB Rojo + Buzzer (Alarma Sonora) | Niveles de humo críticos detectados.
