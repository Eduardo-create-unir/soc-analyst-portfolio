# Caso 004 — SOC Simulator: Phishing Scenario (TryHackMe)

**Fecha:** Julio 2026 | **Plataforma:** TryHackMe — SOC Simulator | **Rol:** Analista SOC L1 (Alert Triage)
**Resultado:** ✅ Victory — Security breach prevented · 3/4 clasificaciones correctas

---

## 📋 Resumen del escenario

Escenario de triaje de alertas centrado en un ataque de **phishing** con enlace externo sospechoso, combinado con una alerta de firewall por acceso a una URL en lista negra. El objetivo era clasificar correctamente cada alerta como verdadero o falso positivo, priorizando por severidad y tiempo de respuesta.

## 📊 Métricas obtenidas

| Métrica | Resultado |
|---|---|
| Alertas cerradas | 4 |
| Tiempo medio de resolución (MTTR) | 3 minutos |
| Dwell time medio | 5 minutos |
| Clasificaciones correctas | 3 / 4 |
| Resultado final | Victory (breach prevented) |

## 🔍 Alertas investigadas

| ID | Regla de alerta | Severidad | Tipo | Tiempo resolución | Clasificación |
|---|---|---|---|---|---|
| 8815 | Inbound Email Containing Suspicious External Link | Medium | Phishing | 3.52 min | ✅ Correct |
| 8814 | Inbound Email Containing Suspicious External Link | Medium | Phishing | 3.23 min | ❌ Incorrect |
| 8817 | Inbound Email Containing Suspicious External Link | Medium | Phishing | 2.90 min | ✅ Correct |
| 8816 | Access to Blacklisted External URL Blocked by Firewall | High | Firewall | 2.55 min | ✅ Correct |

## Metodología aplicada en las alertas correctas (8815, 8816, 8817)

- **Revisión de cabeceras del correo y del dominio del enlace externo** para identificar indicadores de phishing: dominio recién registrado, discrepancia entre remitente y dominio del enlace, ausencia de SPF/DKIM/DMARC válidos.
- **Correlación con la alerta de firewall (ID 8816)**, que confirmó el bloqueo del acceso a la URL maliciosa y reforzó la clasificación como verdadero positivo.
- **Priorización de la alerta de severidad High (8816)** sobre las de severidad Medium, alineado con el proceso estándar de triaje en un SOC.

## Indicadores revisados

| Tipo | Qué se comprobó | Fuente |
|---|---|---|
| Dominio del enlace | Antigüedad del registro y coincidencia con el dominio del remitente | Cabeceras del correo, WHOIS |
| Autenticación del correo | Resultado de SPF, DKIM y DMARC | Cabeceras del correo |
| URL | Presencia en listas negras y acceso bloqueado | Firewall (alerta 8816) |

## MITRE ATT&CK

| Táctica | Técnica | ID | ¿Confirmada? |
|---|---|---|---|
| Initial Access | Phishing: Spearphishing Link | T1566.002 | Sí |
| Execution | User Execution: Malicious Link | T1204.001 | Intento (el usuario accedió a la URL, pero el firewall lo bloqueó) |

## Recomendaciones

- **Contención:** retirar los correos maliciosos de todos los buzones afectados, bloquear el dominio en el gateway de correo y en el proxy, y confirmar con el usuario que hizo clic que no introdujo credenciales.
- **Mejora de la detección:** correlacionar automáticamente las alertas de correo con las del firewall y el proxy para el mismo usuario y dominio, de forma que el caso completo llegue agrupado al analista.

## Lección aprendida

Una de las cuatro alertas (ID 8814) la clasifiqué mal. Me sirvió para reforzar que **no hay que generalizar el patrón de las alertas repetidas**: que salte la misma regla no siempre implica el mismo veredicto. Hay que validar cada indicador de forma individual antes de aplicar una conclusión que ya usé en una alerta parecida.

## 🎯 Progresión

Escenario superado, con desbloqueo del siguiente módulo:

> **Execution: T1204.** Investigación de la técnica **T1204.002 (User Execution: Malicious File)**, para determinar si la actividad observada es benigna o maliciosa.

## 🧠 Habilidades demostradas

- Triaje y priorización de alertas por severidad (SOC L1)
- Análisis de indicadores de phishing (email + URL)
- Correlación de eventos entre distintas fuentes (email gateway + firewall)
- Gestión de tiempos de resolución (MTTR) y dwell time
- Aprendizaje iterativo a partir de errores de clasificación

---
*Caso documentado como parte de mi preparación para SOC Analyst L1*
