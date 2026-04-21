# Guía para solicitar los datos de APIs y finalizar la configuración de la web

Este documento es una plantilla pensada para enviar al cliente (o a los responsables de cada servicio) y recopilar de una sola vez toda la información necesaria para terminar de configurar e integrar la web de **Kitchco Soluciones**.

> Cómo usarla: copie las secciones que apliquen al proyecto, envíelas por correo o por el canal habitual, y pida que las respondan en el mismo formato. Marque en negrita los campos obligatorios.

---

## 1. Dominio y hosting

- **Dominio principal** (ej. `kitchcosoluciones.com`):
- Subdominios adicionales (ej. `tienda.`, `blog.`, `admin.`):
- Proveedor del dominio (GoDaddy, Namecheap, Hostinger, etc.):
- Usuario y contraseña del panel del dominio, o acceso delegado para gestionar DNS:
- Proveedor de hosting / servidor:
- Usuario y contraseña del panel (cPanel, Plesk, Cloud provider):
- Acceso SSH / SFTP (host, puerto, usuario, clave o contraseña):
- ¿Existe certificado SSL activo? En caso afirmativo, ¿con qué proveedor (Let's Encrypt, Cloudflare, etc.)?

---

## 2. Identidad corporativa y contenido

- Logo en alta resolución (SVG o PNG con fondo transparente).
- Favicon (512x512 px mínimo).
- Paleta de colores corporativos (códigos HEX).
- Tipografías oficiales (nombre y licencia).
- Eslogan / claim.
- Textos legales: Aviso legal, Política de privacidad, Política de cookies, Términos y condiciones.
- Razón social, CIF/NIF/RUT, dirección fiscal y teléfono de contacto.
- Biografía / "sobre nosotros" (150–300 palabras).
- Fotografías del equipo, instalaciones y productos (alta resolución).

---

## 3. Google Workspace / Google Cloud

- **Google Analytics 4** — ID de medición (`G-XXXXXXXXXX`) o acceso de editor a la propiedad.
- **Google Tag Manager** — ID del contenedor (`GTM-XXXXXXX`).
- **Google Search Console** — verificación DNS o acceso como propietario.
- **Google Maps Platform** — API Key con los servicios habilitados: Maps JavaScript API, Places API, Geocoding API. Dominios permitidos (HTTP referrers).
- **Google My Business / Business Profile** — acceso como administrador (para mostrar reseñas, horario y ubicación).
- **reCAPTCHA v3** — Site Key y Secret Key.
- **Google OAuth** (si habrá login con Google) — Client ID y Client Secret, URIs de redirección autorizadas.

---

## 4. Meta (Facebook / Instagram) y otras redes

- **Meta Pixel** — ID del píxel.
- **Meta Conversions API** — Access Token.
- **Facebook Login** — App ID y App Secret, dominios permitidos.
- **Instagram Graph API** — token de larga duración y ID de la cuenta de negocio (para feed en la web).
- **TikTok Pixel** / **LinkedIn Insight Tag** / **Pinterest Tag** (si aplica).
- URLs completas de los perfiles sociales (Facebook, Instagram, LinkedIn, YouTube, TikTok, X/Twitter).

---

## 5. Correo transaccional y SMTP

Necesario para los formularios de contacto, confirmaciones, recuperación de contraseña, etc.

- Proveedor elegido (SendGrid, Mailgun, Amazon SES, Brevo, Postmark, SMTP propio…).
- Host SMTP:
- Puerto (465 / 587):
- Usuario:
- Contraseña o **API Key**:
- Dirección "From" (ej. `no-reply@kitchcosoluciones.com`):
- Dirección "Reply-To":
- Registros **SPF**, **DKIM** y **DMARC** configurados (sí/no).

---

## 6. Email marketing / CRM

- Plataforma (Mailchimp, Brevo, HubSpot, ActiveCampaign, Zoho…).
- **API Key** y **Server Prefix** (cuando aplique).
- ID de la audiencia / lista por defecto.
- ¿Se requiere doble opt-in?
- Integraciones adicionales (ej. Zapier, Make): accesos o webhooks.

---

## 7. Pagos (si la web incluye tienda o reservas)

Para cada pasarela indique credenciales de **test** y **producción**:

### Stripe
- Publishable Key (`pk_live_...` y `pk_test_...`)
- Secret Key (`sk_live_...` y `sk_test_...`)
- Webhook Secret (`whsec_...`)

### PayPal
- Client ID y Secret (modo sandbox y live)
- Correo de la cuenta receptora

### Mercado Pago / Redsys / otros locales
- Public Key / Access Token
- Número de comercio, clave secreta (SHA-256 para Redsys)
- URL de notificación (IPN / webhook)

### Datos fiscales para facturación
- Moneda por defecto, impuestos aplicables (IVA/IGIC), reglas de envío.

---

## 8. Envíos y logística (e-commerce)

- Transportistas contratados (Correos, SEO, MRW, DHL, UPS…).
- **API Key** y credenciales de cada uno.
- Tarifas, zonas y plazos.
- Origen del envío (dirección del almacén).
- Política de devoluciones.

---

## 9. ERP / facturación / stock

- Sistema utilizado (Holded, Odoo, SAP, Sage, FacturaDirecta, Contasol…).
- Endpoint de la API y credenciales (API Key / OAuth).
- ¿Se sincroniza en tiempo real o por lote?
- Mapeo de campos crítico (SKU, precios, stock, clientes).

---

## 10. Reservas / citas (si aplica)

- Herramienta (Calendly, Acuity, Bookly, propio).
- API Key o enlace de integración.
- Horario disponible, duración de cada cita, buffers, zonas horarias.

---

## 11. Chat y soporte

- Plataforma (WhatsApp Business, Intercom, Tawk.to, HubSpot Chat, Zendesk…).
- Número verificado de WhatsApp Business y token de la **Cloud API** (Phone Number ID, Business Account ID, Access Token).
- Widget ID / snippet de instalación.

---

## 12. Analítica adicional y monitoreo

- **Hotjar** / **Microsoft Clarity** — Site ID.
- **Sentry** / **LogRocket** — DSN o token del proyecto.
- **Cloudflare** (si aplica) — email y API Token con permisos de Zone:Edit.
- **Uptime** (Better Stack, UptimeRobot) — opcional.

---

## 13. Cumplimiento legal

- Texto definitivo de la Política de cookies (con categorías: necesarias, analíticas, marketing).
- Proveedor de banner de consentimiento (Cookiebot, Iubenda, propio) + licencia / ID.
- Responsable del tratamiento de datos (nombre + correo del DPO si existe).
- País donde se alojan los datos.

---

## 14. Repositorio y despliegue

- Acceso al repositorio Git (GitHub/GitLab/Bitbucket) con rol de colaborador.
- Variables de entorno de cada entorno (desarrollo, staging, producción) — preferiblemente en un gestor seguro (1Password, Bitwarden, Vault).
- Pipeline de CI/CD: secretos necesarios (tokens de despliegue, claves de firma).

---

## 15. Cronograma y responsables

| Servicio | Responsable | Fecha límite para entregar credenciales |
|----------|-------------|------------------------------------------|
|          |             |                                          |
|          |             |                                          |

---

## Recomendaciones para el envío de credenciales

1. **No enviar contraseñas por correo ni WhatsApp en texto plano.** Utilizar un gestor compartido (1Password, Bitwarden) o enlaces de un solo uso (PrivateBin, onetimesecret.com).
2. Crear usuarios **dedicados** para el equipo técnico con los permisos mínimos necesarios, en lugar de compartir la cuenta del propietario.
3. Al terminar el proyecto, **rotar las claves** que hayan sido compartidas.
4. Guardar copia de toda la documentación entregada en la carpeta segura del proyecto.

---

_Última actualización: 2026-04-21_
