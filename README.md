# Plantillas n8n para pequeños negocios

Castellano · [Català](#resum-en-català) · [English](#english-summary)

Cinco automatizaciones de [n8n](https://n8n.io) listas para importar, pensadas para negocios locales: peluquerías, clínicas, restaurantes, talleres. Gratis, con licencia MIT, sin credenciales ni datos de nadie dentro. Cada una trae notas adhesivas en castellano que explican cómo configurarla.

Hechas y probadas con n8n 2.21. Si usas una versión anterior a la 2.x, algún nodo puede no existir.

> ¿Prefieres que te la monten? Mira [claumy.com/plantillas-n8n](https://claumy.com/plantillas-n8n).

| # | Plantilla | Qué hace | Servicios |
|---|-----------|----------|-----------|
| 1 | [Recordatorio de cita 24 h antes](plantillas/01-recordatorio-cita-24h.json) | Avisa por email (o WhatsApp) a los clientes con cita mañana | Google Calendar, SMTP, WhatsApp Cloud API (opcional) |
| 2 | [Pedir reseña de Google](plantillas/02-pedir-resena-google.json) | Pide la reseña a los clientes marcados como atendidos en una hoja | Google Sheets, SMTP, WhatsApp Cloud API (opcional) |
| 3 | [Lead de formulario web](plantillas/03-lead-formulario-web.json) | Valida el formulario de tu web, lo guarda en una hoja y te avisa | Google Sheets, SMTP |
| 4 | [Respuesta fuera de horario](plantillas/04-respuesta-fuera-de-horario-whatsapp.json) | Contesta por WhatsApp cuando escriben con el negocio cerrado | WhatsApp Cloud API, SMTP (avisos de fallo) |
| 5 | [Resumen diario de citas](plantillas/05-resumen-diario-citas.json) | Te manda cada mañana la agenda del día | Google Calendar, SMTP |

## Cómo importar una plantilla

1. Descarga el archivo `.json` de la carpeta [`plantillas`](plantillas).
2. En n8n: **Workflows > Create workflow**, menú `...` de arriba a la derecha > **Import from file**.
3. Lee la nota amarilla de arriba a la izquierda (**Cómo funciona / Configuración / Personalización**). Ahí están los pasos exactos de esa plantilla.
4. Pon tus datos en el nodo **Configuración** y crea las credenciales que pida (los nodos con triángulo rojo).
5. Pruébala con **Probar flujo** y datos tuyos. Solo cuando todo vaya bien, actívala.

Por línea de comandos (`n8n import:workflow`) el archivo necesita un campo `id`; la importación desde la interfaz no.

## Dónde ejecutarlas y qué cuesta

Las plantillas son gratis; n8n puede ser gratis o de pago según dónde lo pongas:

- **En la nube de n8n:** desde 20 € al mes con pago anual (precio de diciembre de 2026). No te ocupas del servidor.
- **En tu propio servidor:** la edición Community no paga licencia. Pagas el servidor y alguien tiene que mantenerlo.

Con pocas tareas al mes puede salirte mejor otra herramienta. Aquí comparamos [los precios de n8n, Make y Zapier](https://claumy.com/blog/n8n-vs-make-vs-zapier), y aquí explicamos [qué es n8n](https://claumy.com/blog/que-es-n8n) desde cero.

## Cómo están hechas

Todas siguen el mismo esqueleto, para que sean fáciles de entender y de cambiar:

- Un nodo **Configuración** al principio concentra lo que cambia de un negocio a otro.
- Los datos de entrada se validan y se limpian antes de usarse.
- Cada nodo que habla con un servicio externo tiene salida de error: te llega un email con el motivo y el enlace a la ejecución, y la ejecución queda en rojo.
- Nada se reintenta si podría duplicar un mensaje a un cliente. Solo se reintenta la lectura (calendario, hoja).
- Cada cita, fila, mensaje o contacto se procesa una sola vez (se marca antes de enviar). Ante la duda, no se envía antes que enviar dos veces.
- Si no hay nada que hacer (calendario vacío, hoja sin pendientes), terminan sin error.
- Sin IA: son reglas fijas, así que hacen siempre lo mismo.

## 1. Recordatorio de cita 24 h antes

Cada hora mira tu Google Calendar y avisa a los clientes que tienen cita dentro de unas 24 horas. Reconoce al cliente por el email de los invitados del evento y por un `Teléfono: 600 000 000` en la descripción. Si una cita no tiene forma de contacto, te avisa a ti.

![Recordatorio de cita](docs/capturas/01-recordatorio-cita-24h.png)

```mermaid
flowchart LR
  A[Cada hora] --> B[Configuración] --> C[Buscar citas de mañana] --> D[Preparar recordatorios] --> E{¿Tiene email?}
  E -- sí --> F[Enviar recordatorio por email] --> Z[Registrar resultado]
  E -- no --> G{¿Teléfono y WhatsApp activado?}
  G -- sí --> H[WhatsApp: recordatorio] --> Z
  G -- no --> I[Avisar: cita sin canal de aviso] --> Z
  C -. error .-> X[Avisar al dueño del fallo]
  F -. error .-> X
  X --> S[Marcar ejecución como fallida]
```

Necesitas: Google Calendar (OAuth2) y SMTP. WhatsApp está apagado por defecto: pide una plantilla aprobada por Meta (el texto sugerido está en la nota naranja).

## 2. Pedir reseña de Google tras la visita

Una hoja de Google con tus clientes (`Nombre`, `Email`, `Telefono`, `Atendido`, `ResenaPedida`, `NoMolestar`). Quien atiende escribe SI en `Atendido`; el flujo envía el mensaje con tu enlace de reseña y rellena `ResenaPedida` para no repetirlo. Máximo 20 envíos por ejecución.

![Pedir reseña](docs/capturas/02-pedir-resena-google.png)

```mermaid
flowchart LR
  A[De lunes a sábado, de 10 a 20 h] --> B[Configuración] --> C[Leer clientes de la hoja] --> D[Filtrar pendientes] --> E[Marcar fila como pedida] --> F{¿Canal email?}
  F -- sí --> G[Enviar petición por email] --> Z[Registrar resultado]
  F -- no --> H[WhatsApp: petición de reseña] --> Z
  G -. error .-> M[Marcar fila como ERROR] --> X[Avisar al dueño del fallo] --> S[Marcar ejecución como fallida]
  C -. error .-> X
```

Pide la reseña a todos los clientes, no solo a los contentos: la [política de contenido de Google Maps](https://support.google.com/contributionpolicy/answer/7400114) no permite a los negocios «selectively solicit positive reviews». En [esta guía para pedir reseñas por WhatsApp](https://claumy.com/blog/pedir-resenas-google-whatsapp) hay cinco mensajes para copiar, cuándo mandarlos según el negocio y qué costumbres no permite Google.

## 3. Lead de formulario web a Google Sheets

Un webhook recibe el formulario de tu web, lo valida (nombre, email o teléfono, casilla de privacidad), descarta bots con un campo trampa y repetidos del mismo contacto en 24 horas, guarda el lead en una hoja y te avisa por email. Si no puede guardar en la hoja, te manda los datos por email para que no se pierda. Protege la hoja contra fórmulas inyectadas en los textos. Hay un [formulario de ejemplo](ejemplos/formulario-contacto.html).

![Lead de formulario web](docs/capturas/03-lead-formulario-web.png)

```mermaid
flowchart LR
  A[Formulario web recibido] --> B[Configuración] --> C[Validar y limpiar datos] --> D{¿Lead correcto?}
  D -- no --> R1[Responder 422 / ignorar bots]
  D -- sí --> E[Guardar lead en Google Sheets] --> F[Avisar al dueño] --> R2[Responder 200] --> Z[Registrar resultado]
  E -. error .-> G[Avisar: lead sin guardar, con sus datos] --> R3[Responder 200] --> S[Marcar ejecución como fallida]
  F -. error .-> R3
  G -. error .-> R4[Responder 500] --> S
```

Cambia el `path` del webhook por un texto largo e impredecible y pon tu web en *Allowed Origins*.

## 4. Respuesta automática fuera de horario (WhatsApp)

Cuando alguien escribe a tu número de WhatsApp Business fuera de horario (o en festivo), recibe un mensaje que le dice cuándo le atenderás. No responde dentro del horario, ni dos veces seguidas al mismo cliente (12 horas por defecto), ni dos veces al mismo mensaje. Es texto fijo, sin IA.

![Respuesta fuera de horario](docs/capturas/04-respuesta-fuera-de-horario-whatsapp.png)

```mermaid
flowchart LR
  A[Mensaje de WhatsApp recibido] --> B[Configuración] --> C[Decidir si responder] --> D{¿Hay que responder?}
  D -- sí --> E[Enviar aviso por WhatsApp] --> Z[Registrar resultado]
  D -- no --> F[Fin: no hace falta responder]
  E -. error .-> X[Avisar al dueño del fallo] --> S[Marcar ejecución como fallida]
```

Necesita la **API de WhatsApp Business Cloud** de Meta (no vale la app normal de WhatsApp Business). Desde el 1 de octubre de 2026, cada número tiene 1.000 respuestas gratis al mes y Meta cobra a partir de la 1.001; los avisos de esta plantilla cuentan como respuestas. Pon un método de pago en tu cuenta de Meta: sin él, las que pasen de 1.000 no se entregan. Lo explicamos con un ejemplo en [esta guía de la API de WhatsApp](https://claumy.com/blog/api-oficial-whatsapp-business-pymes), y las tarifas al día están en [la página de Meta](https://developers.facebook.com/docs/whatsapp/pricing).

¿Usas la app de WhatsApp Business en el móvil? No necesitas esta plantilla: la app ya trae un mensaje de ausencia. En [esta guía](https://claumy.com/blog/mensaje-ausencia-whatsapp-business-navidad) está cómo programarlo para las fiestas, con cinco textos para copiar.

## 5. Resumen diario de citas

Cada mañana (7:30, de lunes a sábado) te llega un email con las citas del día ordenadas por hora, con aviso si dos se solapan. Si no hay citas, te lo dice igualmente, así sabes que la automatización sigue viva.

![Resumen diario](docs/capturas/05-resumen-diario-citas.png)

```mermaid
flowchart LR
  A[Cada mañana, de lunes a sábado] --> B[Configuración] --> C[Leer citas de hoy] --> D[Montar resumen del día] --> E[Enviar resumen por email] --> Z[Registrar resultado]
  C -. error .-> X[Avisar al dueño del fallo]
  E -. error .-> X
  X --> S[Marcar ejecución como fallida]
```

## Qué se ha probado y qué no

Con n8n 2.21.0 en un contenedor temporal:

- Las cinco se importan y pasan la validación de parámetros de n8n al activarlas (con credenciales de prueba). En la 4, el registro del webhook en Meta no se puede probar sin una cuenta real.
- Ejecuciones reales con datos de prueba, con el envío de email contra un servidor SMTP local: camino feliz, entrada inválida, lista vacía, duplicados y rama de error.
- En la plantilla 3, peticiones HTTP reales al webhook: 422, 200, duplicado, bot y fallo de Google Sheets.

No se ha probado contra los servicios reales de Google ni de Meta (no hay credenciales en este repositorio): lectura y escritura de Google Calendar y Google Sheets, el disparador y los envíos de WhatsApp. Pruébalas con datos tuyos antes de activarlas. Los nodos de WhatsApp de las plantillas 1 y 2 vienen desactivados.

## Privacidad

Estas plantillas manejan datos personales de tus clientes (nombre, email, teléfono). Eres el responsable del tratamiento: informa de ello en tu política de privacidad, pide consentimiento donde haga falta y ofrece una forma de darse de baja. Las plantillas incluyen una casilla de privacidad (3), una columna `NoMolestar` (2) y un texto de baja en el email de reseña.

## Contribute / Aporta

¿Tienes un flujo que le ahorra trabajo a un negocio, o has encontrado un fallo? En [CONTRIBUTING.md](CONTRIBUTING.md) está cómo aportarlo, y aquí puedes [proponer una plantilla o avisar de un fallo](https://github.com/nezxtia/plantillas-n8n-claumy/issues/new/choose). Cada cambio pasa por un revisor automático que busca claves y datos personales en los `.json`.

*New templates, fixes and translations are welcome, in Spanish or English. Start with [CONTRIBUTING.md](CONTRIBUTING.md#contributing-in-english).*

## Proyectos hermanos

- [n8n-workflow-check](https://github.com/nezxtia/n8n-workflow-check): busca claves, datos personales y nodos frágiles en un flujo de n8n antes de compartirlo.
- [can-i-go-public](https://github.com/nezxtia/can-i-go-public): te dice si puedes hacer público un repositorio, historial incluido.
- [whatsapp-qr-poster](https://github.com/nezxtia/whatsapp-qr-poster): crea un cartel A4 con el QR de tu WhatsApp para el mostrador.
- [small-business-message-templates](https://github.com/nezxtia/small-business-message-templates): mensajes de WhatsApp y email listos para copiar, en castellano, catalán e inglés.

## Quién las hace

[Claumy Agency](https://claumy.com), automatización e IA para pequeños negocios en Barcelona y el Baix Llobregat.

## Licencia

[MIT](LICENSE). Úsalas, cámbialas y compártelas. Se agradece un enlace, pero no es obligatorio. Se entregan tal cual, sin garantía.

---

## Resum en català

Cinc plantilles gratuïtes de [n8n](https://n8n.io) per a petits negocis (perruqueries, clíniques, restaurants, tallers): recordatori de cita 24 h abans, demanar ressenya a Google, lead del formulari web a Google Sheets amb avís al propietari, resposta automàtica fora d'horari per WhatsApp i resum diari de cites. Els textos i les notes adhesives de les plantilles són en castellà, però pots canviar els missatges al node **Configuración**. Importa el `.json` des de *Import from file* i segueix la nota groga de dalt a l'esquerra. Si vols que te les configurem: [claumy.com/plantillas-n8n](https://claumy.com/plantillas-n8n).

## English summary

Five free, import-ready [n8n](https://n8n.io) workflow templates for small local businesses: appointment reminder 24 h ahead (Google Calendar), Google review requests (Google Sheets), website lead form to Google Sheets with owner alert, WhatsApp after-hours auto-reply, and a daily appointments digest. No credentials or personal data inside. Sticky notes and node names are in Spanish; message texts are editable in each workflow's **Configuración** node. Built and tested on n8n 2.21. Import via *Import from file*, then follow the yellow sticky note. Done-for-you setup: [claumy.com/plantillas-n8n](https://claumy.com/plantillas-n8n). Licensed MIT, provided as is.
