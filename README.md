# Puertas Exclusivas by Ilitia

**Sitio:** https://puertas-exclusivas-ilitia.com.mx

Sitio web de **Puertas Exclusivas**, la línea de puertas pivotantes de panel de aluminio de **Ilitia — Puertas, ventanas y más**.
*Diseño · Calidad · Elegancia.*

Es una página animada y responsiva. Muestra proyectos reales y tiene un configurador interactivo para que el cliente diseñe su puerta y la cotice por WhatsApp en un clic.

---

## Características

- **Portada animada** con fotos que se alternan con un acercamiento lento.
- **Galería de proyectos reales** (14 puertas). Las que tienen varias fotos las alternan con un fundido suave.
- **Configurador de puertas**
  - 23 modelos de diseño
  - 30 colores en 4 familias: semibrillo, metalizados, maderas y maderas texturizadas
  - 4 configuraciones: sola, con fijo superior, con fijo lateral, o lateral y superior
  - Herrajes: jaladera, jaladera con chapa digital, o manija
  - La puerta gira sobre su eje, como un sistema pivotante real
  - El botón **Cotizar esta puerta** abre WhatsApp con la combinación ya escrita
- **Secciones informativas** sobre cerraduras y el sistema pivotante.
- **Contacto:** WhatsApp, correo, botón flotante y redes sociales (Facebook, Instagram y TikTok).
- **Diseño responsivo** para computadora, tablet (≤ 1100 px) y celular (≤ 820 px).
- **Vista previa al compartir** (Open Graph): imagen, título y descripción al mandar el link por WhatsApp o redes.
- **Listo para buscadores:** `robots.txt`, `sitemap.xml` y URL canónica.

## Tecnologías

- HTML5
- CSS3 (animaciones con `@keyframes` y media queries)
- JavaScript puro, sin frameworks ni dependencias
- Google Fonts: Cormorant Garamond, Roboto Slab e Inter

## Estructura del proyecto

```
puertas-premium/
├── index.html        # Estructura, textos y metadatos
├── robots.txt        # Permisos para buscadores
├── sitemap.xml       # Mapa del sitio para Google
├── css/
│   └── styles.css    # Animaciones y reglas responsivas
├── js/
│   └── main.js       # Menú móvil, galería y configurador
└── img/              # Fotografías, texturas, logo, favicon e imagen para compartir
```

## Correr en local

```bash
git clone https://github.com/Ximena1906/puertas-premium.git
cd puertas-premium
```

| Opción | Comando | Dirección |
|---|---|---|
| Node | `npx serve .` | http://localhost:3000 |
| Python | `python -m http.server 8000` | http://localhost:8000 |
| VS Code | Extensión **Live Server** → clic derecho en `index.html` → *Open with Live Server* | http://127.0.0.1:5500 |

## Despliegue

El sitio se publica en **Netlify** desde la rama `main`. Cada `git push` vuelve a publicarlo automáticamente.

- Build command: *(vacío)*
- Publish directory: `.`

### Dominio

| Dato | Valor |
|---|---|
| Dominio | `puertas-exclusivas-ilitia.com.mx` (registrado en Hostinger) |
| Registro A `@` | `75.2.60.5` |
| Registro CNAME `www` | `puertas-premium-ilitia.netlify.app` |
| HTTPS | Let's Encrypt, se renueva solo en Netlify |

## Personalización

Todo lo editable del configurador y la galería está en `js/main.js`:

| Qué cambiar | Dónde |
|---|---|
| Número de WhatsApp | Constante `WHATSAPP` y enlaces `wa.me/...` en `index.html` |
| Proyectos de la galería | Lista `PROJECTS`: `['Título', 'Detalle', ['foto-1.jpg', 'foto-2.jpg']]` |
| Colores | Lista `GROUPS`: `['Nombre', '#HEX']` (las texturizadas usan además una imagen `img/tx-*.jpg`) |
| Modelos de puerta | Lista `MODELS`: `V(x)` vertical, `H(y)` horizontal, `D(x1,y1,x2,y2)` diagonal, en % de la hoja |

Para agregar un proyecto, copia la foto en `img/` y añade una línea a `PROJECTS`. Con 2 o 3 fotos, se alternan solas.

## Contacto

**Ilitia — Puertas, ventanas y más**
- WhatsApp: [771 747 4258](https://wa.me/527717474258)
- Correo: [sortiz@ilitia.com.mx](mailto:sortiz@ilitia.com.mx)
- Web: [www.ilitia.com.mx](https://www.ilitia.com.mx)
- [Facebook](https://www.facebook.com/profile.php?id=100063939667724) · [Instagram](https://www.instagram.com/ilitia_pv) · [TikTok](https://www.tiktok.com/@ilitia_puertasyventanas)

---

Las imágenes de la portada son ilustrativas. Las de la galería corresponden a instalaciones de Ilitia.
