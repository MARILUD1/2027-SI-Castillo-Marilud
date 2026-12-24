# 2027-SI-Castillo-Marilud — Seguridad Informática (UEA-L-UFPTI-015)

> **Estado actual del proyecto:**  
> - **Fase:** **Entrega 01 completada (Secciones 1, 2 y 3)**.  
> - **Organización / Caso de estudio:** **Minera Aurífera Los Andes S.A.C.** (empresa ficticia del sector minero en Zamora Chinchipe, Ecuador; ~800 usuarios).  
> - **Acceso directo:** [`entregas/entrega-01-fundamentos-y-riesgos/`](entregas/entrega-01-fundamentos-y-riesgos/README.md) (incluye informe UEA en Word/PDF, diapositivas, guion, evidencias y enlace al video).

---

## 1. Ficha General de la Práctica

| Campo | Detalle |
| :--- | :--- |
| **Institución** | Universidad Estatal Amazónica (UEA) — Ingeniería en Telecomunicaciones e Informática |
| **Asignatura** | Seguridad Informática (`UEA-L-UFPTI-015`) |
| **Unidad de Organización Curricular / Campo** | Profesional / Profesional |
| **N.° de Práctica** | 1 (`Guía de Prácticas #01`) |
| **Unidad de referencia** | Unidad N.° 4 — Seguridad en Redes LAN e Inalámbricas (integra las 4 unidades del semestre) |
| **Tipo de práctica** | Prácticas experimentales de escritorio |
| **Duración estimada** | 32 horas (Semanas 1 a 15; entrega final en Semana 16 vía Moodle UEA) |
| **Modalidad** | Individual o grupal (máximo 3 personas) |
| **Título de la práctica** | *Diseño, análisis y evaluación de un esquema integral de seguridad informática para sistemas web, bases de datos y redes LAN e inalámbricas en un entorno organizacional controlado.* |
| **Documento base** | [`guia/Guia_Practicas_01_Seguridad_Informatica.pdf`](guia/Guia_Practicas_01_Seguridad_Informatica.pdf) |
| **Guía metodológica** | [`guia/INSTRUCCIONES_BASE_ESTUDIANTES.md`](guia/INSTRUCCIONES_BASE_ESTUDIANTES.md) |

---

## 2. Objetivo y Restricciones Éticas / Legales

### Objetivo
Desarrollar un esquema integral de seguridad informática para un entorno organizacional controlado, integrando fundamentos, estándares, gestión de riesgos, seguridad en sistemas web, seguridad en bases de datos, diseño de redes LAN e inalámbricas y análisis de tráfico/monitoreo mediante simuladores, laboratorios virtuales y herramientas digitales.

### Principios Éticos y Legales Obligatorios
- Todo trabajo debe realizarse estrictamente bajo **principios éticos, académicos y legales**.
- **Prohibido** realizar pruebas, escaneos, accesos o intervenciones sobre sistemas reales o infraestructuras externas que **no cuenten con autorización expresa**.
- Las pruebas prácticas deben limitarse exclusivamente a **entornos controlados, propios, simulados o laboratorios académicos autorizados** (ej. OWASP Juice Shop, DVWA, WebGoat, Cisco Packet Tracer, GNS3, EVE-NG, bases de datos locales).

---

## 3. Estructura del Informe Final (Formato UEA)

El informe final de prácticas deberá respetar las secciones oficiales de la UEA:
1. **Introducción:** Fundamentación teórica, antecedentes y justificación del tema, con citas bibliográficas de **no más de 5 años de publicación**.
2. **Desarrollo:** Escenarios en los que se desarrollaron las actividades (escritorio, espacios abiertos, instalaciones), ubicación, características y explicación detallada de los procedimientos ejecutados.
3. **Resultados:** Hallazgos y productos obtenidos a partir de la investigación, indagación o aplicación en función de las actividades de la guía.
4. **Conclusiones:** Síntesis clara, concisa y precisa de los logros más relevantes respecto al objetivo de la práctica.
5. **Bibliografía:** Referencias en **Norma APA 7.ª Edición** (máximo 5 años de antigüedad, salvo excepciones justificadas).
6. **Anexos:** Diagramas, capturas de pantalla, matrices de riesgo, tablas de controles, evidencias de simuladores y herramientas de análisis, y el **enlace al video/exposición virtual (10 a 15 minutos)** con permisos de acceso habilitados.

---

## 4. Checklist de las 9 Secciones de la Guía

