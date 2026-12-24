# Evidencia 02 — Inventario y Clasificación de Activos de Información (Secciones 1.3 y 1.4)

## 1. Criterios de Valoración CID

Cada activo identificado en **Minera Aurífera Los Andes S.A.C.** se clasifica según la tríada **CID** utilizando la escala:
- **Bajo (1):** Impacto limitado o fácilmente recuperable sin afectar operaciones críticas.
- **Medio (2):** Impacto moderado en una unidad operativa; existen alternativas temporales.
- **Alto (3):** Impacto severo en la operación minera, cumplimiento legal o finanzas.
- **Crítico (4):** Impacto catastrófico en seguridad física del personal (túnel/planta), continuidad operativa, patrimonio o privacidad masiva.

---

## 2. Inventario Detallado de Activos (18 Activos en las 9 Categorías de la Guía)

| ID | Categoría (Guía 1.3) | Activo de Información | Propietario / Área | C | I | D | Criticidad Global |
| :--- | :--- | :--- | :--- | :---: | :---: | :---: | :---: |
| **ACT-01** | 1. Equipos informáticos | Estaciones administrativas, finanzas y consolas de operación SCADA/Bodega (`Laptop0`, PCs) | Administración / TIC / Planta | Alto | Alto | Alto | **Crítico** |
| **ACT-02** | 1. Equipos informáticos | Terminales de registro de asistencia biométrico/web en accesos a campamento y túnel | Talento Humano / Seguridad | Medio | Alto | Alto | **Alto** |
| **ACT-03** | 2. Servidores | Servidor de Aplicaciones Corporativas, ERP y Control de Bodega | TIC | Alto | Crítico | Crítico | **Crítico** |
| **ACT-04** | 2. Servidores | Servidor SCADA (telemetría industrial) y NVR de Videovigilancia CCTV | Operaciones / Seguridad Física | Medio | Crítico | Crítico | **Crítico** |
| **ACT-05** | 3. Bases de datos | Base de Datos de ERP, Nómina (800 colaboradores) y Comercialización Aurífera | Finanzas / TTHH / TIC | Crítico | Crítico | Alto | **Crítico** |
| **ACT-06** | 3. Bases de datos | Base de Datos de Bodega, Producción de Mineral, Asistencia y Registros SCADA | Bodega / Planta / TIC | Alto | Crítico | Alto | **Crítico** |
| **ACT-07** | 4. Aplicaciones web | Sistema Web Intranet de Control de Bodega, Asistencia y Gestión Interna | Logística / TTHH / TIC | Alto | Alto | Alto | **Alto** |
| **ACT-08** | 4. Aplicaciones web | Portal Web Informativo Corporativo y Módulo de Proveedores | Gerencia / Compras / TIC | Bajo | Alto | Medio | **Medio** |
| **ACT-09** | 5. Sistemas de autenticación | Servicio de Directorio Local / Gestión de Credenciales (y futuro RADIUS 802.1X) | TIC | Crítico | Crítico | Crítico | **Crítico** |
| **ACT-10** | 6. Información sensible | Datos personales, biométricos, contractuales y de salud ocupacional (800 usuarios) | Talento Humano / Salud | Crítico | Alto | Medio | **Crítico** |
| **ACT-11** | 6. Información sensible | Planos geológicos, leyes de mineral, reportes de oro e inventarios de químicos/explosivos | Gerencia / Geología / Bodega | Crítico | Crítico | Alto | **Crítico** |
| **ACT-12** | 7. Redes LAN e inalámbricas | Infraestructura LAN central (`Router_Minera` Cisco 2911, `Switch0` 2960-24TT, cableado y PtP 15 m) | TIC | Medio | Alto | Crítico | **Crítico** |
| **ACT-13** | 7. Redes LAN e inalámbricas | Red inalámbrica corporativa y de campamento (`AccessPoint0`, `AccessPoint1`, zona túnel) | TIC | Alto | Alto | Alto | **Alto** |
| **ACT-14** | 7. Redes LAN e inalámbricas | Sistema de Telefonía IP (VoIP SIP/RTP) para comunicación en planta, sedes y emergencia en túnel | TIC / Seguridad Física | Medio | Medio | Crítico | **Alto** |
| **ACT-15** | 8. Dispositivos móviles | Tabletas de supervisores en planta y campo para inventarios y reportes operativos | Planta / Operaciones | Alto | Alto | Medio | **Alto** |
| **ACT-16** | 8. Dispositivos móviles | Dispositivos personales de trabajadores en comedor y campamento (BYOD, ej. `Smartphone_COMEDOR`) | Personal / Campamento | Bajo | Medio | Bajo | **Medio** |
| **ACT-17** | 9. Servicios en la nube | Correo electrónico corporativo y suite colaborativa en la nube | Gerencia / Todas las áreas | Alto | Alto | Alto | **Alto** |
| **ACT-18** | 9. Servicios en la nube | Repositorio de respaldos externos en la nube (esquema 3-2-1 propuesto/parcial) | TIC | Crítico | Crítico | Alto | **Crítico** |

---

## 3. Distribución y Análisis de Criticidad

| Nivel de Criticidad Global | Cantidad de Activos | Porcentaje | Activos Incluidos |
| :--- | :---: | :---: | :--- |
| **Crítico** | **10** | **55.6 %** | `ACT-01, ACT-03, ACT-04, ACT-05, ACT-06, ACT-09, ACT-10, ACT-11, ACT-12, ACT-18` |
| **Alto** | **6** | **33.3 %** | `ACT-02, ACT-07, ACT-13, ACT-14, ACT-15, ACT-17` |
| **Medio** | **2** | **11.1 %** | `ACT-08, ACT-16` |
| **Total** | **18** | **100.0 %** | 9 categorías completas de la Guía UEA |

![Resumen de Activos CID](./resumen_activos_cid.png)
