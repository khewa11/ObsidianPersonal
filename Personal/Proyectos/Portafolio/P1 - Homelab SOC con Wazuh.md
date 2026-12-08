---
tipo: proyecto
codigo: P1
etapa: 1
estado: en-curso
prioridad: alta
inicio: 2026-12
repo:
tags:
  - portafolio
  - ciberseguridad
  - soc
---

# P1 · Homelab SOC con Wazuh ⭐

> [!abstract] Objetivo
> Montar un SOC casero con Wazuh, simular ataques reales y documentar qué se detecta, qué no y cómo lo corregí. Demuestra el trabajo de un analista SOC.

**Para:** Banco de Chile, Accenture, KPMG · ← [[Portafolio]]

## Montaje
- **Laptop A** (Lenovo V310, Ubuntu Server): servidor Wazuh.
- **Agentes:** Laptop B (CachyOS) y una VM Windows con Sysmon en la torre.
- **Ataques simulados:** desde la torre con Kali o Atomic Red Team.

## Entregables
- [ ] README con diagrama de la arquitectura
- [ ] 5 a 10 técnicas de MITRE ATT&CK simuladas
- [ ] Tabla: técnica → ¿se detectó? → corrección (reglas propias de Wazuh o Sigma)
- [ ] Capturas del dashboard y de las alertas
- [ ] Línea para el CV y post de LinkedIn

## Próximos pasos
- [ ] Terminar la instalación de Ubuntu Server en la Laptop A
- [ ] Evaluar cambiar el HDD por un SSD SATA (el indexador de Wazuh es muy lento en disco mecánico)
- [ ] Instalar Wazuh
- [ ] Conectar el primer agente

## Decisiones
- 

## Bitácora
- 2026-12-08 · Instalando Ubuntu Server desde un pendrive en la Lenovo V310.

## Enlaces
- [[Network Security Assessment]] · [[Zero Trust Networks]]
