# Caso 003 — Spike of Domain Discovery Commands

**Fecha:** Junio 2026 | **Severidad:** High (en la práctica, crítica) | **Herramienta:** TryHackMe SIEM Simulator
**Veredicto:** ✅ True Positive · Compromiso confirmado · Escalado a L2/IR

## Resumen

Salta una alerta por un pico de comandos de reconocimiento de dominio (`whoami`, `net user`, `Get-ADUser`...) en un servidor Exchange que está en la DMZ. En cuanto miro la cadena de procesos, queda claro que esto **no es actividad de un admin**, es un compromiso real.

## Detalles de la alerta

| Campo | Valor |
|---|---|
| Descripción de la regla | Detecta picos de comandos de descubrimiento de dominio (`whoami`, `net user`, `Get-ADUser`) potencialmente indicativos de compromiso |
| Origen | Host DMZ-MSEXCHANGE-2013 (Windows Server 2012 R2), usuario NT AUTHORITY\SYSTEM |
| Destino | N/A (actividad local del host) |
| Datos adicionales | Comandos: `dir`, `hostname`, `whoami /priv`, `net group "Domain Admins" /domain`, `nltest /dclist:tryhackme.thm` · Proceso: `cmd.exe` ← `revshell.exe` (C:\Users\Public) ← `w3wp.exe` |

## Investigación

- Lo primero que hago es tirar del **árbol de procesos**, y ahí está la clave de todo: `w3wp.exe` (el proceso de IIS/Exchange) tiene como hijo un binario que se llama, literalmente, `revshell.exe`, guardado en `C:\Users\Public\`. Una carpeta pública donde cualquiera puede escribir. Eso ya de entrada huele fatal.
- Luego miro con qué privilegios corre todo esto: **NT AUTHORITY\SYSTEM**, el nivel más alto que hay en Windows. Quien haya entrado tiene el control total del servidor desde el primer segundo.
- Los comandos no son casualidad: `whoami /priv` para ver qué privilegios tiene, `net group "Domain Admins" /domain` para localizar las cuentas más jugosas y `nltest /dclist` para listar los controladores de dominio. Es **reconocimiento de manual**, la fase previa a moverse lateralmente por la red.
- Y el servidor está en la **DMZ**, expuesto a internet. Si lo comprometen ahí, tienen un puente directo hacia la red interna.

## Indicadores (IOCs)

| Tipo | Valor | Valoración |
|---|---|---|
| Host | DMZ-MSEXCHANGE-2013 | Servidor comprometido (expuesto a internet) |
| Archivo | C:\Users\Public\revshell.exe | Reverse shell; pendiente de hash para bloquear y buscar en otros equipos |
| Cadena de procesos | w3wp.exe → revshell.exe → cmd.exe | Ejecución desde el proceso web de Exchange: explotación del servidor |
| Cuenta | NT AUTHORITY\SYSTEM | Privilegios máximos en el host |
| Comandos | whoami /priv · net group "Domain Admins" /domain · nltest /dclist | Reconocimiento del dominio |

## MITRE ATT&CK

| Táctica | Técnica | ID | ¿Confirmada? |
|---|---|---|---|
| Initial Access | Exploit Public-Facing Application | T1190 | Probable (ProxyShell/ProxyLogon) |
| Execution | Command and Scripting Interpreter: Windows Command Shell | T1059.003 | Sí |
| Discovery | System Owner/User Discovery | T1033 | Sí (`whoami`) |
| Discovery | Permission Groups Discovery: Domain Groups | T1069.002 | Sí (`net group "Domain Admins"`) |
| Discovery | Remote System Discovery | T1018 | Sí (`nltest /dclist`) |

## Razonamiento

No hay forma humana de justificar que el proceso de trabajo de IIS de un Exchange lance una **reverse shell desde una carpeta pública** y encima se ponga a buscar Domain Admins. Con solo ver esa cadena de procesos ya tengo evidencia de sobra, no hace falta cruzar más fuentes. El patrón encaja con la **explotación de vulnerabilidades conocidas de Exchange** (tipo ProxyShell/ProxyLogon).

## Conclusión y acción tomada

**Veredicto final:** True Positive. Esto ya no es "sospechoso", es un compromiso confirmado.
**Acción:** Lo escalo a L2/IR con **prioridad máxima**. Hace falta investigación forense, hay que aislar el host ya y quitar el binario, y como el atacante iba a por Domain Admins, el riesgo de que esto escale a todo el dominio es real. Se sale claramente de lo que puedo cerrar yo solo como L1.

## Recomendaciones

- **Contención:** aislar el servidor de la red interna, conservando antes la memoria RAM para el análisis forense; bloquear las conexiones salientes de la reverse shell y vigilar las cuentas de Domain Admins y los controladores de dominio.
- **Erradicación:** identificar la vulnerabilidad explotada, parchear Exchange (o retirarlo de internet si no tiene soporte, como Exchange 2013), eliminar el binario y buscar web shells y otra persistencia.
- **Recuperación:** reinstalar el servidor desde una imagen limpia y resetear las credenciales que pudieran quedar expuestas.
- **Mejora de la detección:** alertar con severidad crítica cuando `w3wp.exe` lance `cmd.exe` o `powershell.exe`, y cuando se ejecuten binarios desde `C:\Users\Public\`.

## Lecciones aprendidas

La **cadena de procesos** (padre → hijo → nieto) es de lo más revelador que hay: un binario con nombre sospechoso colgando de un proceso legítimo como `w3wp.exe` ya es motivo de alarma antes incluso de mirar qué comandos se ejecutaron. Y aprendo también que la **severidad automática (High) se quedó corta**: este caso, en la práctica, era mucho más grave de lo que sugería la etiqueta.

---
*Caso documentado como parte de mi preparación para SOC Analyst L1*
