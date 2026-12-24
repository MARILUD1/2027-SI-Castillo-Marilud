# Evidencia 04 — Fundamentos, Estándares, Controles y Matriz de Riesgos (Secciones 2 y 3)

## 1. Aplicación de Conceptos Fundamentales de Seguridad (Sección 2.1)

| Principio / Concepto | Aplicación en Minera Aurífera Los Andes S.A.C. |
| :--- | :--- |
| **Confidencialidad** | Proteger nóminas (800 trabajadores), datos biométricos/salud (`ACT-10`), leyes de mineral, planos geológicos y contratos de oro (`ACT-11`) frente a accesos no autorizados o sniffing en la red de campamento. |
| **Integridad** | Garantizar que los registros de pesaje/bodega (`ACT-06`), asistencia (`ACT-02`), transacciones ERP (`ACT-05`) y comandos SCADA (`ACT-04`) no sean alterados por error humano, inyección SQL o manipulación interna. |
| **Disponibilidad** | Mantener operativos en todo turno los enlaces de **VoIP de emergencia (`ACT-14`)**, **CCTV (`ACT-04`)**, **SCADA** y conectividad entre Administrativa, Planta y Túnel de Extracción (`ACT-12`). |
| **Autenticación** | Sustituir claves compartidas (PSK) por autenticación individual robusta mediante directorio centralizado, **WPA2/WPA3-Enterprise (`802.1X/RADIUS`)** y **MFA** en correo y accesos administrativos (`ACT-09`). |
| **Autorización** | Aplicar el principio de **mínimo privilegio** por rol (Gerencia, Contabilidad, Bodega, Operador SCADA, Túnel) tanto en bases de datos (`ACT-05/06`) como en acceso entre VLANs mediante ACLs. |
| **Trazabilidad** | Registrar de forma centralizada e inmutable (`SIEM`/Syslog) quién accedió a la red, quién modificó inventarios de insumos/explosivos y qué eventos ocurrieron en routers, servidores y BD. |
| **No repudio** | Asegurar mediante cuentas nominales individuales, registros firmados/auditados y logs horarios sincronizados (NTP) que ningún usuario o administrador pueda negar acciones realizadas en ERP, Bodega o SCADA. |
| **Continuidad de servicios** | Garantizar la recuperación operativa ante fallas eléctricas, caída del enlace PtP o ransomware mediante respaldos **3-2-1 inmutables (`ACT-18`)**, equipos redundantes/IP67 en túnel y plan básico de contingencia. |

---

## 2. Relación con Modelos y Estándares de Seguridad (Sección 2.2)

| Marco / Estándar | Dominio / Función | Aplicación Directa al Caso Minero |
| :--- | :--- | :--- |
| **ISO/IEC 27001:2022** | SGSI, Cláusulas 6.1 (riesgos) y Anexo A | Estructura el ciclo de identificación de activos, matriz de riesgos `5×5`, declaración de aplicabilidad de controles y mejora continua para los 800 usuarios. |
| **ISO/IEC 27002:2022** | Controles Organizacionales, Personas, Físicos y Tecnológicos | Aterriza controles concretos: `5.15` Control de acceso, `7.1–7.4` Seguridad física en campamento/túnel, `8.7` Protección contra malware, `8.13` Respaldos, `8.20–8.22` Seguridad y segregación de redes (`VLANs`). |
| **NIST CSF 2.0** | *Govern, Identify, Protect, Detect, Respond, Recover* | Permite priorizar: **GV/ID** (inventario 18 activos + riesgos), **PR** (VLANs, 802.1X, MFA), **DE** (SIEM/logs en `Router_Minera` y servidores), **RS/RC** (respuesta a incidentes y backups 3-2-1). |
| **Buenas prácticas de gestión de riesgos** | ISO 31000 / Evaluación cuali-cuantitativa `5×5` | Clasifica escenarios por Probabilidad × Impacto y ordena la inversión en tres horizontes temporales (0–30, 30–90 y 90–180 días). |
| **Políticas internas de seguridad** | Uso aceptable, BYOD, contraseñas y respaldos | Regula formalmente el uso de dispositivos personales en comedor/campamento (`ACT-16`), gestión de credenciales nominales y acceso físico a cuartos de telecomunicaciones. |

