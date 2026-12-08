---
tipo: lista-de-lectura
actualizado: 2026-11-28
tags:
  - libros
  - desarrollo-profesional
---

# Lista de lectura: Ingeniería Civil Informática

Versión en Google Docs: [Lista de lectura – Ingeniería Civil Informática](https://docs.google.com/document/d/1c0uMZf_I9SYLPc-nkDvom0M1yAZecJ7l_lhHM0Zy4do)

Lista armada para explorar especialidades antes de elegir una (ciberseguridad, datos, IA, IoT e Industria 4.0). Los libros marcados con [En tu Drive] ya están en tu carpeta BOOKS (o en ComputersNetworksBooks) y el título enlaza al archivo. No hace falta leerlos completos ni en orden estricto: los de referencia se consultan por capítulos.

## 1. Lectura esencial transversal

Lo que todo Ingeniero Civil Informático debería dominar, sin importar la especialidad.

1. [**Discrete Mathematics with Applications**](https://drive.google.com/file/d/1yA33T_1GK5LDp_Q2o6keDaCR8O3afyne/view) — Susanna S. Epp *[En tu Drive]*. La base lógica de todo: demostraciones, conjuntos, grafos, combinatoria. Sin esto, algoritmos y criptografía se vuelven cuesta arriba.
2. **Introduction to Algorithms (CLRS)** — Cormen, Leiserson, Rivest y Stein. La referencia de algoritmos y estructuras de datos. No se lee de corrido: se consulta por capítulos. Si buscas algo más práctico, alterna con The Algorithm Design Manual (Steven Skiena).
3. **Code: The Hidden Language of Computer Hardware and Software** — Charles Petzold. Explica desde un interruptor hasta un computador completo, de forma amena. Da intuición sobre qué pasa debajo del código.
4. **Computer Systems: A Programmer's Perspective** — Randal Bryant y David O'Hallaron. Cómo se ve tu programa para el hardware: memoria, caché, ensamblador, enlazado. Clave para rendimiento y para seguridad de bajo nivel.
5. **Operating Systems: Three Easy Pieces** — Remzi y Andrea Arpaci-Dusseau. Procesos, concurrencia y sistemas de archivos, explicados con claridad. Gratis en la web de los autores.
6. [**Computer Networking: A Top-Down Approach**](https://drive.google.com/file/d/1tRDDquT07c3QpaNxpe6F7jJMP8Sh4Ivr/view) — James Kurose y Keith Ross *[En tu Drive]*. El estándar para entender redes, de aplicaciones a enlace. Imprescindible para cualquier especialidad.
7. **Database System Concepts** — Silberschatz, Korth y Sudarshan. Modelo relacional, SQL, transacciones e índices. Las bases de datos están en todos los trabajos.
8. [**Introduction to the Theory of Computation**](https://drive.google.com/file/d/1DCkZZseqDKOzKWXyJHTZBZkNAvZQqdmc/view) — Michael Sipser *[En tu Drive]*. Autómatas, computabilidad y complejidad. Te enseña qué se puede (y qué no) resolver con un computador.
9. **The Pragmatic Programmer** — David Thomas y Andrew Hunt. Hábitos de un buen profesional de software: automatizar, no repetirse, hacerse cargo del código.
10. **Version Control with Git** — Jon Loeliger y Matthew McCullough. Cómo funciona Git por dentro: ramas complejas, conflictos, historial. Es tu herramienta de todos los días, en cualquier especialidad. Ficha: [[Version Control with Git]].
11. **A Philosophy of Software Design** — John Ousterhout. Corto y muy práctico: cómo diseñar módulos simples y reducir la complejidad.
12. **The Mythical Man-Month** — Frederick Brooks. Clásico de gestión de proyectos de software. Explica por qué sumar gente a un proyecto atrasado lo atrasa más.
13. [**Designing Data-Intensive Applications**](https://drive.google.com/file/d/1cQdrNN3tAjHiBSdRFqm7lX8r0tCA3-dJ/view) — Martin Kleppmann *[En tu Drive]*. Cómo funcionan los sistemas modernos que almacenan y mueven datos: replicación, particionado, consistencia. Puente entre lo teórico y la industria.

**Complemento:**

- [**Parallel Programming (PDF en tu carpeta)**](https://drive.google.com/file/d/1SiEt9mGElTNqQXT03ic2xeqyWp_0dzKC/view) *[En tu Drive]*. Complemento útil cuando veas concurrencia y cómputo de alto rendimiento.

## 2. Rutas por especialidad

Cada ruta va de lo más fundamental (ciencias base) a lo más especializado. El orden de la lista es el orden sugerido de lectura.

### Ciberseguridad

De las redes y el bajo nivel hasta la defensa, el ataque y el riesgo.

1. **Matemáticas discretas y redes (ver sección 1)** — Epp; Kurose y Ross. Punto de partida: lógica, aritmética modular y cómo viaja la información por la red.
2. [**Computer Networks: A Systems Approach**](https://drive.google.com/file/d/1CIJIwgpfcf55c_Ej7jdI2aY6sncMQmhG/view) — Larry Peterson y Bruce Davie *[En tu Drive]*. Profundiza en redes y telecomunicaciones desde la perspectiva de diseño de sistemas. Versión abierta en systemsapproach.org.
3. **TCP/IP Illustrated, Vol. 1** — W. Richard Stevens. Los protocolos a nivel de paquete. Es lo que vas a ver en Wireshark y en un SOC.
4. **How Linux Works** — Brian Ward. Cómo funciona Linux por dentro: arranque, procesos, red, permisos. La mayoría de las herramientas de seguridad viven en Linux.
5. **Linux Pocket Guide** — Daniel J. Barrett. Referencia rápida de comandos para tener a mano en la terminal. Complementa a Ward: él explica cómo funciona, este te dice cómo usarlo. Ficha: [[Linux Pocket Guide]].
6. **Network Security Assessment** — Chris McNab. Auditoría de redes como la hace un profesional: descubrimiento, enumeración y evaluación de vulnerabilidades. Es la versión profesional de lo que hiciste en CYSE con Nmap y WhatWeb. Ficha: [[Network Security Assessment]].
7. **Hacking: The Art of Exploitation** — Jon Erickson. C, memoria y ensamblador aplicados a la explotación. Practica antes C con los ejercicios de tu carpeta.
8. **Serious Cryptography** — Jean-Philippe Aumasson. Criptografía moderna explicada para ingenieros, sin perder rigor. Si quieres la matemática a fondo: Understanding Cryptography (Paar y Pelzl).
9. **Security Engineering** — Ross Anderson. La visión completa de la seguridad: personas, protocolos, economía y sistemas. Disponible gratis en la web del autor.
10. **The Practice of Network Security Monitoring** — Richard Bejtlich. Defensa (blue team): detectar y responder incidentes. Lo que hacen los practicantes en bancos y SOC.
11. **Zero Trust Networks** — Evan Gilman y Doug Barth. Arquitectura de seguridad moderna: no confiar por defecto en nada, ni dentro ni fuera de la red. Muy pedido en banca. Ficha: [[Zero Trust Networks]].
12. **Real-World Bug Hunting** — Peter Yaworski. Ataque web con casos reales de bug bounty. Complementa con los estándares OWASP de tu carpeta (MASVS y Top 10 para aplicaciones agénticas).
13. **How to Measure Anything in Cybersecurity Risk** — Douglas Hubbard y Richard Seiersen. Riesgo tecnológico cuantitativo: el enfoque que buscan banca y retail en gestión de riesgo.

**Material de apoyo en tu carpeta:**

- [**OWASP MASVS**](https://drive.google.com/file/d/1akDciRfdHe68BgcrD7JLYQaQaUuB0vEA/view) *[En tu Drive]*. Estándar de seguridad de apps móviles.
- [**OWASP Top 10 for Agentic Applications 2026**](https://drive.google.com/file/d/1FYbPjG3Y5B-L3fW44mc8xoh4dOpfNY1K/view) *[En tu Drive]*. Riesgos de seguridad en aplicaciones con agentes de IA (cruza ciberseguridad con IA).
- [**Ejercicios resueltos de programación en C (Editorial UCA)**](https://drive.google.com/file/d/1pyGZSdqWfEXnVeKl83LSVLiGIrE04RCK/view) *[En tu Drive]*. Práctica de C antes de Erickson.

### Datos

De la estadística y el álgebra hasta la ingeniería de datos en producción.

1. **Probabilidad y estadística para ingeniería y ciencias** — Walpole, Myers, Myers y Ye. La base estadística. Probablemente ya lo usaste en la U: vale la pena repasarlo con otros ojos.
2. **Practical Linear Algebra for Data Science** — Mike X Cohen. Álgebra lineal con Python, enfocada en lo que se usa en datos y ML.
3. **SQL for Data Analysis** — Cathy Tanimura. SQL aplicado a análisis real: series de tiempo, cohortes, limpieza de datos.
4. [**Python for Data Analysis**](https://drive.google.com/file/d/1mKv8JFGq9BybeqpIftpDd2swGUWzUbcz/view) — Wes McKinney *[En tu Drive]*. pandas, NumPy y Jupyter, escrito por el creador de pandas. La 3ª edición está abierta en la web del autor.
5. **Fluent Python** — Luciano Ramalho. Pasar de usar Python a dominarlo: modelo de datos, iteradores, concurrencia, tipado. Sirve igual para datos, IA y ciberseguridad. Ficha: [[Fluent Python]].
6. **Practical Statistics for Data Scientists** — Peter Bruce, Andrew Bruce y Peter Gedeck. La estadística que realmente se usa en análisis, con ejemplos en Python y R.
7. **Storytelling with Data** — Cole Nussbaumer Knaflic. Cómo comunicar con gráficos. El análisis vale poco si no se entiende.
8. **The Data Warehouse Toolkit** — Ralph Kimball y Margy Ross. Modelado dimensional: cómo se organizan los datos para analítica en empresas.
9. **Fundamentals of Data Engineering** — Joe Reis y Matt Housley. El ciclo completo de ingeniería de datos: ingesta, almacenamiento, orquestación, calidad.
10. [**Designing Data-Intensive Applications (ver sección 1)**](https://drive.google.com/file/d/1cQdrNN3tAjHiBSdRFqm7lX8r0tCA3-dJ/view) — Martin Kleppmann *[En tu Drive]*. El nivel más alto: arquitectura de sistemas de datos a escala.

### Inteligencia Artificial y Machine Learning

De la matemática del aprendizaje hasta modelos en producción y LLMs.

1. **Mathematics for Machine Learning** — Deisenroth, Faisal y Ong. Álgebra lineal, cálculo y probabilidad orientados a ML. PDF gratis en la web del libro.
2. [**A Few Useful Things to Know About Machine Learning (paper)**](https://drive.google.com/file/d/1rMo7zYyOzQ49aQ9n98YdE538P0AQd_5C/view) — Pedro Domingos *[En tu Drive]*. Artículo corto con las lecciones prácticas más importantes de ML. Léelo temprano.
3. [**The Discipline of Machine Learning (paper)**](https://drive.google.com/file/d/1rOp9oEWzDGurRWMZTOb-oz-lsY6G5lE_/view) — Tom M. Mitchell *[En tu Drive]*. Qué es ML como disciplina y qué preguntas busca responder. Muy breve.
4. [**Inteligencia Artificial: Un Enfoque Moderno**](https://drive.google.com/file/d/1ZjPtoYCsKxpAt5qLZuNqhGks5kKcLtGo/view) — Stuart Russell y Peter Norvig *[En tu Drive]*. El panorama completo de la IA: búsqueda, lógica, probabilidad, aprendizaje. Úsalo como referencia.
5. **An Introduction to Statistical Learning (edición Python)** — James, Witten, Hastie, Tibshirani y Taylor. La mejor entrada a ML clásico con base estadística. Gratis en statlearning.com.
6. **Hands-On Machine Learning** — Aurélien Géron. ML práctico de punta a punta con scikit-learn y deep learning. Busca la edición más reciente. Ficha: [[Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow]].
7. **Dive into Deep Learning** — Zhang, Lipton, Li y Smola. Deep learning interactivo, con código ejecutable. Gratis en d2l.ai. Como alternativa más teórica: Deep Learning (Goodfellow, Bengio y Courville).
8. **Designing Machine Learning Systems** — Chip Huyen. Llevar modelos a producción: datos, despliegue, monitoreo (MLOps).
9. **AI Engineering** — Chip Huyen. Construir aplicaciones sobre modelos de lenguaje (LLMs): evaluación, RAG, agentes.

**Material de apoyo en tu carpeta:**

- [**Deep Learning for Dummies**](https://drive.google.com/file/d/17343KcFqQ21he-8otqUfJkm7_9uSes45/view) *[En tu Drive]*. Introducción ligera si quieres una primera vista antes de Géron.

### IoT e Industria 4.0

De la electrónica y el control hasta la seguridad industrial (OT).

1. **Practical Electronics for Inventors** — Paul Scherz y Simon Monk. Electrónica desde cero, muy práctica: componentes, circuitos, sensores.
2. **Digital Design and Computer Architecture** — David Harris y Sarah Harris. De compuertas lógicas a un procesador. Une electrónica con computación.
3. **Making Embedded Systems** — Elecia White. Diseño de software para microcontroladores: lo que necesitas para ESP32 o Arduino en serio.
4. **Feedback Systems** — Karl Åström y Richard Murray. Teoría de control, base de la automatización industrial. Gratis en la web de los autores.
5. **IoT Fundamentals** — David Hanes y otros (Cisco Press). Redes y protocolos IoT (MQTT, CoAP, LoRaWAN) y casos de uso industriales.
6. **Industry 4.0: The Industrial Internet of Things** — Alasdair Gilchrist. Qué es Industria 4.0 en la práctica: IIoT, arquitecturas y adopción en plantas.
7. **Industrial Network Security** — Eric Knapp y Joel Langill. Seguridad de sistemas de control industrial (SCADA, ICS). Cruce entre IoT y ciberseguridad, perfil escaso y bien pagado.

## 3. Crecimiento profesional y complemento a la malla

No son libros técnicos de la carrera, pero te ayudan a crecer como profesional o completan áreas que la malla toca poco.

### Carrera e inserción laboral

- **The Software Engineer's Guidebook** — Gergely Orosz. Cómo funcionan las empresas tech por dentro y cómo crecer de junior a senior.
- **Fundamentals of Software Engineering** — Nathaniel Schutta y Dan Vega. El paso de programador a ingeniero profesional. Ideal antes de tu práctica.
- **So Good They Can't Ignore You (Hazlo tan bien que no puedan ignorarte)** — Cal Newport. La pasión llega después de volverte bueno en algo. Útil mientras eliges especialidad.
- **The Phoenix Project** — Gene Kim, Kevin Behr y George Spafford. Novela sobre TI y DevOps en una empresa en crisis. Se lee rápido y enseña mucho de operaciones.

### Productividad y aprendizaje

- **Deep Work (Céntrate)** — Cal Newport. Concentración profunda para estudiar y rendir en un mundo lleno de distracciones.
- **Atomic Habits (Hábitos atómicos)** — James Clear. Cómo construir hábitos pequeños y sostenidos, por ejemplo, leer y estudiar a diario.
- [**The Generative AI Learning Penalty (paper en tu carpeta)**](https://drive.google.com/file/d/1YXwD-v2qXq6La6TakW_fxFnzWYetYbWX/view) *[En tu Drive]*. Sobre cómo la IA generativa puede afectar el aprendizaje. Buena reflexión sobre cómo estudiar usando IA.

### Comunicación, negociación y personas

- **Cómo ganar amigos e influir sobre las personas** — Dale Carnegie. Clásico de relaciones interpersonales. Sigue vigente para trabajar en equipo.
- **Crucial Conversations (Conversaciones cruciales)** — Patterson, Grenny, McMillan y Switzler. Cómo hablar cuando hay mucho en juego y opiniones distintas.
- **Never Split the Difference (Rompe la barrera del no)** — Chris Voss. Negociación práctica. Te sirve directo al negociar tu primer sueldo.
- **On Writing Well** — William Zinsser. Escribir claro y sin relleno. Mejora tus informes de la U y del trabajo.

### Complementos a la malla (economía, gestión, ética)

- **The Psychology of Money (La psicología del dinero)** — Morgan Housel. Finanzas personales y comportamiento. Útil si tu motivación es el retorno económico: ganar bien y administrarlo bien.
- **Thinking, Fast and Slow (Pensar rápido, pensar despacio)** — Daniel Kahneman. Sesgos en la toma de decisiones. Complementa evaluación de proyectos y gestión de riesgo.
- **The Goal (La meta)** — Eliyahu Goldratt. Novela sobre operaciones y cuellos de botella. Base de gestión industrial, conecta con Industria 4.0.
- **Weapons of Math Destruction (Armas de destrucción matemática)** — Cathy O'Neil. Ética de los algoritmos y los datos. Complementa Ética Profesional.
- **Algorithms to Live By** — Brian Christian y Tom Griffiths. Ideas de ciencia de la computación aplicadas a decisiones cotidianas. Ameno.

### Para inspirarte (narrativa)

- **The Cuckoo's Egg** — Cliff Stoll. La historia real de la caza de un hacker en los 80.
- **Sandworm** — Andy Greenberg. Ciberataques estatales contra infraestructura crítica.
- [**Ciberguerra (PDF en tu carpeta)**](https://drive.google.com/file/d/10_2tZCET93dJffdLvJg49fZw2vAcAxtY/view) *[En tu Drive]*. Impactos y desafíos de la guerra en el ciberespacio.
- [**1984**](https://drive.google.com/file/d/1Hu1cTLq33JXHNsGpKuuXyxJ9D5D25nwJ/view) — George Orwell *[En tu Drive]*. La novela clásica sobre vigilancia. Lectura de contexto si te interesa la privacidad. Ficha: [[1984]].

## Si empiezas hoy

1. Python for Data Analysis (McKinney): sirve para datos, IA y ciberseguridad.
2. Computer Networking: A Top-Down Approach (Kurose y Ross): base de ciberseguridad e IoT.
3. The Software Engineer's Guidebook (Orosz): antes de tu práctica.
4. El paper de Domingos: una tarde, y entiendes de qué se trata ML.
5. Deep Work o Atomic Habits: para sostener el ritmo de lectura.

*Actualizado: 28 de noviembre de 2026 (se sumaron los libros de tu lista de Obsidian).*

← [[Inicio]] · [[Cursos y Autoaprendizaje]]
