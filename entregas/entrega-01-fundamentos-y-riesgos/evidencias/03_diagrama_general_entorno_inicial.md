# Evidencia 03 — Diagrama General del Entorno Tecnológico Inicial (Sección 1.5)

## 1. Diagrama Visual Legible

El diagrama arquitectónico completo en alta resolución se encuentra en [`diagrama_entorno_inicial_minera_andes.png`](./diagrama_entorno_inicial_minera_andes.png) y su fuente editable en [`diagrama_entorno_inicial_minera_andes.drawio`](./diagrama_entorno_inicial_minera_andes.drawio).

![Diagrama General del Entorno Tecnológico Inicial](./diagrama_entorno_inicial_minera_andes.png)

---

## 2. Diagrama Estructural en Mermaid (Versión Textual Versionable)

```mermaid
flowchart TB
    subgraph EXT["CONECTIVIDAD EXTERNA Y NUBE"]
        WAN["Internet / ISP Regional<br/>Portal Proveedores (ACT-08)"]
        FW["[PROPUESTO] Firewall NGFW / WAF / VPN"]
        CLOUD["Correo y Suite Nube (ACT-17)"]
        BKP["[PROPUESTO] Respaldos Nube 3-2-1 (ACT-18)"]
    end

    subgraph CORE["NÚCLEO DE RED, SERVIDORES, BD Y APLICACIONES"]
        RTR["Router_Minera Cisco 2911 + Switch0 2960-24TT (ACT-12)<br/>⚠ Red plana actual sin aislamiento VLAN"]
        AUTH["Directorio Local (ACT-09)<br/>[PROPUESTO] RADIUS 802.1X + SIEM"]
        SRV["Servidores Críticos (ACT-03 / ACT-04)<br/>ERP · Bodega · SCADA · NVR CCTV · VoIP"]
        DB["Bases de Datos (ACT-05 / ACT-06)<br/>Nómina 800 · Comercialización · Producción"]
        WEB["Aplicaciones Web (ACT-07 / ACT-08)<br/>Intranet Bodega · Asistencia · Portal"]
        VLANS["[PROPUESTO] Segmentación en 8 VLANs<br/>10 Admin | 20 BYOD | 30 Bodega | 40 SCADA | 50 CCTV | 60 VoIP | 70 Serv/BD | 99 Gestión"]
    end

    subgraph ZONAS["ZONAS FÍSICAS Y USUARIOS (~800 USUARIOS - ZAMORA CHINCHIPE)"]
        Z1["Zona 1: Administrativa y Campamento (~160)<br/>Laptop0 · Smartphone_COMEDOR · AP0/AP1 (PSK)"]
        Z2["Zona 2: Planta de Procesamiento y Bodega (~220)<br/>Enlace PtP 15m · Consolas SCADA · CCTV · Tabletas"]
        Z3["Zona 3: Túnel de Extracción (~420 en turnos)<br/>⚠ Sin Wi-Fi confiable · [PROPUESTO] IP67 + Leaky Feeder/DAS"]
    end

    WAN -.-> FW
    WAN --> RTR
    FW -.-> RTR
    FW --> CLOUD
    SRV -.-> BKP
    RTR <--> AUTH
    RTR <--> SRV
    SRV <--> DB
    WEB <--> DB
    RTR -.-> VLANS
    RTR --> Z1
    Z1 <-- "PtP 15m" --> Z2
    Z2 -. "Enlace subterráneo" .-> Z3
```

---

## 3. Lectura Técnica por Capas

1. **Perímetro y Nube:** El enlace WAN actual expone directamente servicios hacia el enrutador de borde (`Router_Minera`) sin filtrado NGFW/WAF ni cifrado VPN unificado. El correo en la nube (`ACT-17`) opera sin MFA obligatorio y no existe aún respaldo inmutable externo (`ACT-18`).
2. **Núcleo de Red y Servicios Centrales:** Aunque existe una política QoS DiffServ (`VOICE`, `VIDEO`, `CRITICAL_DATA`, `class-default`), la infraestructura física (`Switch0`, `AccessPoint0`, `AccessPoint1`) carece de segmentación lógica efectiva (8 VLANs propuestas con ACLs estrictas) y de un servidor RADIUS/SIEM centralizado.
3. **Zonas Operativas (~800 usuarios):**
   - **Zona 1 (Administrativa/Campamento):** Mezcla tráfico corporativo (`Laptop0`) con equipos personales BYOD (`Smartphone_COMEDOR`) mediante claves compartidas.
   - **Zona 2 (Planta y Bodega):** Enlazada mediante PtP de 15 m; aloja terminales de asistencia, SCADA, CCTV y tabletas con equipamiento parcialmente doméstico.
   - **Zona 3 (Túnel de Extracción):** Zona crítica para seguridad humana y producción; los APs convencionales son inviables y requieren equipos certificados **IP67** con cable de fuga (*leaky feeder*) o DAS.