---

## 3. Medidas de Seguridad Física y Lógica Aplicables (Sección 2.3)

| Tipo | Medida (Guía 2.3) | Implementación Recomendada en Minera Aurífera Los Andes S.A.C. |
| :--- | :--- | :--- |
| **Física** | **Control de acceso físico** | Cerraduras electrónicas/biométricas y bitácora de ingreso en sala de servidores, racks de planta y cuarto de NVR CCTV (`ACT-03/04`). |
| **Física** | **Protección de equipos** | Racks cerrados con UPS/respaldo eléctrico en planta/administración y equipamiento industrial certificado **IP67** contra polvo, humedad y vibración en el túnel de extracción. |
| **Lógica** | **Copias de seguridad** | Esquema **3-2-1** (3 copias, 2 medios distintos, 1 copia inmutable fuera de sitio en `ACT-18`) para BD ERP, Bodega y configuraciones de red. |
| **Lógica** | **Antivirus o EDR** | Despliegue de solución EDR centralizada en estaciones administrativas, consolas SCADA/Bodega (`ACT-01`) y servidores (`ACT-03`). |
| **Lógica** | **Actualización de sistemas** | Ventanas mensuales de parcheo controlado para SO, SGBD y firmware de `Router_Minera`, `Switch0` y puntos de acceso. |
| **Lógica** | **Gestión de contraseñas** | Política de longitud mínima (12–14 caracteres), rotación de cuentas privilegiadas, eliminación de PSK compartidas y **MFA** en correo nube (`ACT-17`) y gestión TIC. |
| **Lógica** | **Políticas de usuarios** | Cuentas nominales únicas (prohibición de cuentas compartidas en bodega/asistencia), inducción periódica anti-phishing y normativa BYOD. |
| **Lógica** | **Registro de eventos** | Envío centralizado de Syslog desde `Router_Minera`, `Switch0`, NGFW, servidores y SGBD hacia un recolector/SIEM con sincronización NTP. |
| **Lógica** | **Segmentación de red** | Transición de red plana a **8 VLANs aisladas** (Admin, BYOD, Bodega, SCADA, CCTV, VoIP, Servidores/BD, Gestión) con **ACLs** y **port security**. |
| **Lógica** | **Cifrado de información** | **TLS/HTTPS** obligatorio en aplicaciones web (`ACT-07/08`), **WPA2/WPA3-Enterprise** en Wi-Fi (`ACT-13`), **SSH/SNMPv3** para gestión de red y cifrado en reposo de respaldos y datos sensibles (`ACT-10/11`). |

---

## 4. Tabla Relacional Activo – Amenaza – Vulnerabilidad – Impacto – Control (Sección 2.4)