- [x] **1. Caracterización del entorno organizacional y activos de información**
  - [x] `1.1` Seleccionar entorno organizacional ficticio o realista.
  - [x] `1.2` Describir contexto general (nombre, actividad, usuarios, áreas, servicios, sistemas, conectividad, necesidades de protección).
  - [x] `1.3` Identificar principales activos de información (equipos, servidores, BD, apps web, autenticación, información sensible, redes LAN/Wi-Fi, móviles, nube).
  - [x] `1.4` Clasificar activos por importancia según criterios CID (Confidencialidad, Integridad, Disponibilidad).
  - [x] `1.5` Elaborar diagrama general del entorno tecnológico (usuarios, áreas, LAN, Wi-Fi, servidores, BD, app web, internet, elementos de seguridad).
- [x] **2. Análisis de fundamentos, modelos y estándares de seguridad informática**
  - [x] `2.1` Describir conceptos básicos aplicados al escenario (Confidencialidad, Integridad, Disponibilidad, Autenticación, Autorización, Trazabilidad, No repudio, Continuidad).
  - [x] `2.2` Relacionar el escenario con estándares y marcos (ISO/IEC 27001, ISO/IEC 27002, Marco NIST, buenas prácticas de riesgos, políticas internas).
  - [x] `2.3` Identificar medidas de seguridad física y lógica aplicables.
  - [x] `2.4` Elaborar tabla: Activo ↔ Amenaza ↔ Vulnerabilidad ↔ Impacto ↔ Control recomendado.
- [x] **3. Gestión del riesgo, amenazas y vulnerabilidades**
  - [x] `3.1` Identificar amenazas internas y externas (malware, phishing, accesos no autorizados, fuga de datos, credenciales, ingeniería social, errores humanos, fallas de config, ataques web/BD, interceptación inalámbrica).
  - [x] `3.2` Caracterizar perfiles de posibles atacantes (interno negligente, interno malintencionado, atacante externo, ciberdelincuente, bot, competidor desleal, oportunista).
  - [x] `3.3` Elaborar matriz básica de riesgos (activo, amenaza, vulnerabilidad, probabilidad, impacto, nivel de riesgo, tratamiento).
  - [x] `3.4` Priorizar riesgos (atención inmediata vs. controles preventivos, correctivos o de monitoreo).
- [x] **4. Seguridad para sistemas web**
  - [x] `4.1` Definir escenario de aplicación web organizacional.
  - [x] `4.2` Describir arquitectura web propuesta (cliente, servidor web, servidor de apps, BD, autenticación, sesiones, API, HTTPS, roles).
  - [x] `4.3` Identificar superficie de ataque (login, registro, panel admin, parámetros URL, subida de archivos, API, cookies, sesiones, conexión BD).
  - [x] `4.4` Analizar vulnerabilidades críticas OWASP (inyección, autenticación, control de acceso roto, exposición de datos, config insegura, XSS, componentes vulnerables, registro/monitoreo).
  - [x] `4.5` Utilizar laboratorio controlado (OWASP Juice Shop, DVWA, WebGoat o equivalente).
  - [x] `4.6` Aplicar revisión básica de seguridad con OWASP ZAP, Burp Suite Community, DevTools o checklists manuales (con capturas y explicación).
  - [x] `4.7` Proponer controles de desarrollo seguro.
- [x] **5. Seguridad en bases de datos**
  - [x] `5.1` Definir base de datos relacionada al escenario organizacional.
  - [x] `5.2` Identificar activos, amenazas y riesgos asociados a la BD.
  - [x] `5.3` Diseñar esquema básico de control de acceso (roles, privilegios, mínimo privilegio).
  - [x] `5.4` Implementar o describir controles básicos en MySQL/PostgreSQL/MariaDB/SQLite/phpMyAdmin (usuarios, privilegios, revocación, contraseñas, backups, restauración, auditoría).
  - [x] `5.5` Analizar preventivamente el riesgo de Inyección SQL (concepto y mitigaciones).
  - [x] `5.6` Proponer controles avanzados (cifrado, integridad, auditoría, monitoreo, respaldo, recuperación, hardening, separación dev/prod).
- [x] **6. Seguridad en redes LAN e inalámbricas**
  - [x] `6.1` Diseñar o simular red LAN básica en Packet Tracer, GNS3, EVE-NG, Draw.io o equivalente.
  - [x] `6.2` Incluir en topología: router, switch, equipos finales, servidor, AP inalámbrico, segmentos, VLAN, firewall/filtrado, internet simulada.
  - [x] `6.3` Identificar amenazas y problemáticas en redes LAN.
  - [x] `6.4` Proponer o aplicar controles en la red LAN (VLAN, ACL, contraseñas, desactivación de servicios, port security, monitoreo, logs, hardening).
  - [x] `6.5` Diseñar/analizar red inalámbrica segura (SSID, autenticación, WPA2/WPA3, contraseña robusta, red invitados, ubicación AP, cobertura, firmware).
  - [x] `6.6` Comparar configuraciones inalámbricas inseguras vs. seguras (redes abiertas, cifrado débil, claves compartidas, WPS, falta de segmentación).
