---
tipo: plan
actualizado: 2026-12-08
tags:
  - desarrollo-profesional
  - ciberseguridad
  - cloud
---

# 🧭 Plan de Desarrollo Profesional

> [!abstract] Meta
> Especializarme en **ciberseguridad**, entrando al mundo laboral por **cloud**, y probar ciencia de datos, IA e IoT **dentro de los mismos proyectos**, sin abrir carreras paralelas.

Plan del año con etapas, lecturas y rutina: [[Plan 2027]]

Versión completa: [Google Doc del plan](https://docs.google.com/document/d/1RwXkOSLNB9jE9H6sjY7opuUFeTIYX0wOKSr9GcPlylc/edit) · Contexto del mercado: [[Carrera y Mercado Laboral TI 2026-2028]] y [[Mercado Laboral y Prácticas 2027]]

## Dirección
- **Puerta de entrada: Cloud Security / DevSecOps.** Junta lo que ya sé (desarrollo, Docker, CI/CD) con seguridad y nube. Desde ahí puedo moverme a SOC, seguridad cloud o riesgo tecnológico, y el CV no queda enfocado solo en ciberseguridad.
- **Una sola nube al principio: Azure.** Las ofertas chilenas revisadas (Sura, AFP Modelo, Coopeuch, Enaex) usan el ecosistema Microsoft. AWS queda como segunda nube más adelante.
- **A futuro:** evaluar un magíster fuera de la UdeC con la Beca de Magíster Nacional ANID.

## Lo que ya juega a favor
- Experiencia real de desarrollo en **Lind Engineering** (~9 meses entre práctica y part-time): arquitectura offline-first, integridad y disponibilidad de datos.
- Bases que se usan directo en cloud: Docker, GitHub Actions, tests, Linux, Python, SQL y NoSQL.
- Formación en seguridad: ISO 27001/27002 y NIST CSF (Seguridad Informática, 6,9); Google Cybersecurity Certificate en curso.
- Proyecto propio desplegado: [[Bot Cervecería Ayewün|bot de trazabilidad de barriles]].
- Habilidades blandas: a cargo del stand y de hasta 3 personas en Ayewün; ayudante de Python.

## Brechas por cerrar
| Brecha | Cómo se cierra |
|---|---|
| **Pruebas públicas** (sin GitHub ni sección Proyectos en el CV) — la más importante | [[Portafolio]] P1 a P9 + GitHub en el CV |
| **Cloud**: nada todavía | P3 a P6 + AZ-900 |
| **Ecosistema Microsoft y Power BI** (en casi todas las ofertas) | P2 + [[Cursos y Autoaprendizaje\|Power BI y Excel]] + SC-900 |
| **Certificaciones terminadas**: ninguna aún | [[Certificaciones]] |
| **Inglés intermedio** | Certificar con EF SET (gratis) |
| **Datos e IA** con poca práctica | P7, P8 y los minors |
| **Detalles del CV** | Agregar Docker, GitHub Actions, gRPC, tests, usuario de GitHub y cifras en la experiencia |

## Etapas
### Etapa 1: antes de enero 2027
- [[P1 - Homelab SOC con Wazuh]] ⭐
- [[P2 - Matriz de Riesgos ISO 27001 y NIST CSF]] ⭐

> [!warning] Si no alcanzan los dos, mejor uno terminado y bien documentado que dos a medias.

### Etapa 2: cloud (enero a abril 2027)
- [[P3 - Portafolio Web en Azure]]
- [[P4 - Bot de Barriles en la Nube]]
- [[P5 - Pipeline DevSecOps]]
- [[P6 - Seguridad Cloud con Logs en Wazuh]]

### Etapa 3: datos, IA e IoT (durante 2027, al ritmo de los minors)
- [[P7 - Análisis de Alertas y Detección de Anomalías]]
- [[P8 - Asistente Local de Alertas con IA]]
- [[P9 - Sensor IoT de la Cervecería]]

## Mis equipos y su rol
| Equipo | Sistema | Rol |
|---|---|---|
| Laptop A: Lenovo V310 (i3, 8 GB, HDD) | Ubuntu Server | Servidor Wazuh (SIEM). Conviene cambiar el HDD por un SSD SATA. |
| Laptop B | CachyOS | Equipo Linux monitoreado y gateway IoT (broker MQTT). Para servicios 24/7, Debian o Ubuntu dan menos sorpresas. |
| Torre (Ryzen 5 8600G, 32 GB) | CachyOS | Laboratorio principal: VMs con KVM (Windows víctima con Sysmon, Kali), Docker, Terraform, Python, Ollama. |
| Torre | Windows (dual boot) | Power BI Desktop y práctica de Windows / Microsoft 365. |

## Cómo presentar cada proyecto
- **GitHub:** README con objetivo, diagrama, capturas, resultados medibles y qué aprendí.
- **CV:** sección "Proyectos", una línea por proyecto con herramientas y resultado.
- **LinkedIn:** un post por proyecto, con imagen y explicación breve.

## Pendientes del plan
- [ ] Confirmar especificaciones de la Laptop B; evaluar SSD para la Laptop A
- [ ] Agregar Docker, GitHub Actions, gRPC, tests y usuario de GitHub al CV
- [ ] Agregar cifras concretas a la experiencia en Lind Engineering
