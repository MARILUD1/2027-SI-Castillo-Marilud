# Guion Cronometrado de Exposición — Entrega 01 (6 min 15 s)

- **Duración objetivo:** `5 a 7 minutos` (este guion está calibrado a **6 min 15 s** a ritmo natural de exposición).
- **Material de apoyo:** [`../presentacion/DIAPOSITIVAS_ENTREGA_01.pptx`](../presentacion/DIAPOSITIVAS_ENTREGA_01.pptx) (`10 diapositivas`, formato `16:9`).
- **Criterios clave de rúbrica cubiertos:** Presentación del caso organizacional, inventario CID y diagrama inicial, aplicación de ISO/IEC 27001/27002 y NIST CSF, explicación profunda de un riesgo prioritario (`R-01`) y su tratamiento por horizontes.

---

## Tabla de Sincronización Rápida

| Tiempo | Diapositiva | Bloque Temático | Duración |
| :--- | :--- | :--- | :---: |
| `0:00 – 0:30` | **Lámina 1** | Portada, objetivo del avance y alcance ético | 30 s |
| `0:30 – 1:15` | **Lámina 2** | Contexto de Minera Aurífera Los Andes S.A.C. (800 usuarios, 3 zonas) | 45 s |
| `1:15 – 2:00` | **Lámina 3** | Inventario y clasificación CID de 18 activos (9 categorías) | 45 s |
| `2:00 – 2:55` | **Lámina 4** | Diagrama general del entorno inicial y brechas detectadas | 55 s |
| `2:55 – 3:40` | **Lámina 5** | Fundamentos de seguridad y mapeo ISO/IEC 27001/27002 + NIST CSF | 45 s |
| `3:40 – 4:15` | **Lámina 6** | Amenazas, perfiles de atacantes y matriz de riesgos `5×5` | 35 s |
| `4:15 – 5:10` | **Lámina 7** | **Foco en Riesgo Prioritario (`R-01`, nivel 25) y su tratamiento** | 55 s |
| `5:10 – 5:45` | **Lámina 8** | Priorización por horizontes (0–30, 30–90 y 90–180 días) | 35 s |
| `5:45 – 6:15` | **Láminas 9–10** | Conclusiones parciales, próximos pasos (Entrega 02) y cierre | 30 s |

---

## Guion Detallado Lámina por Lámina

### [0:00 – 0:30] Lámina 1 — Portada y Alcance (30 s)
**En pantalla:** Título del proyecto, UEA (`UEA-L-UFPTI-015`), estudiante y alcance de Secciones 1, 2 y 3.  
**Voz:**  
> "Buenas tardes, estimado docente y compañeros. Mi nombre es Carmen Marilud Castillo Correa, estudiante de Ingeniería en Telecomunicaciones e Informática de la Universidad Estatal Amazónica. En esta Entrega 01 de Seguridad Informática presento el análisis inicial —Secciones 1, 2 y 3— aplicado al caso ficticio de **Minera Aurífera Los Andes S.A.C.** Cabe recalcar que todo el trabajo se desarrolla en un escenario académico de escritorio, sin realizar pruebas intrusivas sobre sistemas reales."

---

### [0:30 – 1:15] Lámina 2 — Contexto Organizacional (45 s)
**En pantalla:** Ficha técnica, Zamora Chinchipe, 800 usuarios, 7 áreas y 3 zonas físicas.  
**Voz:**  
> "Minera Aurífera Los Andes S.A.C. es una empresa dedicada a la extracción subterránea, procesamiento y comercialización de oro, ubicada en Zamora Chinchipe a 1,338 metros sobre el nivel del mar. Cuenta con aproximadamente **800 usuarios** distribuidos en siete áreas y tres zonas físicas críticas: la Sede Administrativa y Campamento con 160 usuarios, la Planta de Procesamiento y Bodega con 220, y el Túnel de Extracción subterráneo con 420 trabajadores en turnos rotativos. Sus operaciones dependen de sistemas ERP, SCADA, control web de bodega, registro biométrico de asistencia, videovigilancia CCTV y telefonía IP de emergencia."

---

### [1:15 – 2:00] Lámina 3 — Activos de Información y Clasificación CID (45 s)
**En pantalla:** Gráfico `resumen_activos_cid.png` (10 Críticos, 6 Altos, 2 Medios) y resumen de las 9 categorías.  
**Voz:**  
> "Se levantó un inventario de **18 activos de información** cubriendo las nueve categorías de la guía, clasificados según Confidencialidad, Integridad y Disponibilidad. Como muestra la gráfica, el **55.6 %, es decir 10 activos, es de criticidad Crítica**. Destacan las bases de datos de nómina de 800 empleados y comercialización de oro, el servidor SCADA y el NVR de CCTV, las leyes de mineral y planos geológicos, los sistemas de autenticación y el núcleo LAN. El 33.3 % es Alto —como la red Wi-Fi, VoIP y la Intranet de bodega— y apenas el 11.1 % es Medio."

---

