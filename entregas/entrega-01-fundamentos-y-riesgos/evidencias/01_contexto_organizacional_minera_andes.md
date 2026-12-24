# Evidencia 01 — Caracterización del Entorno Organizacional (Secciones 1.1 y 1.2)

## 1. Selección del Entorno Organizacional (Sección 1.1)

- **Organización seleccionada:** **Minera Aurífera Los Andes S.A.C.** (empresa ficticia del sector minero).
- **Naturaleza del caso:** Entorno organizacional ficticio construido a partir del diagnóstico preliminar de infraestructura de red de la organización (Anexo 2 de referencia académica) y completado con su inventario de activos de información, sistemas web, bases de datos y controles de seguridad informática.
- **Ubicación geográfica:** Provincia de **Zamora Chinchipe, Ecuador** (Campamento Minera Los Andes: Lat. `-3.99660432`, Long. `-78.60059303`, elevación `1,338 m s. n. m.`).

---

## 2. Contexto General de la Organización (Sección 1.2)

| Atributo | Descripción |
| :--- | :--- |
| **Nombre ficticio** | **Minera Aurífera Los Andes S.A.C.** |
| **Actividad principal** | Extracción subterránea, procesamiento metalúrgico y comercialización de oro. |
| **Número aproximado de usuarios** | **800 usuarios** distribuidos en tres zonas físicas: Sede Administrativa/Campamento (~160), Planta de Procesamiento/Bodega (~220) y Túnel de Extracción Subterráneo (~420 en turnos rotativos). |
| **Áreas o departamentos** | 1. Gerencia General y Finanzas (~25)<br>2. Administración y Talento Humano (~45)<br>3. Operaciones de Mina / Túnel de Extracción (~420)<br>4. Planta de Procesamiento y Laboratorio Metalúrgico (~160)<br>5. Logística, Compras y Control de Bodega (~60)<br>6. Seguridad Física, CCTV y Salud Ocupacional (~55)<br>7. Tecnologías de la Información y Automatización SCADA — TIC (~35) |
| **Servicios tecnológicos utilizados** | Telefonía IP (VoIP SIP/RTP), videovigilancia CCTV (RTSP), correo electrónico corporativo en la nube, conectividad inalámbrica en campamento/oficinas, red LAN corporativa, control de acceso y registro biométrico de asistencia. |
| **Sistemas de información principales** | • **ERP Corporativo y Finanzas:** contabilidad, nómina (800 colaboradores) y comercialización.<br>• **Sistema SCADA / Telemetría:** supervisión de ventilación, bombeo, molienda y energía en planta y túnel.<br>• **Sistema Web de Control de Bodega e Inventario:** insumos químicos, repuestos, explosivos autorizados y trazabilidad de mineral.<br>• **Sistema de Registro de Asistencia e Intranet:** control de turnos e ingreso a túnel.<br>• **Portal Web Corporativo y Proveedores.** |
| **Conectividad interna y externa** | • **Interna:** Enlace inalámbrico Punto a Punto (PtP) de 15 m de altura entre Sede Administrativa y Planta; infraestructura LAN central con `Router_Minera` (Cisco 2911) y `Switch0` (Cisco 2960-24TT); puntos de acceso Wi-Fi (`AccessPoint0`, `AccessPoint1`) en oficinas y comedor. En el túnel subterráneo la conectividad Wi-Fi convencional es inviable y se requiere infraestructura industrial IP67 / *leaky feeder* (DAS).<br>• **Externa:** Enlace WAN a Internet mediante proveedor regional para correo corporativo, portal web y comunicación multisede, actualmente sin firewall de nueva generación (NGFW/WAF) ni VPN empresarial consolidada. |
| **Necesidades de protección de la información** | • Garantizar la **confidencialidad** de nóminas, datos personales/biométricos de 800 trabajadores, leyes de mineral, planos geológicos y contratos comerciales.<br>• Proteger la **integridad** de registros de producción aurífera, inventarios de bodega/explosivos y comandos SCADA.<br>• Asegurar la **disponibilidad y continuidad** de VoIP de emergencia, CCTV y telemetría en planta y túnel subterráneo, así como aislar la red corporativa/OT del tráfico BYOD de campamento. |

---

## 3. Línea Base y Brechas Iniciales Identificadas (Diagnóstico)

1. **Ausencia de segmentación lógica efectiva:** La red opera de forma plana sin aislamiento estricto de VLANs ni listas de control de acceso (ACL) entre administración, SCADA, CCTV, bodega y dispositivos personales (BYOD).
2. **Equipamiento doméstico en entorno industrial:** Uso de equipos de consumo no aptos para zonas hostiles (sin protección IP67 ni cobertura subterránea mediante cable de fuga / DAS).
3. **Carencia de autenticación centralizada:** Ausencia de servidor RADIUS / `WPA2-Enterprise` (802.1X), uso de claves compartidas (PSK) en Wi-Fi y falta de MFA en servicios críticos.
4. **Exposición perimetral y carencia de monitoreo:** Falta de firewall NGFW/WAF, copias de seguridad 3-2-1 inmutables y registro centralizado de eventos (SIEM).
