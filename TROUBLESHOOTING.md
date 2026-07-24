# Problemas frecuentes y cómo resolverlos

Gotchas reales encontrados al montar y desplegar un WordPress headless + Astro.
Léelos antes de sufrirlos: son casi todos "la primera vez que te pasa, pierdes una hora".

## Rendimiento

### Lighthouse bajo / LCP ~3 s aunque el HTML sea estático
- **Causa:** cargar las tipografías con un `<link>` a Google Fonts bloquea el render.
- **Solución:** auto-aloja las fuentes con `@fontsource-variable/*` importándolas en el layout.
  Cero peticiones externas → LCP baja a ~0.5 s y Performance a 100. (En este proyecto: 63 → 100.)

## Front (Astro)

### Los estilos de un componente no se aplican a elementos creados por JS
- **Causa:** los `<style>` de Astro son *scoped* (añaden un atributo por elemento); lo que creas
  en runtime con JS no lo lleva, así que las reglas no le alcanzan.
- **Solución:** mueve esas reglas a CSS global (o usa `<style is:global>`).

### Un elemento con atributo `hidden` se sigue viendo
- **Causa:** si le pones `display: flex/grid/block` en CSS, pisas el `display:none` implícito de `[hidden]`.
- **Solución:** regla global `[hidden] { display: none !important; }`.

### Las listas del contenido se desbordan a lo ancho
- **Causa:** `display: grid` en `<ul>` dimensiona la columna al elemento más largo (max-content).
- **Solución:** lista en bloque normal (`li + li { margin-top }` para el gap). Evita
  `word-break: break-all`, que parte palabras por la mitad; `overflow-wrap: break-word` sí es
  seguro como red de seguridad (solo actúa cuando algo desbordaría de verdad).

### Un párrafo concreto se desborda, y solo en un idioma/entrada
- **Causa:** el contenido trae `&nbsp;` (espacio duro) **encadenado entre todas las palabras**
  —típico de pegar desde Word, Google Docs, PDF o el móvil—. Un `&nbsp;` prohíbe el salto de
  línea, así que la frase entera se comporta como una "palabra" gigante que no puede partirse.
- **Solución:** limpia los `&nbsp;` sobrantes en el editor de código de la entrada. Y deja
  `overflow-wrap: break-word` en `.prose p, .prose li` como red de seguridad para el futuro.

## Contenido / WordPress

### Al importar contenido: "Invalid post type xxx"
- **Causa:** el custom post type no está registrado en el WordPress destino al importar.
- **Solución:** despliega los mu-plugins ANTES de importar el XML. Reimporta el mismo archivo:
  se salta los ya creados y mete los que faltaban.

### El título/OG sale roto o la descripción vacía en producción
- **Causa:** el "Título del sitio" y la "Descripción corta" son OPCIONES de WordPress y NO
  viajan en la exportación/importación de contenido (solo se migran posts, categorías y meta).
- **Solución:** ponlos a mano en Ajustes → Generales del WP de producción, o fija esos textos
  de marca directamente en el front (no dependas de la opción).

### Los campos a medida no se pueden editar en el editor
- **Causa:** la meta registrada con `show_in_rest` no aparece en el editor de bloques por defecto.
- **Solución:** añade un meta box (panel) para rellenarlos cómodamente al escribir la entrada.

## Headless / guardián

### El WordPress sigue sirviendo sus páginas (o un tema) en su dominio
- **Causa:** falta activar la redirección del frontend (o la constante que la activa).
- **Solución:** un mu-plugin que en `template_redirect` redirija TODO el frontend al front real
  (301) + `X-Robots-Tag: noindex` + robots.txt `Disallow: /`. Requiere la URL del front en una
  constante de wp-config. Ojo: `wp-admin`, `wp-json` y el login NO deben redirigirse.

### La home del CMS no redirige pero las entradas sí
- **Causa:** caché de página (LiteSpeed en Hostinger) sirviendo la home antigua cacheada.
- **Solución:** purga la caché. En headless conviene DESACTIVAR el page cache (el front ya tiene
  su CDN), y así evitas también servir la REST API cacheada y romper el flujo "publico → rebuild".

