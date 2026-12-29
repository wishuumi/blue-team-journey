# Caso 02: Phishing con factura falsa (simulado)

> Caso de práctica con empresa, usuarios, dominios y registros ficticios, resuelto con guía. Los enlaces, dominios sospechosos e IP están escritos con `hxxp` y `[.]` para que no se puedan abrir por accidente.

## Resumen

El 28 de diciembre de 2026, el buzón compartido de cuentas por pagar de Café Los Altos recibió un correo con una factura falsa. Se hacía pasar por el proveedor Monte Azul y pedía ingresar con el correo y la contraseña de trabajo para evitar la suspensión de entregas.

Dos usuarios abrieron el enlace: `marta.l` y `jorge.p`. Marta envió datos a la página falsa; de Jorge solo hay evidencia de que la abrió.

- **Veredicto:** malicioso (phishing para robar credenciales)
- **Severidad:** alta, porque es probable que la contraseña de Marta esté comprometida

## Evidencia

| Elemento | Hallazgo | Por qué importa |
|---|---|---|
| Remitente | `avisos@monteazul-facturas[.]example` | El dominio real del proveedor es `monteazul.example` |
| Reply-To | `cobros.monteazul@correo-libre[.]example` | Las respuestas irían a una dirección ajena al proveedor |
| Enlace | Muestra `portal.monteazul.example`, pero lleva a `hxxp://portal.monteazul-facturas[.]example/acceso?doc=88213` | El texto visible oculta el destino real |
| SPF | `pass` | Solo indica que el servidor estaba autorizado por el dominio sospechoso, no que pertenezca a Monte Azul |
| DKIM | `none` | No hay firma que permita verificar el mensaje |
| DMARC | `none` | El dominio remitente no tiene una política DMARC que aplicar |

**Tácticas de ingeniería social:**

- Urgencia: pagar antes de las 12:00 del mismo día
- Amenaza: suspensión de entregas
- Aislamiento: dice que no atienden llamadas, lo que dificulta verificar por otro canal

## Línea de tiempo (hora de Guatemala)

El registro de navegación está en UTC; se restaron 6 horas.

| Hora | Evento |
|---|---|
| 8:12:05 | El servidor de correo recibe el mensaje desde `203.0.113[.]77` |
| 8:12:08 | El mensaje llega al servidor de buzones |
| 8:19:44 | `marta.l` abre la página falsa (`GET`) |
| 8:20:35 | `marta.l` envía un formulario (`POST`, 618 bytes); la página responde con una redirección (`302`) |
| 8:20:36 | `marta.l` aparece en el portal real de Monte Azul |
| 8:41:13 | `jorge.p` abre la página falsa (`GET`) |
| 8:42:40 | `jorge.p` entra al portal real de Monte Azul |
| 9:00 | Marta reporta el correo al SOC |

## Alcance

| Usuario | Comprobado | Deducción o pendiente |
|---|---|---|
| `marta.l` (10.20.4.18) | Abrió la página, envió datos y un segundo después estaba en el portal real | Es muy probable que enviara su contraseña, pero el registro no muestra el contenido. Falta confirmar qué escribió y si usa esa contraseña en otros servicios |
| `jorge.p` (10.20.4.31) | Abrió la página; no hay registro de que enviara datos | Falta confirmar con él qué hizo |

La redirección al portal real probablemente buscaba no levantar sospechas, y explicaría por qué Marta dijo que "no le apareció nada".

**Límite del análisis:** no se contó con registros de inicio de sesión, así que no se sabe si el atacante llegó a usar alguna cuenta.

## Respuesta recomendada

**1. Contener**
- Cambiar la contraseña de Marta y cerrar todas sus sesiones abiertas
- Bloquear el dominio `monteazul-facturas[.]example` y la IP `203.0.113[.]77`
- Retirar el correo del buzón compartido y avisar a quienes lo usan

**2. Investigar**
- Preguntar a Marta qué datos ingresó y si reutiliza esa contraseña
- Hablar con Jorge; cambiar su contraseña si ingresó datos o como precaución
- Revisar los inicios de sesión de Marta desde las 8:20:35: ubicaciones o dispositivos nuevos y reglas de reenvío creadas en su correo
- Buscar si otros buzones recibieron el mismo mensaje

**3. Prevenir**
- Activar la autenticación multifactor (MFA)
- Marcar los correos externos y alertar sobre dominios parecidos a los de proveedores
- Capacitar al personal para reconocer enlaces sospechosos
- Verificar cobros urgentes llamando a un número ya conocido, nunca al que venga en el correo
- Avisar al proveedor real de que están usando su nombre

## Indicadores de compromiso (IOC)

| Tipo | Valor |
|---|---|
| Dominio | `monteazul-facturas[.]example` |
| URL | `hxxp://portal.monteazul-facturas[.]example/acceso?doc=88213` |
| IP | `203.0.113[.]77` |
| Remitente | `avisos@monteazul-facturas[.]example` |
| Reply-To | `cobros.monteazul@correo-libre[.]example` |

## Qué aprendí

- A leer las cabeceras de un correo y un archivo `.eml` manualmente
- Que un SPF `pass` no hace confiable un correo: solo verifica que el servidor puede enviar en nombre de ese dominio, no que el dominio pertenezca a la empresa que dice ser
- A distinguir entre lo que la evidencia comprueba y lo que solo puedo deducir
