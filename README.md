# 🛡️ SOC Analyst Portfolio — Eduardo Blázquez Hernández

> 🇬🇧 **English summary below** · Casos de triaje, laboratorios e informes de incidentes documentados mientras me formo como **Analista SOC N1**.

**Estudiante de Ingeniería de la Ciberseguridad (UNIR)** con más de un año de experiencia en una **Central Receptora de Alarmas (CRA) 24/7**: triaje de alertas, descarte de falsos positivos, escalado según procedimiento y gestión de incidentes hasta su cierre.

📍 Castellón / Valencia · Presencial, híbrido o remoto
🎯 **Busco:** prácticas o primer puesto como **Analista SOC N1**
📫 [LinkedIn](https://www.linkedin.com/in/TU-URL) · eduardoblazquezhernandez@gmail.com

---

## 📂 Casos documentados

| # | Caso | Tipo | Herramientas | Veredicto | MITRE ATT&CK |
|---|------|------|--------------|-----------|--------------|
| 001 | [Phishing con suplantación de Microsoft](alert-triage/001-phishing-suplantacion-microsoft.md) | Phishing | Análisis de cabeceras, reputación de URL/dominio | _[completar]_ | T1566.002 |
| 002 | [Posible compromiso de Exchange](alert-triage/002-compromiso-exchange.md) | Compromiso de correo | SIEM, logs de Exchange | _[completar]_ | T1078 · T1114 |
| 003 | [Posible exfiltración de datos](alert-triage/003-exfiltracion-datos.md) | Exfiltración | SIEM, tráfico de red | _[completar]_ | T1048 |
| 004 | [Escenario de phishing en SOC Simulator](alert-triage/004-soc-simulator-phishing.md) | Phishing | TryHackMe SOC Simulator | _[completar]_ | T1566 |

> Los casos proceden de entornos de formación (TryHackMe y SOC Simulator) con datos simulados. El análisis, el razonamiento y las conclusiones son propios.

## 🧪 Laboratorios

| Laboratorio | Contenido |
|-------------|-----------|
| [Introducción a EDR](lab-writeups/introduccion-edr.md) | Arquitectura EDR, telemetría, detección y respuesta. Investigación de alertas (path SOC Level 1 de TryHackMe). |
| 🔜 Laboratorio propio de detección | Wazuh + Sysmon en Windows: simulación de ataques y creación de reglas de detección. |

## 📁 Estructura del repositorio

```
soc-analyst-portfolio/
├── alert-triage/       # Casos de triaje de alertas (SIEM, EDR, SOC Simulator)
├── incident-reports/   # Informes de incidente completos (en construcción)
├── lab-writeups/       # Write-ups de laboratorios
└── templates/          # Plantilla común para documentar casos
```

Todos los casos siguen la [plantilla de caso](templates/plantilla-caso.md): **resumen y veredicto → alerta → cronología → evidencias → IOCs → MITRE ATT&CK → razonamiento → recomendaciones**.

## 🧰 Competencias

- **Triaje de alertas:** priorización, descarte de falsos positivos, escalado según procedimiento
- **Análisis de phishing:** cabeceras (SPF/DKIM/DMARC), URLs, adjuntos, reputación
- **Investigación:** SIEM, EDR, análisis de IOCs y de tráfico de red
- **Documentación:** informes técnicos y mapeo con MITRE ATT&CK
- **Operación 24/7:** experiencia real en turnos, protocolos de respuesta y coordinación con FFCCSE

## 🛠️ Herramientas

`TryHackMe SOC Simulator` · `Kali Linux` · `VirtualBox` · `nmap` · `Metasploitable 2` · 🔜 `Wazuh` · `Sysmon` · `Wireshark`

## 📜 Formación y certificaciones

- 🎓 Grado en Ingeniería de la Ciberseguridad — UNIR (en curso)
- 📘 TryHackMe — SOC Level 1 path (en curso)
- 🎯 **En preparación:** TryHackMe SAL1 → CompTIA Security+

---

## 🇬🇧 English summary

Cybersecurity Engineering student (UNIR, Spain) with **1+ year of 24/7 alarm monitoring experience** (alert triage, false-positive filtering, escalation and incident handling until closure). This repository documents my SOC analyst training: alert triage cases (phishing, Exchange compromise, data exfiltration), lab write-ups and a standard case template mapped to MITRE ATT&CK.

**Looking for:** SOC Analyst Tier 1 roles or internships · Valencia region, hybrid or remote · Spanish (native), English (B2), Italian (professional).

---

<sub>Última actualización: diciembre 2026</sub>
