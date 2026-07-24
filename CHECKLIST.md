# Checklist de lanzamiento · WordPress headless + front Astro

Todo lo que hay que tener listo **antes** de decir "está en producción".
Sale de un despliegue real (Hostinger + Vercel + Cloudflare + Resend), así que cada
fase lleva su **verificación** y las **trampas** en las que se pierde una hora.

Sustituye `tudominio.com` por el tuyo. Convención de subdominios:

```
tudominio.com       → Vercel      (front Astro, público)
cms.tudominio.com   → Hostinger   (WordPress, privado)
```

---

## Fase 0 · Decisiones previas
- [ ] **Dominio** comprado (da igual dónde: el registrador no ata el hosting).
- [ ] **Hosting PHP** para WordPress (Hostinger, Kinsta, un VPS…).
- [ ] Cuentas creadas: **Cloudflare** (DNS gratis), **Vercel** (front), **Resend** (email).
- [ ] Decidido el **subdominio del CMS** (`cms.`) y la **ruta secreta de login**.

> **Regla de oro:** el WordPress nunca es la web pública. Es el panel de edición.

## Fase 1 · DNS centralizado en Cloudflare
- [ ] Añadir el dominio en Cloudflare (plan gratis) y dejar que importe los registros.
- [ ] En el **registrador**, cambiar los *nameservers* por los 2 de Cloudflare.
- [ ] Esperar a que el dominio salga como **Active**.

⚠️ **Trampa:** si Cloudflare importó un registro, **edítalo** — no añadas uno nuevo o dará
conflicto. Los registros de Vercel y de email van en **DNS only** (nube gris), no proxied.

**Verifica:** `dig NS tudominio.com +short` → devuelve los de Cloudflare.

## Fase 2 · WordPress en el hosting
- [ ] Instalar WordPress y servirlo en `cms.tudominio.com`.
- [ ] En **Cloudflare → DNS**: registro **A** `cms` → **IP del hosting** (DNS only).
- [ ] Desplegar los **mu-plugins** en `wp-content/mu-plugins/` (SFTP o Git deploy).
- [ ] **Sin tema propio y sin plugins** más allá de lo imprescindible.

**Verifica:** `curl -s https://cms.tudominio.com/wp-json/ | head -c 200` → devuelve JSON.

## Fase 3 · Constantes en `wp-config.php`
Entre `/* Add any custom values... */` y `/* That's all, stop editing! */`:

```php
define( 'ESPECTACULAR_FRONT_URL',    'https://tudominio.com' );  // guardián headless
define( 'ESPECTACULAR_FRONT_ORIGIN', 'https://tudominio.com' );  // CORS (lista separada por comas)
define( 'WPWOW_LOGIN_SLUG',          'ruta-secreta' );            // oculta el login
define( 'ESPECTACULAR_RESEND_KEY',   're_xxx' );
define( 'ESPECTACULAR_MAIL_FROM',    'Tu web <hola@tudominio.com>' );
define( 'ESPECTACULAR_MAIL_TO',      'tucorreo@gmail.com' );
define( 'ESPECTACULAR_TURNSTILE_SECRET', '0x_xxx' );
```

💡 En `ESPECTACULAR_FRONT_ORIGIN` incluye también la URL de *preview* de Vercel si vas a
probar el formulario desde ahí.

## Fase 4 · Migrar el contenido
- [ ] En **local**: Herramientas → **Exportar** → *Todo el contenido* (XML).
- [ ] En **producción**: Herramientas → **Importar** → WordPress → subir el XML.
- [ ] Reasignar el autor y marcar *descargar e importar archivos adjuntos*.

⚠️ **Trampa (clásica):** si importas antes de subir los mu-plugins → **"Invalid post type"**
en los tipos a medida (FAQ, eventos…). Sube los mu-plugins **primero**; luego reimporta el
mismo XML: se salta los duplicados y mete los que faltaban.

⚠️ **Trampa:** el **título y la descripción del sitio** son *opciones*, no contenido: **no
viajan** en el XML. Ponlos a mano en Ajustes → Generales (o fíjalos en el front).

## Fase 5 · Blindar el WordPress
- [ ] **Guardián headless** activo: todo el frontend de WP redirige (301) al front real.
- [ ] `noindex` + `robots.txt` con `Disallow: /` en el CMS.
- [ ] **Login oculto** en la ruta secreta; `wp-login.php` y `wp-admin` bloqueados a anónimos.
- [ ] Contraseña fuerte y, si puedes, 2FA.

⚠️ **Trampa:** si la home del CMS **no** redirige pero las entradas sí → es la **caché de
página** (LiteSpeed en Hostinger) sirviendo la home vieja. **Purga la caché y desactiva el
page cache**: en headless sobra (el front ya tiene CDN) y encima puede cachear la REST API.

**Verifica:**
```bash
curl -sI https://cms.tudominio.com/ | grep -i "^HTTP\|^location"   # 301 → tu front
curl -s  https://cms.tudominio.com/robots.txt                       # Disallow: /
```

## Fase 6 · Email (Resend) y anti-bot (Turnstile)
**Resend**
- [ ] Verificar el dominio en Resend y poner los registros **SPF/DKIM** en Cloudflare.
- [ ] Crear **API key** → a `wp-config`.

**Turnstile**
- [ ] Cloudflare → Turnstile → *Add site* con el hostname del **front**, modo *Managed*.
- [ ] **Secret key** → `wp-config`. **Site key** → al widget del front.