## Deploy / DNS / dominios

### "load failed" al enviar el formulario (fetch al WP)
- **Causas típicas:** (1) estás en un dominio distinto al permitido por CORS (la preview de
  Vercel, o `www` en vez del apex); (2) *mixed content* (`PUBLIC_WP_URL` en http, no https);
  (3) el WP no devuelve la cabecera CORS.
- **Solución:** dominio canónico (redirige www → apex), https en `PUBLIC_WP_URL`, y que el CORS
  admita el/los orígenes del front (mejor una lista, para incluir la preview).

### Turnstile falla en `www` / da 401 / "frame blocked"
- **Causa:** el widget está configurado para un hostname (apex) y lo abres en otro (`www`).
- **Solución:** canonicaliza (www → apex) o añade el hostname a los del widget.

### No puedo seleccionar el subdominio de email en Cloudflare Email Routing
- **Causa:** Email Routing trabaja sobre el dominio RAÍZ (recepción). El subdominio tipo `em.`
  es para ENVIAR con Resend, no un buzón.
- **Solución:** recibe en `hola@tudominio.com` (raíz → tu Gmail); envía desde el dominio
  verificado en Resend.

### Resend rechaza el envío
- **Causa:** el remitente (From) debe estar en un dominio verificado en Resend.
- **Solución:** verifica en Resend el dominio (raíz o subdominio) que uses como From.

### Los nameservers y el hosting
- La ubicación de los nameservers NO ata dónde está el hosting. Gestiona el DNS donde quieras y
  apunta un registro **A** del subdominio del CMS (`cms.`) a la IP de tu hosting de WordPress.
- Registros del front (Vercel) y de email: mejor en **DNS only** (sin proxy) para evitar líos de SSL.

### El widget de Turnstile no aparece en localhost
- Normal: `localhost` no está en los hostnames del widget. Pruébalo en el dominio real.

## Multiidioma (Polylang)

### Al activar Polylang, el contenido queda en el idioma equivocado
- **Causa:** el asistente inicial fija un idioma por defecto que puede no ser el del contenido
  existente; todas las entradas quedan etiquetadas con él.
- **Solución:** comprueba con `curl '<endpoint>?lang=es'` qué devuelve realmente. Si sale vacío,
  pon el idioma correcto como *por defecto* y reasigna en lote (Entradas → seleccionar todas →
  Acciones en lote → Editar → Idioma). Repite en cada custom post type.

### La traducción no aparece en su sección del front
- **Causa:** Polylang **no copia la categoría** al crear la traducción; nace en la que toque por
  defecto y tu endpoint filtra por categoría.
- **Solución:** marcar la categoría a mano en cada traducción. Deja las categorías/etiquetas
  **compartidas** entre idiomas (filtro `pll_get_taxonomies`) para no tener que traducirlas.

### El selector de idioma da 404 en las entradas
- **Causa:** cada traducción tiene **su propio slug**; si el selector asume el mismo slug,
  construye una URL que no existe.
- **Solución:** expón los slugs de las traducciones en la API (`pll_get_post_translations`) y
  úsalos tanto en el selector como en los `hreflang`.

### Al publicar la primera traducción, el idioma secundario se queda casi vacío
- **Causa:** un fallback "todo o nada" (si hay algo traducido, deja de caer al original).
- **Solución:** fallback **por artículo**: consulta la lista canónica en el idioma por defecto y
  sustituye cada pieza por su traducción publicada cuando exista. Así el idioma secundario se va
  rellenando solo, sin verse incompleto en ningún momento.

## Emails

### wp_mail vs. servicio transaccional
- `wp_mail()` funciona sin servicios externos, pero desde hosting compartido suele acabar en spam.
- Para correos a usuarios, usa **Resend** (o similar) con SPF/DKIM del dominio. Deja `wp_mail`
  como red de seguridad (fallback) si no hay API key.
