# Caso XXX — [Nombre de la alerta]

**Fecha:** [Mes Año] | **Severidad:** [Critical/High/Medium/Low] | **Herramienta:** [TryHackMe SOC Simulator / SIEM / etc.]
**Veredicto:** [True Positive / False Positive]

## Resumen

[1-2 frases describiendo qué disparó la alerta y de qué trata]

## Detalles de la alerta

| Campo | Valor |
|---|---|
| Descripción de la regla | [qué detecta la regla] |
| Origen | [IP / usuario / dispositivo] |
| Destino | [IP / dominio] |
| Datos adicionales | [volumen de datos, timestamps, protocolo, etc.] |

## Investigación

[Qué pasos seguiste para investigar: qué consultaste, qué herramientas usaste, qué patrones buscaste]

- Punto de investigación 1
- Punto de investigación 2
- Punto de investigación 3

## Indicadores (IOCs)

| Tipo | Valor | Reputación / Fuente |
|---|---|---|
| IP | [x.x.x[.]x] | [VirusTotal, AbuseIPDB…] |
| Dominio | [ejemplo[.]com] | |
| Hash | [sha256] | |

> Escribe los IOCs desactivados (`[.]`, `hxxp`) para que no se conviertan en enlaces. Si el veredicto es falso positivo, indica que no hay IOCs maliciosos.

## MITRE ATT&CK

| Táctica | Técnica | ID | ¿Confirmada? |
|---|---|---|---|
| [ej. Initial Access] | [ej. Phishing: Spearphishing Link] | [T1566.002] | [Sí / Descartada] |

## Razonamiento

[Por qué llegaste a la conclusión de true/false positive. Esta es la parte más importante — explica el "por qué", no solo el "qué"]

## Conclusión y acción tomada

**Veredicto final:** [True Positive / False Positive]
**Acción:** [Escalado a L2 / Cerrado / Bloqueo de IP / etc.]

## Recomendaciones

- **Contención:** [bloquear dominio/IP, aislar host, resetear credenciales… o "no aplica"]
- **Mejora de la detección:** [ajuste de la regla, exclusiones justificadas, nuevas fuentes de log]

## Lecciones aprendidas

[Qué aprendiste de este caso, qué harías diferente, qué indicador fue clave para la decisión]

---
*Caso documentado como parte de mi preparación para SOC Analyst L1*
