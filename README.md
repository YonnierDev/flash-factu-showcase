# Flash Factu

**Facturación electrónica, punto de venta y asistente de citas por WhatsApp con IA, hechos para el comercio en Colombia.**
*Electronic invoicing, point of sale and an AI appointment assistant on WhatsApp, built for small businesses in Colombia.*

Producto propio, diseñado y desarrollado de punta a punta por mí: API, base de datos, colas de trabajo, frontends, despliegue y operación.
*A product of my own, designed and built end to end by me: API, database, job queues, frontends, deployment and operations.*

> Este repositorio es solo documentación. **El código es privado** porque es un producto comercial. / *This repository is documentation only. **The code is private** because it is a commercial product.*

- Sitio / Website: <https://flashfactu.com>
- Demo del POS / POS demo: <https://demo.flashfactu.com>

**Idiomas / Languages:** [Español](#español) · [English](#english)

---

## Español

### Qué es

Dos servicios sobre una misma plataforma:

1. **Facturación electrónica DIAN y punto de venta (POS).** Genera facturas, notas crédito y notas débito en el formato UBL 2.1 de la DIAN, las firma digitalmente (XAdES-BES), incluye el cliente SOAP para enviarlas, genera el PDF y lo entrega por correo. Incluye un POS web para cajas registradoras (búsqueda por código de barras, báscula digital, tres medios de pago, cierre de turno con arqueo) y un módulo de inventario.
2. **Agenda: asistente virtual por WhatsApp.** Atiende a los clientes de un negocio (peluquerías, barberías y similares), responde con la información del negocio y agenda, mueve y cancela citas, con un modelo de IA que redacta pero **nunca decide por sí solo**.

### Estado

Desplegado en un servidor propio desde marzo de 2026, con TLS automático.

**En desarrollo activo:** estoy en proceso de habilitación ante la DIAN y en conversaciones con los primeros clientes, afinando el producto con esa retroalimentación.

### Arquitectura

**Facturación**

```mermaid
flowchart LR
  POS[POS / Admin web] -->|API Key o JWT| API[API Fastify]
  API -->|INSERT factura + auditoría| DB[(PostgreSQL)]
  API -->|encola| Q[[pg-boss]]
  Q --> W1[Construir XML UBL 2.1]
  W1 --> W2[Firmar XAdES-BES]
  W2 --> W3[Enviar a la DIAN SOAP]
  W3 --> W4[Generar PDF]
  W4 --> W5[Enviar por correo]
  W2 -.certificado cifrado.-> R2[(Cloudflare R2)]
  W4 -.documentos.-> R2
```

**Asistente de WhatsApp**

```mermaid
flowchart LR
  WA[WhatsApp del cliente] --> Meta[Meta Cloud API]
  Meta -->|webhook firmado| N8N[n8n]
  N8N -->|contexto, cupo, reglas| DB[(PostgreSQL)]
  N8N -->|texto y herramientas| LLM[Modelo de IA]
  LLM -->|pide una herramienta| N8N
  N8N -->|ejecuta función SQL| DB
  N8N --> Meta
  Meta --> WA
```

### Capturas (datos ficticios)

![Inicio de sesión del POS en modo demo](capturas/pos-login.png)

![Venta en el POS: búsqueda, total, recibido y vuelto](capturas/pos-venta.png)

![Panel de administración: productos de una empresa de prueba](capturas/admin-productos.png)

### Cómo lo construyo

Flash Factu empezó en marzo de 2026, cuando contraté el servidor, compré el dominio y empecé a montar la arquitectura, que sigue mejorando. Lo desarrollo con asistentes de IA para programar: modelos con ventanas de contexto grandes, conectores y MCP, manejo de terminal y git asistido, de forma manual o autónoma. El asistente propone y yo decido: reviso cada cambio y las pruebas lo validan antes de cada despliegue.

### Decisiones técnicas que me importan

**Dinero y datos fiscales**
- Todos los montos son **enteros en centavos**, nunca decimales. La conversión a decimal ocurre solo al generar XML, PDF o respuestas de la API.
- El **consecutivo** de la resolución DIAN se asigna dentro de una transacción con `SELECT ... FOR UPDATE`, nunca en memoria.
- El historial de cambios de estado es **solo de inserción**: cada cambio de una factura escribe su registro de auditoría en la misma transacción.

**Confiabilidad: cinco garantías de idempotencia**
1. Una factura del POS con el mismo identificador externo no se duplica.
2. Si una factura ya se envió a la DIAN, **no se vuelve a enviar jamás**.
3. Un XML ya firmado no se vuelve a firmar (escritura única).
4. Un correo ya intentado no se reenvía.
5. Cada uso de un token de refresco **revoca el anterior** y emite uno nuevo.

Los errores de negocio de la DIAN no se reintentan; los de red sí, con espera creciente.

**Seguridad**
- Claves de la API guardadas solo como hash; el valor real nunca se almacena.
- Tokens de acceso con vencimiento, refresco rotativo obligatorio, límites de peticiones por ruta de autenticación y separación estricta entre credenciales del panel y del POS.
- Certificados y claves cifrados; campos sensibles excluidos de logs y respuestas.

**El asistente de IA: las reglas viven en la base, no en el modelo**
- El modelo solo propone. Las citas se crean **después de que la persona confirma un resumen**, y esa confirmación se valida en la base.
- Una **guarda determinística** en el flujo descarta confirmaciones viejas o ajenas que el modelo pueda inventar.
- El **cupo de mensajes** se reserva de forma atómica en la base antes de llamar al modelo, así que dos mensajes simultáneos no pueden pasar el límite.
- **Los datos de salud no llegan al modelo ni se guardan**: se detectan antes y se reemplazan por un aviso.
- Privacidad por diseño: el texto de los mensajes se borra a los 30 días, y los datos de un negocio que termina se anonimizan a los 30 días.

### Pruebas

- Pruebas de **86 reglas** de negocio en SQL, que corren en una base desechable.
- **18 pruebas de migración** (aplicar, revertir y volver a aplicar cada cambio de esquema).
- Una prueba de **concurrencia** para el tope atómico.
- **29 escenarios de conversación** contra el modelo real, para detectar regresiones del asistente.

### Tecnologías

Node.js 22 · TypeScript (strict) · Fastify · Prisma · PostgreSQL 16 · pg-boss · React 18 y 19 · Vite · Tailwind · Puppeteer · xmldsigjs · Docker Compose · Caddy · Hetzner · Cloudflare R2 · Resend · n8n · OpenAI · Meta WhatsApp Cloud API

### Qué demuestra este proyecto

Diseño de sistemas con requisitos regulatorios, integridad de datos, trabajo asíncrono, seguridad y privacidad, integración con APIs externas, uso responsable de IA, pruebas, despliegue y operación de un producto real.

---

## English

### What it is

Two services on one platform:

1. **Colombian e-invoicing (DIAN) and point of sale.** It generates invoices, credit notes and debit notes in the tax authority's UBL 2.1 format, signs them digitally (XAdES-BES), includes the SOAP client to submit them, builds the PDF and emails it. It includes a web POS for cash registers (barcode search, digital scale, three payment methods, shift close with cash count) and an inventory module.
2. **Agenda: a WhatsApp virtual assistant.** It serves a business's customers (hair salons, barbershops and similar), answers with the business's own information and books, moves and cancels appointments. An AI model writes the replies but **never decides on its own**.

### Status

Deployed on my own server since March 2026, with automatic TLS.

**Under active development:** I am going through the DIAN enablement process and talking with the first customers, refining the product with their feedback.

### Architecture

See the two diagrams in the Spanish section above: the invoicing pipeline (API, job queue, XML, signature, DIAN, PDF, email) and the WhatsApp flow (Meta webhook, n8n, PostgreSQL, language model).

### Screenshots (fictional data)

![POS login in demo mode](capturas/pos-login.png)

![A sale in the POS: search, total, amount received and change](capturas/pos-venta.png)

![Admin panel: products of a test company](capturas/admin-productos.png)

### How I build it

Flash Factu started in March 2026, when I got the server, bought the domain and began setting up the architecture, which keeps improving. I develop it with AI coding assistants: large-context models, connectors and MCP, terminal access and assisted git, in manual or autonomous mode. The assistant proposes and I decide: I review every change and tests validate it before every deployment.

### Engineering decisions I care about

**Money and tax data**
- All amounts are **integers in cents**, never floats. Conversion to decimals happens only when generating XML, PDFs or API responses.
- The tax **invoice number sequence** is assigned inside a transaction using `SELECT ... FOR UPDATE`, never in memory.
- Status history is **insert-only**: every invoice state change writes its audit record in the same transaction.

**Reliability: five idempotency guarantees**
1. A POS invoice with the same external id is never duplicated.
2. An invoice already sent to the tax authority is **never sent again**.
3. An XML that is already signed is never re-signed (write-once).
4. An email that was already attempted is never resent.
5. Every use of a refresh token **revokes the previous one** and issues a new one.

Business errors from the tax authority are not retried; network errors are, with growing backoff.

**Security**
- API keys are stored only as hashes; the real key is never stored.
- Expiring access tokens, mandatory refresh-token rotation, per-route rate limits on authentication, and strict separation between admin and POS credentials.
- Certificates and keys are encrypted; sensitive fields are excluded from logs and responses.

**The AI assistant: rules live in the database, not in the model**
- The model only proposes. Appointments are created **after the person confirms a summary**, and that confirmation is validated in the database.
- A **deterministic guard** in the workflow drops stale or foreign confirmations the model might invent.
- The **message quota** is reserved atomically in the database before calling the model, so two simultaneous messages cannot exceed the limit.
- **Health data never reaches the model and is not stored**: it is detected first and replaced with a notice.
- Privacy by design: message text is deleted after 30 days, and a business's data is anonymized 30 days after it ends the service.

### Testing

- **86 business-rule tests** in SQL, run against a disposable database.
- **18 migration tests** (apply, roll back and re-apply every schema change).
- A **concurrency test** for the atomic quota.
- **29 conversation scenarios** against the real model to catch assistant regressions.

### Tech stack

Node.js 22 · TypeScript (strict) · Fastify · Prisma · PostgreSQL 16 · pg-boss · React 18 and 19 · Vite · Tailwind · Puppeteer · xmldsigjs · Docker Compose · Caddy · Hetzner · Cloudflare R2 · Resend · n8n · OpenAI · Meta WhatsApp Cloud API

### What this project shows

Designing systems under regulatory requirements, data integrity, asynchronous work, security and privacy, external API integrations, responsible use of AI, testing, deployment and running a real product.

---

**Autor / Author:** Yonnier León · Desarrollador full stack / Full stack developer · Popayán, Colombia · [LinkedIn](https://www.linkedin.com/in/yonnier-leon-984305223/) · [GitHub](https://github.com/YonnierDev)