### [2:00 – 2:55] Lámina 4 — Diagrama General del Entorno Inicial (55 s)
**En pantalla:** Diagrama `diagrama_entorno_inicial_minera_andes.png` (señalar con el cursor las zonas rojas y punteadas).  
**Voz:**  
> "En el diagrama general del entorno observamos las tres capas tecnológicas y las brechas del diagnóstico inicial. En la parte superior, el enlace WAN hacia Internet y el correo en la nube carecen de un firewall NGFW/WAF, de MFA obligatorio y de respaldos externos inmutables. En el núcleo central, `Router_Minera` Cisco 2911 y `Switch0` operan como una **red plana sin aislamiento efectivo de VLANs**, conectando sin barreras el ERP, SCADA, las bases de datos y la aplicación web de bodega. Finalmente, en la zona inferior, el tráfico corporativo (`Laptop0`) convive con dispositivos personales BYOD (`Smartphone_COMEDOR`) bajo claves Wi-Fi compartidas, mientras que el túnel subterráneo carece de cobertura IP67 confiable."

---

### [2:55 – 3:40] Lámina 5 — Fundamentos y Estándares Aplicados (45 s)
**En pantalla:** Tabla de 8 principios + mapeo ISO/IEC 27001:2022, ISO/IEC 27002:2022 y NIST CSF 2.0.  
**Voz:**  
> "Para cerrar estas brechas, aplicamos los ocho conceptos de seguridad: confidencialidad para datos de personal y geología; integridad en pesajes y comandos SCADA; disponibilidad para VoIP y CCTV en túnel; autenticación robusta con 802.1X/RADIUS y MFA; autorización por mínimo privilegio; y trazabilidad mediante Syslog centralizado. Todo se alinea con **ISO/IEC 27001:2022** para la gestión del riesgo, los controles tecnológicos y físicos de **ISO/IEC 27002:2022** —como segmentación 8.22, respaldos 8.13 y EDR 8.7— y las seis funciones del marco **NIST CSF 2.0**."

---

### [3:40 – 4:15] Lámina 6 — Amenazas, Atacantes y Matriz de Riesgos 5×5 (35 s)
**En pantalla:** Mapa de calor `matriz_riesgos_5x5_minera_andes.png`.  
**Voz:**  
> "Al cruzar las 11 categorías de amenazas y los 7 perfiles de atacantes de la guía, construimos una **matriz de riesgos 5×5 con 12 escenarios**. Obtuvimos **4 riesgos Críticos** en la esquina superior derecha con puntajes de 20 a 25, **6 riesgos Altos** entre 12 y 16 puntos, y **2 riesgos Moderados** de 8 y 9 puntos."

---

### [4:15 – 5:10] Lámina 7 — Riesgo Prioritario R-01 y su Tratamiento (55 s)
**En pantalla:** Tarjeta detallada del Riesgo Crítico `R-01 (P=5 × I=5 = 25)` y controles de mitigación.  
**Voz:**  
> "Quiero profundizar en nuestro riesgo número uno y más prioritario: **R-01**, con probabilidad 5 e impacto 5, es decir, **nivel 25 Crítico**. Este riesgo consiste en el **acceso no autorizado y movimiento lateral desde la red de campamento o BYOD hacia los servidores SCADA, ERP y bases de datos**. La vulnerabilidad raíz es que la red actual es plana, sin segmentación VLAN ni listas de control de acceso. Si un usuario interno malintencionado o un dispositivo infectado en el comedor compromete la red inalámbrica, podría alcanzar directamente la telemetría de planta o la base de datos financiera.  
> ¿Cuál es el tratamiento propuesto? **Mitigación inmediata en los primeros 30 días**: reconfigurar el `Switch0` y `Router_Minera` para separar la red en **8 VLANs aisladas** —dejando los dispositivos BYOD confinados en la VLAN 20 sin ruta hacia SCADA (VLAN 40) ni hacia Servidores y Bases de Datos (VLAN 70)— y aplicar **ACLs estrictas de mínimo privilegio**, complementadas en el corto plazo con un firewall NGFW."

---

### [5:10 – 5:45] Lámina 8 — Plan de Priorización en 3 Horizontes (35 s)
**En pantalla:** Línea de tiempo de 3 horizontes (0–30 días, 30–90 días, 90–180 días).  
**Voz:**  
> "Además de `R-01`, el horizonte de **atención inmediata (0 a 30 días)** aborda `R-02` (ransomware mediante copias 3-2-1 inmutables y EDR), `R-03` (migración de claves compartidas Wi-Fi a WPA2-Enterprise con RADIUS) y `R-04` (activación de MFA contra phishing). En el **corto plazo (30 a 90 días)** tratamos los seis riesgos altos: cobertura industrial IP67 y cable de fuga en el túnel, firewall perimetral, seguridad web/BD y SIEM. Finalmente, de **90 a 180 días**, consolidamos MDM y hardening continuo."

---

### [5:45 – 6:15] Láminas 9 y 10 — Conclusiones Parciales y Cierre (30 s)
**En pantalla:** Conclusiones clave + hoja de ruta hacia Entrega 02 (Seguridad Web).  
**Voz:**  
> "En conclusión, el 55.6 % de los activos de Minera Aurífera Los Andes es Crítico y la falta de segmentación y autenticación centralizada amplifica el riesgo operativo. Con esta línea base documentada bajo estándares ISO 27001/27002 y NIST, quedamos listos para evaluar en la Entrega 02 la seguridad web de la Intranet de Bodega y Asistencia bajo OWASP. Muchas gracias por su atención."