- [x] **7. Análisis de tráfico, monitoreo y evidencias técnicas**
  - [x] `7.1` Utilizar Wireshark, simuladores o registros de sistema en entorno propio/simulado.
  - [x] `7.2` Capturar/analizar tráfico básico (ARP, ICMP, DNS, HTTP, HTTPS/TLS, DHCP, autenticación, pruebas de simulador).
  - [x] `7.3` Interpretar resultados (IP origen/destino, protocolo, tipo de paquete, puerto, riesgo, recomendación).
  - [x] `7.4` Complementar cuando sea posible con monitoreo/logs (Wazuh, OS, servidor web, BD).
  - [x] `7.5` Presentar capturas claras y explicación técnica.
- [x] **8. Propuesta integral de seguridad informática**
  - [x] `8.1` Integrar resultados previos en una propuesta integral.
  - [x] `8.2` Incluir los 13 componentes obligatorios (escenario, activos, matriz de riesgos, controles físicos/lógicos/web/BD/LAN/Wi-Fi, políticas, monitoreo, respaldo/recuperación, plan básico de respuesta ante incidentes).
  - [x] `8.3` Elaborar diagrama final de la solución de seguridad con controles incorporados.
  - [x] `8.4` Justificar contribución a CID + Trazabilidad + Continuidad.
- [x] **9. Presentación final del proyecto**
  - [x] `9.1` Redactar informe final en formato UEA.
  - [x] `9.2` Preparar video o exposición virtual de 10 a 15 minutos con los 9 puntos requeridos.
  - [x] `9.3` Incluir todos los anexos y enlace del video con permisos habilitados.

---

## 5. Herramientas Recomendadas

- **Diagramación y Presentación:** Draw.io, Lucidchart, Visio, PowerPoint, Canva.
- **Simulación de Redes:** Cisco Packet Tracer, GNS3, EVE-NG.
- **Seguridad Web y Auditoría:** OWASP ZAP, Burp Suite Community, OWASP Juice Shop, DVWA, WebGoat, herramientas de desarrollador del navegador.
- **Bases de Datos:** MySQL, PostgreSQL, MariaDB, SQLite, phpMyAdmin.
- **Análisis de Tráfico y Monitoreo:** Wireshark, Wazuh, Kali Linux (solo en entornos controlados/autorizados).

---

## 6. Hoja de Ruta Incremental (4 Entregas Parciales)

Para desarrollar el proyecto progresivamente durante las Semanas 1–16, el repositorio se organiza en **4 entregas parciales e incrementales** dentro de [`entregas/`](entregas/README.md):

| Entrega | Enfoque | Secciones cubiertas | Carpeta |
| :--- | :--- | :--- | :--- |
| **Entrega 01** | Fundamentos, activos y gestión de riesgos | Secciones 1, 2 y 3 | [`entregas/entrega-01-fundamentos-y-riesgos/`](entregas/entrega-01-fundamentos-y-riesgos/README.md) |
| **Entrega 02** | Seguridad en sistemas web (acumulado + web) | Acumulado + Sección 4 | [`entregas/entrega-02-seguridad-web/`](entregas/entrega-02-seguridad-web/README.md) |
| **Entrega 03** | Seguridad en bases de datos (acumulado + BD) | Acumulado + Sección 5 | [`entregas/entrega-03-seguridad-bases-datos/`](entregas/entrega-03-seguridad-bases-datos/README.md) |
| **Entrega 04** | Redes LAN/Wi-Fi, monitoreo y cierre integral | Acumulado + Secciones 6, 7, 8 y 9 | [`entregas/entrega-04-redes-y-propuesta-final/`](entregas/entrega-04-redes-y-propuesta-final/README.md) |

Cada entrega cuenta con subcarpetas estándar (`documento/`, `presentacion/`, `guion-video/`, `evidencias/`).

---

## 7. Memoria Persistente (`Graphify`)

Este repositorio utiliza **Graphify** (`graphify-out/` y reglas en `.agents/`) como grafo de conocimiento local para mantener contexto persistente entre sesiones de trabajo en Antigravity.

---

## 8. Próximo Paso

Continuar con la **Entrega 02 (Seguridad en sistemas web — Sección 4)** según el cronograma de la asignatura.
