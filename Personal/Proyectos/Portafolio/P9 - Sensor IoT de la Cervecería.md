---
tipo: proyecto
codigo: P9
etapa: 3
estado: idea
prioridad: baja
inicio:
repo:
tags:
  - portafolio
  - iot
  - industria-4-0
---

# P9 · Sensor IoT de la Cervecería, Monitoreado y Protegido

> [!abstract] Objetivo
> Sensor de temperatura con ESP32 que avisa por Telegram si sale de rango; primero sin protección (mostrando el ataque) y después asegurado. Demuestra IoT, Industria 4.0, datos y seguridad con una historia real (Ayewün).

← [[Portafolio]] · Relacionado: [[Bot Cervecería Ayewün]]

## Arquitectura
ESP32 + sensor → MQTT (Mosquitto en la Laptop B) → InfluxDB y Grafana → alerta por Telegram con mi bot.

## Seguridad
1. **Sin protección:** demostrar que desde Kali, en mi propia red, se pueden leer e inyectar mensajes.
2. **Protegido:** TLS, usuarios y permisos por tema; logs del broker en Wazuh.

## Entregables
- [ ] Prototipo funcionando con dashboard en Grafana
- [ ] Demo del ataque y de la versión protegida
- [ ] README y línea para el CV

## Próximos pasos
- [ ] Comprar ESP32 y sensor de temperatura

## Decisiones
- 

## Bitácora
- 
