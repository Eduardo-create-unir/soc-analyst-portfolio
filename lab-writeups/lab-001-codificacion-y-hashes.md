# Lab 001 — Codificación de datos y funciones hash

**Fecha:** Diciembre 2026 | **Plataforma:** Hackviser (formación CORE) | **Categoría:** SOC / Análisis forense

## Objetivo

Identificar a simple vista y decodificar los esquemas de codificación más habituales (ASCII, binario, hexadecimal, URL, Quoted-Printable, entidades HTML, Base64, Base32 y Uuencode), y diferenciar la **codificación** (reversible, sin clave) de los **hashes** (unidireccionales). Son conocimientos básicos para el triaje: los atacantes usan la codificación para ocultar comandos y cargas, y los hashes son la base para identificar malware.

## Entorno

| Componente | Detalle |
|---|---|
| Sistema | Kali Linux (terminal) |
| Herramientas usadas | `xxd`, `base64`, `base32`, `uudecode`, `md5sum`, `sha1sum`, Python 3, CyberChef |

## Metodología

### 1. Identificación visual

Antes de decodificar, hay que reconocer el esquema por su aspecto:

| Esquema | Pista visual | Ejemplo |
|---|---|---|
| ASCII decimal | Números del 32 al 126 separados por espacios | `83 116 97 114` |
| Binario | Bloques de 8 bits; las letras empiezan por `010` / `011` | `01000111 01101001` |
| Hexadecimal | Cadena de longitud par con `0-9` y `A-F` | `546865...` |
| URL encoding | `%` + 2 dígitos hex | `%54%68%65` |
| Quoted-Printable | `=` + 2 dígitos hex (correo MIME) | `=54=68=65` |
| Entidades HTML | `&#NNN;` o `&#xHH;` | `&#70;&#105;` |
| Base64 | Mayúsculas, minúsculas, dígitos, `+` y `/`; puede acabar en `=` o `==` | `TW9uYUxp...` |
| Base32 | Solo mayúsculas y dígitos del 2 al 7; mucho relleno `=` | `KRUGKUDF...======` |
| Uuencode | Cabecera `begin 0744 archivo`, termina en `` ` `` y `end` | `begin 0744 ...` |
| MD5 / SHA-1 | 32 / 40 caracteres hexadecimales fijos | `8dbdda48...` |

### 2. Decodificación

Cada ejercicio se resolvió primero a mano, para entender el mecanismo, y después se verificó en la terminal:

```bash
echo -n "546865..." | xxd -r -p                    # Hexadecimal
echo -n "TW9uYUxpc2FEYVZpbmNp" | base64 -d          # Base64
echo -n "KRUGKUDF...======" | base32 -d             # Base32
python3 -c "import urllib.parse; print(urllib.parse.unquote('%54%68%65'))"   # URL
uudecode archivo.uu                                 # Uuencode
```

Mecanismos clave:

- **Hexadecimal:** cada par `XY` vale `(X × 16) + Y`. Por ejemplo, `4F` = 4×16 + 15 = 79, que es `O`.
- **Binario:** se suman los pesos 128, 64, 32, 16, 8, 4, 2, 1 de cada bit a 1. Por ejemplo, `01000111` = 64 + 4 + 2 + 1 = 71, que es `G`.
- **Base64:** cada bloque de 3 bytes (24 bits) se convierte en 4 caracteres de 6 bits.
- **Base32:** cada bloque de 5 bytes (40 bits) se convierte en 8 caracteres de 5 bits.
- **Uuencode:** el primer carácter de la línea indica su longitud (código ASCII − 32).

### 3. Resultados

| Esquema | Entrada (resumida) | Resultado |
|---|---|---|
| ASCII | `83 116 97 114 114 121...` | `StarryNightVanGogh` |
| Binario | `01000111 01101001...` | `GirlWithAPearlEarringVermeer` |
| Hexadecimal | `54686542697274684F66...` | `TheBirthOfVenusBotticelli` |
| URL encoding | `%54%68%65%53%63...` | `TheScreamMunch` |
| Quoted-Printable | `=54=68=65=4E=69...` | `TheNightWatchRembrandt` |
| Entidades HTML | `&#70;&#105;&#115;...` | `FishermenAtSeaTurner` |
| Base64 | `TW9uYUxpc2FEYVZpbmNp` | `MonaLisaDaVinci` |
| Base32 | `KRUGKUDFOJZWS43U...` | `ThePersistenceOfMemoryDali` |
| Uuencode | `,5&AE2VES<TML:6UT` | `TheKissKlimt` |
| MD5 | `8dbdda48fb8748d6746f1965824e966a` | `simple` |
| SHA-1 | `7610bae85f2b530654cc716772f1fe653373e892` | `leonardo` |

Los hashes no se «decodifican»: se identificó el texto original calculando el hash de los candidatos y comparándolo (`echo -n "simple" | md5sum`), igual que en un ataque de diccionario.

## Hallazgos clave

- **La codificación no es cifrado.** Cualquiera puede revertirla sin clave, así que no protege nada; solo cambia el formato.
- **Un hash es unidireccional y de longitud fija.** Su longitud permite identificar el algoritmo: 32 caracteres hex es MD5, 40 es SHA-1 y 64 es SHA-256.
- **MD5 y SHA-1 están rotos** frente a colisiones. Para identificar archivos se usa SHA-256, y para contraseñas, hashes lentos con sal (bcrypt, Argon2).

## Conclusiones: aplicación en un SOC

| Dónde aparece en una alerta | Qué hacer como analista N1 |
|---|---|
| `powershell -enc JABjAGwA...` en el EDR | Decodificar el **Base64** (en UTF-16LE) para ver el comando real |
| `%27%20OR%201%3D1` en los logs del WAF o del proxy | Decodificar el **URL encoding**: es un intento de SQL injection (`' OR 1=1`) |
| `&#60;script&#62;` en una petición web | **Entidades HTML** usadas para evadir filtros de XSS |
| Cuerpo de correo con `=3D` y `=20` | **Quoted-Printable**: decodificar antes de analizar enlaces y texto de phishing |
| Cadenas hex largas en scripts o en el tráfico | Posible payload o shellcode ofuscado |
| Hash de un adjunto o ejecutable | Buscar el **SHA-256** en VirusTotal y añadirlo como IOC |

**Herramienta recomendada:** CyberChef (operaciones *From Base64*, *URL Decode*, *From Hex* y la opción *Magic* para detección automática).

---
*Laboratorio documentado como parte de mi preparación para SOC Analyst L1*