| Activo(s) | Amenaza | Vulnerabilidad | Impacto | Control Recomendado (ISO 27002 / NIST CSF) |
| :--- | :--- | :--- | :--- | :--- |
| `ACT-12, ACT-04, ACT-05` (LAN, SCADA, BD ERP) | Accesos no autorizados y movimiento lateral | Red plana sin aislamiento VLAN ni ACLs entre campamento BYOD y red operativa | Compromiso de telemetría SCADA, paralización de planta/túnel o robo de BD financiera | Segmentación en 8 VLANs + ACLs restrictivas + NGFW interno (`ISO 8.22` / `NIST PR.AC`) |
| `ACT-03, ACT-05, ACT-18` (Servidores ERP y BD) | Malware / Ransomware y pérdida de información | Ausencia de copias 3-2-1 inmutables, falta de EDR y sistemas sin parches | Pérdida de disponibilidad operativa y secuestro de nómina/contabilidad | Backups 3-2-1 inmutables + EDR centralizado + gestión de parches (`ISO 8.7, 8.13` / `NIST PR.DS, RC.RP`) |
| `ACT-13, ACT-09` (Red Wi-Fi y Autenticación) | Interceptación inalámbrica y robo de credenciales | Claves compartidas (PSK), equipos domésticos y ausencia de RADIUS/802.1X | Captura de tráfico y acceso ilegítimo a la red corporativa desde campamento | Despliegue de RADIUS + WPA2/WPA3-Enterprise + aislamiento de VLAN BYOD (`ISO 8.20, 8.5` / `NIST PR.AA`) |
| `ACT-09, ACT-17, ACT-01` (Identidades y Correo) | Phishing e ingeniería social | Falta de MFA obligatorio y baja concientización de 800 usuarios | Suplantación de gerencia/TIC y compromiso de cuentas corporativas | MFA obligatorio + filtrado antiphishing + capacitación continua (`ISO 6.3, 8.5` / `NIST PR.AT, PR.AA`) |
| `ACT-07, ACT-06` (Intranet Bodega/Asistencia y BD) | Ataques a servicios web y BD (SQLi/XSS) | Falta de validación de entradas, consultas dinámicas y ausencia de HTTPS/WAF | Manipulación de inventario de insumos/explosivos y fuga de registros | Desarrollo seguro (consultas preparadas), HTTPS y WAF (`ISO 8.26, 8.28` / `NIST PR.DS`) |
| `ACT-12, ACT-13, ACT-14` (Túnel y VoIP) | Interrupción operativa por fallas o entorno hostil | APs domésticos sin IP67 y cobertura nula en túnel de extracción | Pérdida de VoIP de emergencia, ceguera de CCTV y riesgo físico al personal | Hardware industrial IP67 + cable de fuga (*leaky feeder*) / DAS + redundancia PtP (`ISO 7.11, 8.14` / `NIST PR.IR`) |

---

## 5. Amenazas y Perfiles de Atacantes (Secciones 3.1 y 3.2)

### 5.1 Amenazas Internas y Externas (11 Categorías de la Guía)
1. **Malware:** Infección por ransomware o troyanos mediante USB en planta/bodega o correo corporativo.
2. **Phishing:** Suplantación de proveedores mineros, bancos o gerencia para capturar credenciales de correo y ERP.
3. **Accesos no autorizados:** Ingreso desde la red BYOD de campamento hacia VLANs administrativas, SCADA o cuartos técnicos.
4. **Pérdida de información:** Borrado accidental, falla de discos sin respaldo 3-2-1 o exfiltración de datos geológicos.
5. **Robo de credenciales:** Captura de PSK compartidas de Wi-Fi o reutilización de contraseñas débiles.
6. **Ingeniería social:** Engaño telefónico o presencial a personal de turno/bodega para obtener accesos o autorizar movimientos.
7. **Errores humanos:** Mala configuración de `Router_Minera` / `Switch0` o alteración involuntaria de registros de bodega.
8. **Fallas de configuración:** Puertos de gestión expuestos, servicios innecesarios activos, falta de HTTPS y ausencia de QoS/ACLs efectivas.
9. **Ataques a servicios web:** Explotación de formularios de login, parámetros URL o subida de archivos en la Intranet/Portal.
10. **Ataques a bases de datos:** Inyección SQL y abuso de privilegios excesivos sobre `ACT-05` y `ACT-06`.
11. **Interceptación en redes inalámbricas:** Sniffing pasivo o APs falsos (*rogue AP*) aprovechando la cobertura abierta/PSK en campamento.

