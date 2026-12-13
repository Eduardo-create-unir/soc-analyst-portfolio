![SOC Analyst Portfolio — Eduardo Blázquez Hernández](assets/banner.png)

# 🛡️ SOC Analyst Portfolio — Eduardo Blázquez Hernández

> 🇬🇧 **English summary below** · Casos de triaje, laboratorios e informes de incidentes documentados mientras me formo como **Analista SOC N1**.

**Estudiante de Ingeniería de la Ciberseguridad (UNIR)** con más de un año de experiencia en una **Central Receptora de Alarmas (CRA) 24/7**: triaje de alertas, descarte de falsos positivos, escalado según procedimiento y gestión de incidentes hasta su cierre.

📍 Castellón / Valencia · Presencial, híbrido o remoto<br>
🎯 **Busco:** prácticas o primer puesto como **Analista SOC N1**<br>
📫 eduardoblazquezhernandez@gmail.com

---

## 📂 Casos documentados

| # | Caso | Tipo | Herramientas | Veredicto | MITRE ATT&CK |
|---|------|------|--------------|-----------|--------------|
| 001 | [Posible exfiltración de datos (tráfico a Zoom)](alert-triage/001-exfiltracion-datos.md) | Exfiltración | TryHackMe SOC Simulator | ❌ Falso positivo · cerrado | T1048 (evaluada y descartada) |
| 002 | [Phishing con suplantación de Microsoft (adjunto .rar)](alert-triage/002-phishing-suplantacion-microsoft.md) | Phishing dirigido | TryHackMe SIEM Simulator, SPF/DKIM | ✅ Verdadero positivo · escalado a L2 | T1566.001 |
| 003 | [Compromiso de Exchange: reverse shell y reconocimiento de dominio](alert-triage/003-compromiso-exchange.md) | Compromiso de servidor | TryHackMe SIEM Simulator, árbol de procesos | ✅ Verdadero positivo · escalado a L2/IR | T1190 · T1069.002 · T1018 |
| 004 | [Escenario de phishing en SOC Simulator (4 alertas)](alert-triage/004-soc-simulator-phishing.md) | Phishing + firewall | TryHackMe SOC Simulator | ✅ Victory · 3/4 clasificaciones correctas | T1566.002 |

> Los casos proceden de entornos de formación (TryHackMe y SOC Simulator) con datos simulados. El análisis, el razonamiento y las conclusiones son propios.

## 🧪 Laboratorios

| Laboratorio | Contenido |
|-------------|-----------|
| [Introducción a EDR](lab-writeups/introduccion-edr.md) | Arquitectura EDR, telemetría, detección y respuesta. Investigación de alertas (path SOC Level 1 de TryHackMe). |
| [Codificación de datos y funciones hash](lab-writeups/lab-001-codificacion-y-hashes.md) | Identificación y decodificación de ASCII, binario, hex, URL, Quoted-Printable, entidades HTML, Base64, Base32 y Uuencode; MD5 y SHA-1. Aplicación al triaje (PowerShell `-enc`, logs de WAF, phishing). |
| 🔜 Laboratorio propio de detección | Wazuh + Sysmon en Windows: simulación de ataques y creación de reglas de detección. |

## 📁 Estructura del repositorio

```
soc-analyst-portfolio/
├── alert-triage/       # Casos de triaje de alertas (SIEM, EDR, SOC Simulator)
├── incident-reports/   # Informes de incidente completos (en construcción)
├── lab-writeups/       # Write-ups de laboratorios
├── templates/          # Plantillas comunes para documentar
└── assets/             # Imágenes del portfolio
```

Cada tipo de documento sigue su plantilla:

- [Triaje de alertas](templates/alert-triage-template.md): resumen → detalles de la alerta → investigación → IOCs → MITRE ATT&CK → **razonamiento** → conclusión → recomendaciones → lecciones aprendidas
- [Informe de incidente](templates/incident-report-template.md): resumen ejecutivo → cronología → IOCs → análisis técnico → impacto → acciones → recomendaciones
- [Write-up de laboratorio](templates/lab-writeup-template.md): objetivo → entorno → metodología → hallazgos → conclusiones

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
- ✅ Hackviser — Certified Cybersecurity Foundations (CORE), diciembre 2026 · [Verificar](https://hackviser.com/verify?id=HV-CORE-SJ8IMQ5L)
- 🎯 **En preparación:** TryHackMe SAL1 → CompTIA Security+

---

## 🇬🇧 English summary

Cybersecurity Engineering student (UNIR, Spain) with **1+ year of 24/7 alarm monitoring experience** (alert triage, false-positive filtering, escalation and incident handling until closure). This repository documents my SOC analyst training: alert triage cases (data exfiltration, phishing, Exchange compromise), lab write-ups and standard templates mapped to MITRE ATT&CK.

**Looking for:** SOC Analyst Tier 1 roles or internships · Valencia region, hybrid or remote · Spanish (native), English (B2), Italian (professional).

---

<sub>Última actualización: diciembre 2026</sub>
