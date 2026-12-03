# Legajo de Hallazgos — Auditoría Web

**Seguridad y Auditoría Informática**
**Caso: (OWASP Juice Shop)**

> **Instrucciones:** por cada prueba que realizaste, llena un hallazgo. En "Evidencia" describe con tus palabras qué hiciste y qué resultado viste (puedes pegar el texto del resultado).

---

## 1. Ficha del equipo

| Campo | Detalle |
| --- | --- |
| Nombres y Apellidos | Emerson Angel Pacho Velasquez |
| Sistema auditado | Juice Shop (empresa simulada Cóndor Andino S.A.C.) |
| Fecha de la prueba | 03/12/2026 |
| Entorno (URL) | http://localhost:3000 |

---

## 2. Resumen de hallazgos

*(Completa esta tabla al final.)*

| # | Hallazgo | OWASP | STRIDE | Severidad |
| --- | --- | --- | --- | --- |
| 1 | Inyección SQL en login | A03 Inyección | Spoofing | Crítica |
| 2 | Vista de usuarios en panel admin | A01 Control de acceso roto | Information Disclosure | Alta |
| 3 | XSS en buscador | A03 Inyección | Tampering | Alta  |
| 4 | Documento confidencial en /ftp |A05 Configuración incorrecta  |Information Disclosure  |Alta  |
| 5 | API /api/products expuesta | A01 Control de acceso roto | Information Disclosure | Media |
| 6 | Preguntas de seguridad débiles | A07 Fallas de autenticación | Spoofing | Alta |

---

## 3. Ejemplo resuelto (modelo)

### Hallazgo N° 1: 

**Prueba realizada:** En el campo del login se ingreso a través de 'OR 1=1-- y en contraseña cualquier valor

**Evidencia (lo que observamos):** El sistema concedió el acceso como administrador sin credenciales

| Elemento | Descripción |
| --- | --- |
| **Condición** | Se entra con 'OR 1=1-- sin credenciales validas |
| **Criterio** | Inyeccion (Inyection), debe usar consultas parametrizadas |
| **Causa** | La entrada del ususario permite concatenar dentro de la consulta SQL |
| **Efecto** | Acceso no autorizado como administrador |
| **Recomendación** | Usar consultas parametrizadas y validación de entradas |

---

## 4. Tus hallazgos (llena uno por cada prueba)

### Hallazgo N° 2 : vista de usuarios panel administrador

**Prueba realizada:** Con las sesión e admin se ingresó a localhost:3000/#/administration

**Evidencia (lo que observamos):** Se mostró la lista de usuarios registrados con sus correos

| Elemento | Descripción |
| --- | --- |
| **Condición** | El panel de admin muestra los datos de todos los usuarios |
| **Criterio** | Control de acceso rot, el acceso debe validarse en el servidor |
| **Causa** | La ruta solo está oculta y no hay control de rol robusto |
| **Efecto** | Exposición de datos eprsonales |
| **Recomendación** | Validar el rol en el backend y usar MFA para los administradores |

### Hallazgo N° 3 : XSS en buscador

**Prueba realizada:** En el buscador se ingresó <iframe src="javascript:alert(xss)">.

**Evidencia (lo que observamos):** Se ejecuto la alerta y apareció el mensaje "DOM XSS" resuelto.

| Elemento | Descripción |
| --- | --- |
| **Condición** | El buscador ejecuta el codigo que ingresa el usuario |
| **Criterio** | Inyección (XSS), la salida debe sanitizarse   |
| **Causa** | El texto de búsqueda se inserta en la página sin filtrar |
| **Efecto** | Robo de sesión o redirección a sitios maliciosos |
| **Recomendación** | Sanitizar y codificar la salida, y aplicar una política CSP |

### Hallazgo N° 4 : Documento confidencial en /ftp

**Prueba realizada:** Se abrió localhost:3000/robots.txt y luego la ruta /ftp.

**Evidencia (lo que observamos):** obots.txt mostraba Disallow: /ftp, y en esa ruta se abrió un documento confidencial.

| Elemento | Descripción |
| --- | --- |
| **Condición** | Hay archivos internos accesibles sin autenticación |
| **Criterio** | Configuración incorrecta, no se deben exponer directorios |
| **Causa** | robots.txt revela la ruta y el listado de directorios está activo |
| **Efecto** | Fuga de documentos confidenciales de la empresa |
| **Recomendación** | Retirar los archivos sensibles y desactivar el listado de directorios |

### Hallazgo N° 5 : API /api/products expuesta

**Prueba realizada:** Se accedió a localhost:3000/api/products sin iniciar sesión.

**Evidencia (lo que observamos):** Se mostró en JSON todo el catálogo con campos internos (deluxePrice, deletedAt).

| Elemento | Descripción |
| --- | --- |
| **Condición** | La API entrega datos internos sin autenticación |
| **Criterio** | Control de acceso roto, se debe exponer solo lo necesario |
| **Causa** | El backend devuelve el registro completo de la base de datos |
| **Efecto** | El atacante conoce la estructura interna del sistema |
| **Recomendación** | Filtrar los campos de respuesta y proteger los endpoints con autenticación |

### Hallazgo N° 6 : Preguntas de seguridad débiles

**Prueba realizada:** En "Forgot Password" se ingresaron los correos bender@, ciso@ y support@juice-sh.op.

**Evidencia (lo que observamos):** El sistema mostró la pregunta de seguridad de cada usuario (ej. "Name of your favorite pet?").

| Elemento | Descripción |
| --- | --- |
| **Condición** | La contraseña se puede cambiar respondiendo una pregunta fácil |
| **Criterio** | Fallas de autenticación, la recuperación debe ser segura |
| **Causa** | Se usan preguntas adivinables como único factor |
| **Efecto** | Robo de cuentas, acceso ilícito (Ley 30096) |
| **Recomendación** | Recuperar la contraseña con un enlace al correo y usar MFA |

---

## 5. Lista de cotejo (antes de entregar)

- [ ] Cada hallazgo describe en texto la prueba y lo que se observó
- [ ] Cada hallazgo está clasificado en una categoría OWASP
- [ ] Cada hallazgo tiene una recomendación concreta (un control)
- [ ] Se completó la tabla resumen con la severidad de cada uno
- [ ] Se menciona al menos una implicancia legal (Ley 29733 o 30096)