### 5.2 Perfiles de Posibles Atacantes (7 Perfiles de la Guía)
1. **Usuario interno negligente:** Trabajador de campamento, bodega u oficina que conecta dispositivos personales infectados, comparte claves o cae en phishing.
2. **Usuario interno malintencionado:** Empleado o excolaborador descontento con conocimiento físico de racks, bodega o contraseñas compartidas.
3. **Atacante externo:** Actor con acceso remoto al portal expuesto o proximidad física al perímetro del campamento buscando vulnerabilidades explotables.
4. **Ciberdelincuente:** Grupo organizado orientado al lucro mediante ransomware sobre servidores ERP/BD (`ACT-03/05`) o fraude financiero.
5. **Bot automatizado:** Scripts de escaneo continuo en Internet buscando puertos abiertos, paneles web vulnerables o contraseñas por defecto.
6. **Competidor desleal:** Interesado en espionaje industrial sobre planos geológicos, leyes de mineral y contratos comerciales (`ACT-11`).
7. **Actor oportunista:** Visitante, contratista temporal o proveedor en campamento que aprovecha una red Wi-Fi con clave compartida para explorar recursos internos.

---

## 6. Matriz Básica de Riesgos `5 × 5` y Priorización (Secciones 3.3 y 3.4)

![Matriz de Riesgos 5x5](./matriz_riesgos_5x5_minera_andes.png)

| ID | Activo(s) Afectado(s) | Amenaza | Vulnerabilidad Principal | Perfil Atacante | P | I | Nivel (`P×I`) | Tratamiento Recomendado |
| :--- | :--- | :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| **R-01** | `ACT-12, ACT-04, ACT-05` | Accesos no autorizados / Ataques a BD | Red plana sin VLANs ni ACLs entre campamento BYOD y SCADA/ERP | Interno malintencionado / Externo | 5 | 5 | **25 · Crítico** | **Mitigar (Inmediato):** Implementar 8 VLANs + ACLs + aislamiento total de VLAN 20 BYOD. |
| **R-02** | `ACT-03, ACT-05, ACT-18` | Malware (Ransomware) / Pérdida de info | Sin respaldos 3-2-1 inmutables, falta de EDR y parches | Ciberdelincuente | 4 | 5 | **20 · Crítico** | **Mitigar (Inmediato):** Desplegar backups 3-2-1 inmutables (`ACT-18`), EDR y parcheo crítico. |
| **R-03** | `ACT-13, ACT-09` | Interceptación Wi-Fi / Robo credenciales | Claves PSK compartidas y falta de RADIUS / 802.1X | Actor oportunista / Competidor | 4 | 5 | **20 · Crítico** | **Mitigar (Inmediato):** Migrar a WPA2/WPA3-Enterprise con RADIUS y red aislada de invitados. |
| **R-04** | `ACT-09, ACT-17, ACT-01` | Phishing / Ingeniería social / Robo credenciales | Falta de MFA y ausencia de capacitación a 800 usuarios | Ciberdelincuente / Externo | 5 | 4 | **20 · Crítico** | **Mitigar (Inmediato):** Activar MFA en correo/administración e iniciar campaña anti-phishing. |
| **R-05** | `ACT-07, ACT-06` | Ataques a servicios web y BD (SQLi/XSS) | Falta de validación de entradas, consultas preparadas y HTTPS | Atacante externo / Bot | 4 | 4 | **16 · Alto** | **Mitigar (Corto plazo):** Aplicar HTTPS, WAF en perímetro y remediación de desarrollo seguro. |
| **R-06** | `ACT-12, ACT-13, ACT-14, ACT-04` | Pérdida de disponibilidad en túnel | APs domésticos sin IP67 ni cobertura subterránea (*leaky feeder*) | Interno negligente / Entorno | 3 | 5 | **15 · Alto** | **Mitigar (Corto plazo):** Sustituir por hardware IP67, cable de fuga/DAS y redundancia en PtP 15m. |
| **R-07** | `ACT-10, ACT-11, ACT-05` | Pérdida/filtración de información sensible | Privilegios excesivos en BD y falta de cifrado en reposo/DLP | Interno malintencionado / Competidor | 3 | 5 | **15 · Alto** | **Mitigar (Corto plazo):** Aplicar mínimo privilegio en BD, cifrado de datos sensibles y acuerdos NDA. |
| **R-08** | `ACT-08, ACT-07, ACT-12` | Ataques a servicios web / Escaneos | Ausencia de firewall NGFW, IPS y bloqueo de fuerza bruta | Bot automatizado | 4 | 3 | **12 · Alto** | **Mitigar (Corto plazo):** Instalar NGFW/IPS perimetral y políticas de bloqueo ante fallos. |
| **R-09** | `ACT-02, ACT-06, ACT-07` | Errores humanos / Alteración sin rastro | Cuentas compartidas y falta de registro centralizado (SIEM) | Interno negligente | 4 | 3 | **12 · Alto** | **Mitigar (Corto plazo):** Crear cuentas nominales únicas y centralizar logs en SIEM/Syslog. |
| **R-10** | `ACT-03, ACT-04, ACT-12` | Accesos físicos no autorizados | Controles físicos débiles en cuartos de servidores y NVR | Interno malintencionado / Oportunista | 3 | 4 | **12 · Alto** | **Mitigar (Corto plazo):** Control de acceso biométrico/llave, bitácora y cámaras hacia racks. |
| **R-11** | `ACT-15, ACT-16` | Malware / Fuga desde móviles y BYOD | Falta de política MDM y cifrado en tabletas de supervisores | Interno negligente / Bot | 3 | 3 | **9 · Moderado** | **Mitigar (Mediano plazo):** Política BYOD formal, cifrado de tabletas y control MDM básico. |
| **R-12** | `ACT-12, ACT-14` | Fallas de configuración en red | Ausencia de gestión de cambios, SSH/SNMPv3 y hardening | Interno negligente | 2 | 4 | **8 · Moderado** | **Mitigar y Monitorear:** Plantillas de hardening en Cisco 2911/2960 y respaldo de configs. |