**Recibir en tu Gmail (opcional)**
- [ ] Cloudflare → **Email Routing**: `hola@tudominio.com` → tu Gmail.
- [ ] Gmail → Ajustes → Cuentas → **"Enviar como"** ese alias.

⚠️ **Trampa:** Email Routing funciona sobre el **dominio raíz** (recepción). Un subdominio
tipo `em.` es para **enviar** con Resend, no un buzón — no aparecerá en el desplegable.

⚠️ **Trampa:** el remitente (*From*) **debe** estar en un dominio verificado en Resend.

⚠️ **Trampa:** el widget de Turnstile **no aparece en localhost** (no está entre sus
hostnames). Es normal: pruébalo en el dominio real.

## Fase 7 · Front en Vercel
- [ ] `site: 'https://tudominio.com'` en `astro.config` + sitemap + robots.
- [ ] Repo en GitHub e importado en Vercel (detecta Astro solo).
- [ ] Variable de entorno: `PUBLIC_WP_URL = https://cms.tudominio.com` (**https**, no http).
- [ ] Dominio añadido en Vercel + registros en Cloudflare (**DNS only**).
- [ ] **Redirección `www` → apex** (o al revés): un solo dominio canónico.

⚠️ **Trampa gorda:** sin dominio canónico, el formulario da **"load failed"** en `www`
(CORS no lo permite y Turnstile devuelve 401 / *frame blocked*). Elige uno y redirige el otro.

## Fase 8 · Conectar las piezas
- [ ] **Formulario** → endpoint del CMS, con Turnstile y honeypot.
- [ ] **Webhook de rebuild**: crear un *Deploy Hook* en Vercel y ponerlo en el mu-plugin →
      al publicar en WP, el front se reconstruye solo.

**Verifica:** publica una entrada de prueba → en ~1 min aparece en el front. Bórrala.

## Fase 9 · SEO y previsualización social
- [ ] `sitemap.xml` y `robots.txt` del **front** (permitiendo GPTBot/ClaudeBot si quieres IA).
- [ ] **Canonical** en todas las páginas.
- [ ] **Open Graph**: `og:title`, `og:description`, `og:url`, `og:image` (**1200×630**).
- [ ] **JSON-LD** (WebSite / Article / FAQPage).
- [ ] Favicon y `theme-color`.

💡 La imagen OG debe **pegar con el diseño** (si tu web es clara, OG claro). WhatsApp oculta
la descripción cuando la imagen es grande: es normal.

**Verifica:** pega la URL en WhatsApp/LinkedIn y mira la tarjeta. Si no cambia, prueba con
`?v=2` al final (los previews se cachean con ganas).

## Fase 10 · Multiidioma (si aplica)
- [ ] **Polylang** en WP; idioma **por defecto = el idioma original** del contenido.
- [ ] Endpoints REST que acepten `?lang=`.
- [ ] Front con rutas por idioma, selector, `hreflang` y `og:locale`.

⚠️ **Trampa:** al activar Polylang, el contenido existente puede quedar etiquetado con el
idioma equivocado. Comprueba con `?lang=es` que devuelve lo que esperas; si no, reasigna en
lote (Entradas → seleccionar todas → Acciones en lote → Editar → Idioma).

⚠️ **Trampa:** Polylang **no copia la categoría** a la traducción. Márcala a mano en cada una.

⚠️ **Trampa:** cada traducción tiene **su propio slug** → el selector de idioma dará **404**
si asume el mismo. Expón los slugs de las traducciones en la API y úsalos en el selector y en
los `hreflang`.

💡 Haz que el idioma secundario **caiga al original artículo por artículo**, no "todo o nada":
así la web nunca se ve vacía mientras traduces.

## Fase 11 · Verificación final
```bash
curl -sI https://tudominio.com | head -1                    # 200
curl -sI https://cms.tudominio.com | grep -i location       # → redirige al front
curl -sI https://www.tudominio.com | grep -i location       # → apex
curl -s  https://tudominio.com/sitemap-index.xml | head -3  # sitemap OK
```
- [ ] El formulario envía y **llega el email** (mira también spam).
- [ ] El login **solo** entra por la ruta secreta.
- [ ] **Lighthouse** (preset desktop): 100 / 100 / 100 / 100.
- [ ] Revisado en **móvil real** (menú, formulario, que nada se desborde).
- [ ] Publicar en WP → aparece en el front.

## Fase 12 · Después de lanzar
- [ ] **Backups**: base de datos + `wp-content/uploads`, **fuera** del servidor.
- [ ] Actualizar WordPress sin miedo — el core **no** toca tu contenido. El único riesgo real
      son contenedores **sin volúmenes persistentes**.
- [ ] Google Search Console: dar de alta el **front** (nunca el CMS).
- [ ] Anotar en un README: dónde está cada pieza y qué constante hace qué.

---

### Errores que cuestan una hora (resumen)
| Síntoma | Causa real |
|---|---|
| Lighthouse ~60, LCP 3 s | Google Fonts por `<link>` → auto-aloja las fuentes |
| "Invalid post type" al importar | mu-plugins no desplegados antes del XML |
| El CMS enseña su tema | Falta la constante del guardián, o **caché** de página |
| Formulario "load failed" | `www` vs apex (CORS + Turnstile), o `PUBLIC_WP_URL` en http |
| OG sin título/imagen | Título del sitio no migrado; falta `og:image` |
| Selector de idioma → 404 | Los slugs difieren por idioma |
| Texto que se desborda | `&nbsp;` encadenados en el contenido (pegado de Word/Docs) |
