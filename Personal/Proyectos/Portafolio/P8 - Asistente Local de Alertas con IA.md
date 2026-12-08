---
tipo: proyecto
codigo: P8
etapa: 3
estado: idea
prioridad: baja
inicio:
repo:
tags:
  - portafolio
  - ia
  - seguridad-ia
---

# P8 · Asistente Local que Explica Alertas (IA)

> [!abstract] Objetivo
> Un asistente con un modelo local que recibe una alerta y propone técnica de MITRE ATT&CK, gravedad y pasos a seguir; luego atacarlo con *prompt injection* y documentar qué defensas funcionan. Sirve para el minor de IA.

← [[Portafolio]] · Usa las alertas de [[P1 - Homelab SOC con Wazuh|P1]]

## Alcance
- Ollama en la torre con un modelo cuantizado de 7 u 8 mil millones de parámetros (con 32 GB de RAM corre lento pero usable).
- RAG sobre MITRE ATT&CK.
- Comparar sus respuestas con mi análisis manual.
- **Seguridad de IA:** prompt injection, por ejemplo un log con instrucciones escondidas, y qué defensas funcionan.

## Entregables
- [ ] Asistente funcionando con ejemplos
- [ ] Comparación asistente vs. análisis manual
- [ ] Informe de pruebas de prompt injection
- [ ] README y línea para el CV

## Próximos pasos
- 

## Decisiones
- 

## Bitácora
- 

## Lecturas útiles
- OWASP Top 10 for Agentic Applications 2026 y AI Engineering (Chip Huyen) → [[lista-de-lectura-ici|Lista de lectura]]