### 6.1 Justificación de Prioridades de Tratamiento (Sección 3.4)

1. **Atención Inmediata — Horizonte 0 a 30 días (Riesgos Críticos `R-01, R-02, R-03, R-04`, puntaje 20–25):**
   - **Justificación:** Combinan probabilidad alta/muy alta (4–5) con impacto catastrófico (4–5). Un atacante o usuario desde el campamento (`R-01`, `R-03`) podría saltar directamente a SCADA o ERP; un ransomware (`R-02`) paralizaría la operación sin respaldo recuperable; y el phishing sin MFA (`R-04`) expone a los 800 usuarios. Su remediación inicial (segmentación VLAN en el switch/router existente, activación de MFA, copias offline/inmutables y eliminación de claves PSK únicas) es de **alto impacto y bajo costo inmediato** (controles preventivos y correctivos urgentes).
2. **Corto Plazo — Horizonte 30 a 90 días (Riesgos Altos `R-05` a `R-10`, puntaje 12–16):**
   - **Justificación:** Requieren inversión moderada o adecuación arquitectónica/código (despliegue de firewall NGFW, cable de fuga IP67 en el túnel de extracción, hardening web/BD, SIEM y cerraduras físicas). Protegen la seguridad física de los 420 trabajadores subterráneos (`R-06`), la trazabilidad de bodega/oro (`R-05, R-07, R-09`) y el perímetro (`R-08, R-10`) mediante controles preventivos y de monitoreo.
3. **Mediano Plazo — Horizonte 90 a 180 días (Riesgos Moderados `R-11, R-12`, puntaje 8–9):**
   - **Justificación:** Tienen menor probabilidad o impacto acotado una vez aislada la VLAN BYOD. Se gestionan mediante políticas de MDM, hardening continuo de equipos Cisco y monitoreo permanente de configuraciones.
