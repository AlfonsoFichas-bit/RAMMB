# RAMMB HTML5 Image Looper — Hallazgos de ingeniería inversa

**Objetivo analizado:** `https://rammb.cira.colostate.edu/ramsdis/online/loop.asp`
**Título real:** `RAMMB: HTML5 Image Looper - ramsdis/online/images/`
**Fecha del análisis:** 2026-12-08
**Herramientas:** REA (inspección de página, eventos, scripts) sobre Vivaldi/Edge, CDP directo sobre Edge headless, WebDriver/geckodriver sobre Firefox 161 headless y peticiones HTTP directas.
**Alcance:** documentar la arquitectura y el comportamiento para una réplica 1:1 posterior. No se ha escrito aún el clon.

---

## 1. Resumen ejecutivo

La página **no es una aplicación SPA ni consume una API**. Es una plantilla ASP antigua que:

1. Renderiza en el servidor un bloque de variables JavaScript con la lista de imágenes y parámetros del loop.
2. Carga jQuery 1.11.1 + jQuery UI 1.10.4 desde Google CDN.
3. Ejecuta un único script propio minificado, `x.js`, que construye toda la interfaz (sliders, botones, checkboxes, diálogo) y anima el loop **cambiando el atributo `src` de un solo `<img id="map3d">`**.
4. Genera el GIF animado en el navegador con **gifshot**, sin interacción con el servidor.

No hay backend de datos, ni WebSocket, ni `fetch`/XHR propio, ni WebMCP, ni almacenamiento local. El servidor solo entrega HTML, CSS, JS, el logo y las imágenes.

Consecuencia para el clon: **toda la lógica cabe en una página estática + un objeto de configuración**. El único "contrato" con el servidor es el bloque de variables ASP→JS.

---

## 2. Cadena de carga real

Recursos efectivamente cargados (los demás `<script>` del HTML están comentados):

| Orden | Recurso | Versión / tamaño | Notas |
|---|---|---|---|
| 1 | `https://www.googletagmanager.com/gtag/js?id=G-YX2QTKQHCF` | gtag | Analítica; el ID es visible en el HTML |
| 2 | `//ajax.googleapis.com/ajax/libs/jquery/1.11.1/jquery.min.js` | jQuery 1.11.1 | Núcleo de todo |
| 3 | `//ajax.googleapis.com/ajax/libs/jqueryui/1.10.4/jquery-ui.min.js` | jQuery UI 1.10.4 | `slider`, `button`, `buttonset`, `dialog`, `progressbar`, `tooltip` |
| 4 | `//ajax.googleapis.com/ajax/libs/jqueryui/1.10.4/themes/smoothness/jquery-ui.css` | Smoothness | Tema visual de controles |
| 5 | `/templates/jquery_touch-punch/jquery.ui.touch-punch.min.js` | 1.291 KB | Soporte táctil para sliders (necesario con jQuery UI 1.10.4) |
| 6 | `/templates/gifshot/gifshot.min.js` | 26.669 KB | Exportación GIF en cliente |
| 7 | `/templates/javascript/x.js?202007161705` | 13.059 KB | Toda la lógica de la app |
| 8 | `/templates/css/reset.css` | 1.139 KB | Reset de Meyer v2.0 |
| 9 | `/templates/css/html5_looper.css` | 5.210 KB | Layout y estados de los controles |

**No se usa** `normalize.css`, jQuery 3.3.1, jQuery UI 1.12.1/1.10.3 ni Google Earth API: están en el HTML pero comentados.

### 2.1 Servidor

Cabeceras de `loop.asp`:

```
HTTP/2 200
cache-control: private
content-length: 11616
content-type: text/html
server: Microsoft-IIS/10.0
x-frame-options: SAMEORIGIN
set-cookie: ASPSESSIONIDCWRADATA=...; secure; path=/
x-powered-by: ASP.NET
```

- IIS 10 + ASP.NET clásico.
- La página crea sesión ASP (`ASPSESSIONID...`), pero **el visor no usa la sesión para nada visible**: no hay estado por usuario, ni login, ni preferencias.
- `cache-control: private` en el HTML; las imágenes se sirven con `Last-Modified` (los frames de mayo de 2026 y el PNG de julio de 2026) y sin `Cache-Control` explícito.
- Todos los recursos se sirven por HTTP/2 desde el mismo origen; el visor no depende de ningún dominio externo salvo jQuery/jQuery UI (Google CDN) y gtag.

---

## 3. Configuración inyectada por el servidor

Bloque inline (ASP → JS) que define todo el contenido. El servidor lo rellena a partir de los parámetros de la query (ver §3.1):

```js
var str_filenames_js = "rmtcsasec3vis04_20260529175020.gif,...,viirs_dnb_indonesia_20260709040007.png";
var str_data_folder_js = "ramsdis/online/images/";
var int_image_width_js = "640";
var int_image_height_js = "480";
var int_loop_speed_ms_js = "333";
var str_data_server_js = "/";
var bln_full_screen_js = "0";
var bln_paused_on_last_js = "0";
```

| Variable | Valor observado | Uso real |
|---|---|---|
| `str_filenames_js` | 19 nombres separados por coma | Lista y orden del loop |
| `str_data_folder_js` | `ramsdis/online/images/` | Carpeta de datos |
| `str_data_server_js` | `/` | Prefijo de servidor |
| `int_image_width_js` | `640` | Fallback; se sobrescribe con el ancho real de la primera imagen |
| `int_image_height_js` | `480` | Fallback; idem |
| `int_loop_speed_ms_js` | `333` | Valor inicial del slider de velocidad |
| `bln_full_screen_js` | `0` | Si `1`, arranca en modo solo-imagen |
| `bln_paused_on_last_js` | `0` | Si `1`, arranca pausado en la última imagen |

**Quirk a replicar:** la URL final de cada imagen se forma como
`str_data_server_js + str_data_folder_js + "/" + nombre`, lo que produce **doble barra**:
`/ramsdis/online/images//rmtcsasec3vis04_20260529175020.gif`. El servidor la tolera.

### 3.1 Contrato de `loop.asp` (parámetros de URL)

`loop.asp` no es una página fija: genera el bloque de configuración a partir de la query. Verificado con peticiones HTTP directas:

| Parámetro | Default | Efecto | Validación observada |
|---|---|---|---|
| `data_folder` | `ramsdis/online/images/` (carpeta por defecto) | Carpeta relativa a `/ramsdis/online/images/`; se convierte en `str_data_folder_js = "ramsdis/online/images/<valor>"` | Si empieza por `/` → **HTTP 500**. Si no existe → **HTTP 500**. Acepta `..` (ver rareza 19). |
| `width` | `640` | `int_image_width_js`; solo fallback, la imagen real manda | No numérico → **HTTP 500** |
| `height` | `480` | `int_image_height_js` | No numérico → **HTTP 500** |
| `number_of_images_to_display` | `20` | `str_filenames_js` con los N frames más recientes de la carpeta | `0` → 0 imágenes (el visor no inicializa: `x[0]` no existe); `500` → devuelve todos los disponibles; no numérico → 20 |
| `loop_speed_ms` | `333` | `int_loop_speed_ms_js` | Un valor negativo se acepta tal cual; no numérico → 333 |

Ejemplos reales:

- `?data_folder=rmtc/rmtcsasec1ir404&height=480&width=640`
- `?data_folder=goes-16/mesoscale_02_band_02_sector_03&width=1000&height=1000&number_of_images_to_display=40&loop_speed_ms=80`

Observaciones:

- El script del visor es siempre el mismo `x.js`; lo único que cambia es el bloque inline y la lista de nombres.
- La lista llega en **orden cronológico ascendente**: con `number_of_images_to_display=20` la primera es la más antigua de esas 20 y la última la más reciente. El visor arranca en el índice 0 (la más antigua) y avanza hacia la más nueva.
- El título se construye como `RAMMB: HTML5 Image Looper - ramsdis/online/images/<data_folder>`.
- `bln_full_screen_js` y `bln_paused_on_last_js` **no son parámetros de URL**: pasarlos no tiene efecto (`?full_screen=1&paused_on_last=1` sigue devolviendo `"0"`). Son configuración de servidor por carpeta/instancia.
- `data_folder=../../images` funciona y lista 4 archivos de `/ramsdis/images`: hay **traversal de directorios** (deuda de seguridad del original; no replicar).
- Sin `data_folder` la página devuelve el dataset por defecto (`ramsdis/online/images/`, 19 imágenes), no un error.
- `number_of_images_to_display` no tiene tope aparente: 500 devolvió los 500 disponibles en esa carpeta.

---

## 4. Dataset observado (19 imágenes)

| # | Archivo | Tipo | Etiqueta generada |
|---|---|---|---|
| 0 | `rmtcsasec3vis04_20260529175020.gif` | GIF 640×480, 1 frame | `2026-05-29 17:50:20Z` |
| 1 | `rmtcsasec4ir204_20260529175020.gif` | GIF | idem |
| 2 | `rmtcsasec4ir304_20260529175020.gif` | GIF | idem |
| 3 | `rmtcsasec4ir404_20260529175020.gif` | GIF | idem |
| 4 | `rmtcsasec4vis04_20260529175020.gif` | GIF | idem |
| 5 | `rmtcsasec5ir204_20260529175020.gif` | GIF | idem |
| 6 | `rmtcsasec5ir304_20260529175020.gif` | GIF | idem |
| 7 | `rmtcsasec5ir404_20260529175020.gif` | GIF | idem |
| 8 | `rmtcsasec5vis04_20260529175020.gif` | GIF | idem |
| 9 | `rmtcsasec6ir204_20260529175020.gif` | GIF | idem |
| 10 | `rmtcsasec6ir304_20260529175020.gif` | GIF | idem |
| 11 | `rmtcsasec6ir404_20260529175020.gif` | GIF | idem |
| 12 | `rmtcsasec6vis04_20260529175020.gif` | GIF | idem |
| 13 | `rmtcsasec7ir204_20260529175020.gif` | GIF | idem |
| 14 | `rmtcsasec7ir304_20260529175020.gif` | GIF | idem |
| 15 | `rmtcsasec7ir404_20260529175020.gif` | GIF | idem |
| 16 | `rmtcsasec7vis04_20260529175020.gif` | GIF | idem |
| 17 | `rmtc_sector_diagram.jpg` | JPG | sin timestamp → se muestra el nombre tal cual |
| 18 | `viirs_dnb_indonesia_20260709040007.png` | PNG | `2026-07-09 04:00:07Z` (timestamp en el nombre) |

Observaciones:

- Las 17 imágenes `rmtcsasec*` son **frames de un GIF ya animado de un solo frame** (GIF87a, 640×480). El visor no anima el GIF: lo usa como imagen fija y cambia de archivo.
- La imagen 17 (`rmtc_sector_diagram.jpg`) es un diagrama, no un frame temporal.
- La imagen 18 es un producto VIIRS distinto, con fecha muy posterior; está incluida en el mismo loop.
- El orden es exactamente el de `str_filenames_js`; no se ordena por fecha.

### 4.1 Pesos y dimensiones reales

| Archivo | Bytes | Dimensiones | Relación |
|---|---:|---|---|
| `rmtcsasec3vis04_...gif` | 344.789 | 640×480 | 4:3 |
| `rmtcsasec4ir204_...gif` | 151.035 | 640×480 | 4:3 |
| `rmtcsasec4ir304_...gif` | 96.422 | 640×480 | 4:3 |
| `rmtcsasec4ir404_...gif` | 128.887 | 640×480 | 4:3 |
| `rmtcsasec4vis04_...gif` | 263.576 | 640×480 | 4:3 |
| `rmtcsasec5ir204_...gif` | 226.899 | 640×480 | 4:3 |
| `rmtcsasec5ir304_...gif` | 113.075 | 640×480 | 4:3 |
| `rmtcsasec5ir404_...gif` | ~120-190 KB (HEAD no respondió) | 640×480 | 4:3 |
| `rmtcsasec5vis04_...gif` | 318.100 | 640×480 | 4:3 |
| `rmtcsasec6ir204_...gif` | 217.047 | 640×480 | 4:3 |
| `rmtcsasec6ir304_...gif` | 105.966 | 640×480 | 4:3 |
| `rmtcsasec6ir404_...gif` | 184.290 | 640×480 | 4:3 |
| `rmtcsasec6vis04_...gif` | 336.165 | 640×480 | 4:3 |
| `rmtcsasec7ir204_...gif` | 210.832 | 640×480 | 4:3 |
| `rmtcsasec7ir304_...gif` | 85.918 | 640×480 | 4:3 |
| `rmtcsasec7ir404_...gif` | ~120-190 KB (HEAD no respondió) | 640×480 | 4:3 |
| `rmtcsasec7vis04_...gif` | 321.477 | 640×480 | 4:3 |
| `rmtc_sector_diagram.jpg` | 65.981 | 640×480 | 4:3 |
| `viirs_dnb_indonesia_...png` | 172.164 | **4415×2533** | **~1,74:1** |
| `rammb_logo.png` | 26.350 | 140×140 | 1:1 |

Total del dataset: **≥ 3,3 MB** (faltan dos `Content-Length` por timeouts del servidor; el total real ronda 3,6 MB).

**Hallazgo clave:** el visor toma las dimensiones de la **primera** imagen (640×480) y las aplica como `width`/`height` CSS a `#map3d` para todas. El PNG VIIRS (4415×2533) se muestra **deformado** a 4:3, tanto en pantalla como en el GIF exportado. Verificado en vivo: a 1280×720 el `<img>` mide 960×720 con `naturalWidth/Height` 4415×2533.

---

## 5. Estructura DOM

```
body
├── div#pluginWrapper.controlSide        (oculto al inicio: $("#pluginWrapper").hide())
│   ├── img#map3d                        (src="" hasta que carga la 1ª imagen)
│   ├── ul#controlWrapper                (display:none en CSS; JS pone inline-block)
│   │   ├── li#imageryTime               (texto "LOADING PLUGIN...", luego hora UTC)
│   │   ├── li#sliderContainer
│   │   │   ├── label[for=imageSlider]   "Image Slider"
│   │   │   └── div#imageSlider          (jQuery UI slider)
│   │   ├── li#playPauseWrapper
│   │   │   ├── button#playPause         "Sto(p)" / "(P)lay"
│   │   │   ├── button#previous          "<"
│   │   │   └── button#next              ">"
│   │   ├── li#radio_LoopRockRev
│   │   │   ├── input#radioLoop[radio][checked] + label "(L)oop"
│   │   │   ├── input#radioRock[radio]          + label "(R)ock"
│   │   │   └── input#radioRev[radio]           + label "Re(v)erse"
│   │   ├── li#animationSpeedWrapper
│   │   │   ├── label[for=animationSpeed] "Animation Speed (-/+)"
│   │   │   └── div#animationSpeed        (jQuery UI slider 50..666, step 10)
│   │   ├── li#downloadLoopWrapper
│   │   │   └── button#downloadLoop       "(D)ownload Loop as Animated GIF"
│   │   ├── li#advancedControlOpener
│   │   │   ├── label "Show/Hide"
│   │   │   ├── button#disableImage       "Current (I)mage"
│   │   │   ├── button#showTools          "(A)dvanced Controls"
│   │   │   └── button#fullScreen         "All (C)ontrols"
│   │   ├── li#advancedControlWrapper     (oculto; contiene controles avanzados)
│   │   │   ├── label "Advanced Controls"
│   │   │   ├── label#keyboardShortcuts
│   │   │   ├── button#showAll            "Sho(w) All Images"
│   │   │   ├── label "Click buttons below to hide/show images"
│   │   │   └── (JS añade) input#check0..18 + label[for=checkN] por imagen
│   │   ├── li#experimentalProductDisclaimer > a
│   │   └── li#orgLogos > a > img#rammbLogoImg
│   └── div#animatedGifDialog             (jQuery UI dialog, autoOpen:false)
│       ├── div#progressbar
│       ├── p (instrucciones)
│       └── div#animatedGifWrapper
└── (JS añade) 19 <img> ocultos para precarga
```

Detalles:

- No hay `<canvas>` en el DOM inicial; gifshot lo crea internamente durante la exportación.
- `#advancedControlWrapper` es un `<li>`, no un contenedor de nivel superior; aun así jQuery UI `buttonset()` funciona sobre los checkboxes que contiene.
- `#showAll` está dentro del panel avanzado, por lo que solo es visible tras `#showTools`.
- El logo RAMMB está al final de la columna de controles y suele quedar recortado en viewports bajos (ver §7).
- El checkbox y la etiqueta de cada imagen se generan en tiempo de ejecución; el HTML servido no los incluye.

---

## 6. Modelo de estado y lógica (`x.js`)

Aunque está minificado, la lógica es pequeña. Variables globales relevantes:

| Variable | Significado |
|---|---|
| `x[]` | Array de `{filename, label, display}` |
| `w[]` | Nombres crudos separados por coma |
| `m` | Número de imágenes (19) |
| `W` | Índice actual |
| `S` | Dirección (+1 / −1) |
| `y` | Modo: `"loop"`, `"rock"`, `"rev"` |
| `g` | Menor índice con `display=true` |
| `f` | Mayor índice con `display=true` |
| `v` | `setInterval` de reproducción |
| `b` | `setTimeout` de reinicio tras cruzar un borde |
| `_` | Intervalo actual en ms (`666 − valorSlider`) |
| `C` | Constante 666 (máximo del slider de velocidad) |
| `T`, `D` | Espacio reservado para controles: 200×120, o 0×0 en modo solo-imagen |

### 6.1 Inicialización

1. `$("#pluginWrapper").hide()` al cargar el script.
2. `i()`:
   - Divide `str_filenames_js` por comas y crea `x[]`.
   - Etiqueta cada imagen con `u(nombreArchivo)`.
   - Añade un checkbox + label por imagen a `#advancedControlWrapper`.
   - Precarga cada imagen con `<img src=...>` oculto en `body`.
   - Prepara sliders, botones, diálogo y `progressbar`.
3. Carga la primera imagen en un `new Image()` para obtener ancho/alto reales; al `onload` llama a `h()` (layout).
4. `$("#advancedControlWrapper").buttonset().hide()` y marca todos los checkboxes.
5. `$("#radio_LoopRockRev").buttonset()`.
6. Arranca: si `bln_paused_on_last_js == 0` → `s()` (reproducir); si no → slider al último índice `f`.
7. `h()` calcula layout; `$(window).resize(...)` lo recalcula con debounce de 100 ms.

### 6.2 Reproducción

- `s()` (start): detiene lo anterior, pone etiqueta **"Sto(p)"**, calcula `_ = 666 − slider.value` y hace
  `setInterval(() => { l(); $("#imageSlider").slider("value", W); d(); }, _)`.
- `c()` (stop): etiqueta **"(P)lay"**, limpia intervalo y timeout.
- `l()` (avance): `W += S`; si se sale del rango visible, vuelve al valor del slider; si la imagen está deshabilitada, sigue avanzando (con protección contra bucles).
- `d()` (bordes): aplica la semántica de cada modo al llegar a `f` o `g`:
  - `loop`: salta al inicio (`W=g−1`) y reinicia tras `_`.
  - `rock`: invierte `S` y reinicia tras `_`.
  - `rev`: salta al final (`W=f+1`) y reinicia tras `_`.
- `r()` / `o()`: siguiente / anterior circulares. **No respetan imágenes deshabilitadas** (saltan de max a min directamente).
- `n()`: alterna `display` de la imagen actual y su checkbox; recalcula límites con `p()`.
- `p()`: recalcula `g` y `f` recorriendo `x[]` con `display=true`.

### 6.3 Slider de posición

`#imageSlider`: `min=0`, `max=m−1` (18), `step=1`, valor inicial `0`.
En `slide` y `change` llama a `e(indice, ui)`:

- `#imageryTime` = etiqueta.
- `#map3d.src` = archivo.
- Limpia el resaltado de todas las etiquetas del panel avanzado.
- Resalta en amarillo la etiqueta de la imagen actual.
- `W = indice`.

### 6.4 Slider de velocidad

`#animationSpeed`: `min=50`, `max=666`, `step=10`, valor inicial `666 − 333 = 333`. jQuery UI lo **alinea al paso** y lo deja en **330** (`50 + 28×10`), así que el intervalo real por defecto es `666 − 330 = 336 ms`, no 333.
Intervalo real = `666 − valor`:

| Valor slider | Intervalo |
|---|---|
| 50 | 616 ms (más lento) |
| 330 | 336 ms (por defecto real) |
| 666 | 0 ms (más rápido; el navegador lo limita) |

`slide` y `change` llaman a `s()` y hacen `blur()`. Las teclas `+`/`−` mueven ±10 (respetando min/max).

### 6.5 Etiquetas de tiempo (`u()`)

Busca la **última** secuencia de 7 a 14 dígitos en el nombre del archivo con
`/\d{7,14}(?!.*\d{7,14})/` y formatea según longitud:

| Longitud | Formato asumido | Ejemplo |
|---|---|---|
| 14 | `YYYYMMDDHHMMSS` | `2026-05-29 17:50:20Z` |
| 12 | `YYYYMMDDHHMM` | `2026-05-29 17:50Z` |
| 13 | `YYYYDDDHHMMSS` (día juliano) | `YYYY-MM-DD HH:MM:SSZ` vía tabla `V[]` |
| 11 | `YYYYDDDHHMM` | `YYYY-MM-DD HH:MMZ` vía `V[]` |
| 8 | `YYYYMMDD` | `2026-05-29` |
| 7 | `YYYYDDD` | `YYYY-MM-DD` vía `V[]` |
| otro / no numérico | — | se muestra el nombre del archivo |

`V[]` es una tabla de 367 entradas `"MM-DD"` indexada por día del año (índice 0 = `"00-00"`).

### 6.6 Layout (`h()`)

Mantiene la relación de aspecto real de la primera imagen y decide entre dos disposiciones:

- **`controlSide`**: imagen a la izquierda, controles en columna a la derecha.
- **`controlBottom`**: imagen arriba, controles en fila debajo.

Se elige según el espacio disponible y la relación de aspecto, reservando `T=200` px de ancho y `D=120` px de alto para los controles. La imagen se escala con `Math.floor` (píxeles enteros). Se ajustan inline:

- `#map3d` → `width`, `height`
- `#controlWrapper` → `width`, `height`, `top`, `left`

`#pluginWrapper` pasa de `controlSide` a `controlBottom` según el caso.

**Modo solo-imagen (`#fullScreen`)**: pone `T=D=0`, oculta `#controlWrapper`, centra `#map3d` (`margin-left/right:auto`, `float:none`) y llama a `h()`. Es un toggle: al volver restaura `T=200`, `D=120` y muestra controles.

### 6.7 Redimensionado

Handler con debounce de 100 ms:

- Mide si aparecieron scrollbars mostrando/ocultando `body`.
- Compara dimensiones y decide si hace falta recalcular.
- Llama a `h()` si cambió el tamaño o si la altura calculada difiere en más de 20 px.
- Actualiza `M`/`G` (dimensiones de referencia).

### 6.8 Responsive / móvil

Detección con el plugin `jQuery.browser.mobile` (regex de `detectmobilebrowser.com`).
Si es móvil, añade la clase `extraTall` a `#pluginWrapper`, que aumenta tamaños de fuente y anchos de sliders vía CSS.

Verificado con emulación de iPhone (UA de Safari iOS 17.5, 390×844 CSS, DPR 3):

- `#pluginWrapper` recibe `extraTall controlBottom`.
- Fuente de la columna: **30 px**; `#imageryTime` 200 px; slider de velocidad 490 px.
- **No hay `<meta name="viewport">`**, así que el navegador usa el viewport virtual de 980 px: el layout se calcula con `innerWidth = 980` e `innerHeight = 2121`, no con 390×844.
- La imagen ocupa 980×735 y los controles van debajo, a todo el ancho.
- Captura: `artifacts/mobile-emulation.png` (1170×2532 físicos).

---

## 7. Layout y CSS observado

`html5_looper.css`:

- `#pluginWrapper`: `position:absolute; top/right/bottom/left:0`.
- `#map3d`: `display:block; float:left`.
- `ul#controlWrapper`: `display:none` inicialmente; `position:absolute; top:0; left:0`.
- `li#imageryTime`: ancho 150 px, fuente 22 px negrita, centrado.
- `.controlSide ul#controlWrapper`: `min-width:200px; max-width:500px; height:100%`.
- `.controlSide li`: `display:block; margin:10px auto`.
- `.controlSide li#sliderContainer`: ancho 80 %.
- `.controlSide li#animationSpeedWrapper`: ancho 50 %.
- `.controlBottom`: variante horizontal con `li` en `inline-block`.
- `.extraTall`: tipografías de 16 px (side) o 30 px (bottom) y sliders más anchos.
- `#animatedGifDialog { display:none }`.

En la captura a **772×496** se eligió `controlSide`:

- Imagen: **572×429** px (escalada desde 640×480).
- Columna de controles: **200 px** a la derecha.
- Aparecen **scrollbars** vertical y horizontal: `height:100%` en `#controlWrapper` + márgenes de los `li` desbordan el viewport, y el logo RAMMB queda parcialmente cortado abajo.
- El resaltado de la etiqueta actual aparece en amarillo (`background-color: yellow`) dentro del panel avanzado.

Captura: `artifacts/loop-edge.png` (y `artifacts/loop-initial.png` de la primera pasada con Vivaldi).

### 7.1 Estados de UI verificados en vivo

| Estado | Comportamiento observado | Captura |
|---|---|---|
| Frame final (índice 18, 1280×720) | `#imageryTime` = `2026-07-09 04:00:07Z`; `#map3d` mide 960×720 pero el PNG natural es 4415×2533 → deformación | `artifacts/loop-last-frame.png` |
| Panel avanzado abierto (1280×720) | Se muestran los 19 checkboxes como botones jQuery UI, en 2 columnas, con etiquetas de hora repetidas; la columna necesita scroll vertical; el logo queda visible | `artifacts/loop-advanced-open.png` |
| Modo solo-imagen (1280×720) | Controles ocultos (`display:none`), imagen centrada a 960×720 con márgenes laterales de 160 px; **no se amplía más allá de la altura** | `artifacts/loop-fullscreen.png` |
| `bln_paused_on_last_js=1` (772×496) | Arranca en el índice 18 (VIIRS), slider en 18, sin temporizador. La etiqueta del botón se queda en `Sto(p)` aunque está pausado (debería ser `(P)lay`) | `artifacts/flag-paused-last.png` |
| `bln_full_screen_js=1` (772×496) | Controles ocultos desde el inicio; imagen ajustada a la altura y centrada (661×496 en viewport 772×496) | `artifacts/flag-fullscreen.png` |
| Ambas flags (772×496) | Última imagen + solo-imagen; el VIIRS se deforma a 661×496 | `artifacts/flag-both.png` |

Detalles adicionales:

- El tooltip de jQuery UI se dispara con ~1 s de retardo y permanece visible hasta 3 s; en la captura del panel avanzado aparece el de `#previous` porque el puntero seguía sobre ese botón.
- Al salir de modo solo-imagen, `$("#controlWrapper").show()` deja `display:block` en lugar de `inline-block` (el valor inicial). Como el ancho ya está fijado inline, el cambio no altera el layout, pero es un efecto secundario observable.
- En 1280×720 el layout es `controlSide` con imagen 960×720 y columna de 320 px; en 772×496 era imagen 572×429 y columna de 200 px. La columna siempre ocupa el ancho restante.
- La desincronización de la etiqueta con `paused_on_last` es real: `s()` es quien pone `Sto(p)`; si nunca se llama, el HTML se queda con su texto inicial. El handler de play/pause decide por `v||b` (temporizadores), no por la etiqueta, así que al primer clic **sí** empieza a reproducir.

---

## 8. Controles y atajos de teclado

Los atajos solo se registran si el hostname contiene la cadena codificada en `x.js`:
`"." + "c" + "i" + "r" + "a" + "." + "c" + "o" + "l" + "o" + "s" + "t" + "a" + "t" + "e" + "." + "e" + "d" + "u"`
→ **`.cira.colostate.edu`**.

Los clics de botones solo se enlazan si `location.pathname.split(".").pop() == "asp"`.
En un clon estático habrá que eliminar o adaptar ambos gates.

| Tecla | Código | Acción |
|---|---|---|
| `←` | 37 | Imagen anterior |
| `→` | 39 | Imagen siguiente |
| `P` | 80 | Play/Stop |
| `Espacio` | 32 | Play/Stop (`preventDefault`) |
| `L` | 76 | Modo loop |
| `R` | 82 | Modo rock |
| `V` | 86 | Modo reverse |
| `I` | 73 | Ocultar/mostrar imagen actual |
| `A` | 65 | Mostrar/ocultar controles avanzados |
| `D` | 68 | Descargar loop como GIF |
| `C` | 67 | Modo solo-imagen (ocultar controles) |
| `W` | 87 | Mostrar todas las imágenes |
| `+` / teclado numérico `+` | 187 / 107 | Acelerar (salvo con `Ctrl`) |
| `−` / teclado numérico `−` | 189 / 109 | Frenar (salvo con `Ctrl`) |

Comportamiento adicional:

- **Clic sobre la imagen** (`#map3d`) equivale a `#fullScreen`.
- **Tooltips**: solo bajo `.cira.colostate.edu`; jQuery UI tooltip con `slideDown`, retardo 1 s, y **auto-ocultado a los 3 s**.
- Los `title` del HTML contienen las pistas de cada atajo; son también el texto accesible.
- `Ctrl + +` / `Ctrl + −` se dejan pasar al zoom del navegador.

---

## 9. Exportación de GIF animado

Al pulsar `#downloadLoop`:

1. `c()` detiene la reproducción.
2. Inserta un spinner (`/images/loading_spinner.gif`) en `#animatedGifWrapper`.
3. Abre `#animatedGifDialog` con ancho/alto = 80 % de la ventana (efecto `blind`, 1000 ms).
4. Ejecuta `gifshot.createGIF(...)` con:

| Parámetro | Valor |
|---|---|
| `images` | **Todas** las imágenes de `x[]` (19), como `{src, text: label}` — no solo las visibles |
| `gifWidth` / `gifHeight` | Dimensiones reales de la primera imagen (640×480) |
| `frameDuration` | `_ / 100` (con `_=336` → **3.36**) — gifshot lo usa como **repeticiones del frame**, no como segundos |
| `fontWeight` | `"bold"` |
| `fontSize` / `fontFamily` / `fontColor` | No se pasan → defaults de gifshot: `16px`, `sans-serif`, `#ffffff` |
| `textAlign` / `textBaseline` | No se pasan → `center` / `bottom` |
| `textYCoordinate` | `height − 30` |
| `waterMark` | `img` con `/images/rammb_logo.png` |
| `waterMarkWidth/Height` | `min(width,height)/8` = 60 px |
| `waterMarkXCoordinate` | `width − a − 10` |
| `waterMarkYCoordinate` | `height − a − 30` |
| `progressCallback` | `progressbar("value", 100 * progreso)` |

5. Al terminar, vacía el wrapper e inserta `<img src="data:image/gif;base64,...">`.
6. **No hay descarga automática**: el usuario debe hacer clic derecho → guardar imagen. El diálogo lo explica y recomienda Firefox si falla en Chrome.

### 9.1 Cómo usa gifshot `frameDuration` (hallazgo clave)

En gifshot 1.x, `generateGIF` ejecuta:

```js
for (var n = 0; frameDuration > n; n++) m.addFrame(...)
```

No es una duración: es el **número de copias** que se añaden de cada imagen. La duración real de cada copia la fija `interval`, que `x.js` **no pasa**, así que queda en el default **0.1 s = 100 ms**.

Con la velocidad por defecto (`_ = 336`):

- `frameDuration = 3.36` → 4 copias por imagen (`n = 0,1,2,3`).
- 19 imágenes × 4 = **76 frames** de 100 ms.
- Duración total = **7,6 s** (el loop en vivo tarda 19 × 336 ms ≈ 6,4 s).
- Cada imagen permanece 400 ms, no 336 ms.

Fórmula: `framesPorImagen = ceil(_ / 100)` y `duraciónPorImagen = 100 ms × framesPorImagen`. La exportación **cuantiza** la velocidad a pasos de 100 ms y suele quedar algo más lenta que la reproducción en vivo.

### 9.2 Medición real de la exportación

Ejecutada en Edge headless a 1280×720:

| Métrica | Valor |
|---|---|
| Archivo | `artifacts/exported-loop.gif` |
| Tamaño | **15.000.585 bytes** (~15 MB) |
| Data URL en el DOM | 20.000.802 caracteres |
| Dimensiones | 640×480 |
| Frames | **76** |
| Duración por frame | 100 ms (uniforme) |
| Duración total | **7,6 s** |
| Loop | infinito (`loop=0`) |
| Tiempo de generación | ~6 s |
| Frame 19 (VIIRS) | 4415×2533 comprimido a 640×480 → deformado; texto y logo correctos |

El frame final exportado está en `artifacts/exported-last-image-frame.png`: muestra el PNG VIIRS aplastado a 4:3, el texto `2026-07-09 04:00:07Z` en blanco abajo y el logo RAMMB de 60×60 abajo a la derecha.

**Caso borde real (velocidad máxima):** con el slider en 666, `_ = 0` → `frameDuration = 0` → el bucle de gifshot no añade **ningún** frame. La exportación termina sin imagen válida: el wrapper queda con un `<img>` vacío/1×1 y el diálogo sigue mostrando el texto de espera. No hay mensaje de error. Verificado en vivo (`artifacts/exported-loop-speedmax.gif` no se generó).

**Caso borde real (`paused_on_last`):** verificado con `bln_paused_on_last_js=1` y sin haber pulsado play: `_` es `undefined` → `frameDuration = NaN` → gifshot crea un GIF con cabecera 640×480 pero **sin ningún frame**: un data URL de 66 caracteres que decodifica a **33 bytes** (`GIF89a` + extensión de loop + trailer, sin descriptor de imagen). La interfaz muestra la imagen vacía y la barra al 100 %, sin mensaje de error.

### 9.3 Exportación en Firefox

Probada de extremo a extremo con Firefox 161 headless (snap) vía geckodriver/WebDriver, con un dataset de 5 imágenes (`number_of_images_to_display=5`):

| Métrica | Valor |
|---|---|
| Archivo | `artifacts/firefox-exported-loop-5.gif` |
| Tamaño | 2.879.193 bytes (~2,9 MB) |
| Frames | **20** (5 imágenes × 4 copias) |
| Duración | 100 ms/frame, **2,0 s** |
| Loop | infinito |
| Errores JS | ninguno |

Diferencias con Edge:

- La generación tardó **~139 s** frente a ~6 s. No es un fallo de gifshot: las imágenes se vuelven a descargar y desde este entorno el servidor tarda decenas de segundos por archivo (en la prueba de 19 imágenes la exportación seguía en progreso tras 120 s). El canvas por software de Firefox headless también ayuda a la lentitud.
- Firefox **sí renderiza** correctamente el visor y la imagen (verificado con una imagen ya cargada: `naturalWidth/naturalHeight = 640×480` y captura `artifacts/firefox-single-image.png`). La captura inicial salió en blanco solo porque los GIF aún no habían terminado de descargarse.
- El texto por frame y la marca de agua se dibujan igual que en Edge.
- El modo rock funciona: la reproducción rebota en los extremos (índices 3 → 0 → 2 con 5 imágenes).

### 9.4 Guardado manual del GIF

El guardado es una acción de interfaz del navegador (clic derecho sobre la imagen → *Guardar imagen como…*). **No es automatizable** con WebDriver ni con CDP: el diálogo es del sistema/navegador, no del DOM. Lo que sí se verificó:

- El resultado es un `<img>` normal cuyo `src` es un `data:image/gif;base64,…` **válido** (decodificado y abierto con Pillow).
- No hay `<a download>`, ni `window.open`, ni descarga automática; el diálogo del visor lo explica y sugiere Firefox si Chrome falla al guardar.
- El nombre de archivo propuesto por el navegador será genérico (no hay `download` con nombre); el usuario lo elige en el diálogo.

---

## 10. Comportamiento verificado con REA

Evidencia principal:

| Observación | Herramienta | Evidence ID |
|---|---|---|
| Inspección completa de página (DOM, accesibilidad, scripts, recursos) | `inspect_web_page` | `ev_03e1ea0c3d8b59d33556e32113cb72ee70c85d136b12c43fc38ecaae111e9fe1` |
| Captura inicial (Vivaldi) | `capture_web_screenshot` | `ev_958e67fb9699ebbebbb12b3a0398f6ccfad3640ddb4e332b5eaafcf70d1d9c60` |
| Captura final (Edge) | `capture_web_screenshot` | `ev_2d11535b6d59aa5a7ccbb6abc0c3407acf106b1302fcd7c1fe48499ccf1a59de` |
| Escenario pausa + siguiente + anterior | `capture_browser_scenario` | `ev_d0062a160d9eaaf02a1efe50d4fbcff4244d1b107728f01da6053e1a29e7796b` |
| Listeners de `#playPause` | `inspect_web_event_listeners` | `ev_2f9b62fc59ddee28b664be6f516a88d386865a65a0e9333b6c51a191cb419f11` |
| Herramientas WebMCP | `discover_webmcp_tools` | `ev_fb8c2971e6734f88910b7695734d684f82f817008d72ecc4a55cecd5bcb4370b` |
| Ejecución/cobertura JS | `observe_web_execution` | `ev_fc42139f9a60303e1b18437934f0337dbeac9cb6442fa21c1289d0c56c638b19` |
| Exportación de scripts | `export_web_scripts` | manifiesto en `web-scripts/manifest.json` |

Resultados concretos:

- Título: `RAMMB: HTML5 Image Looper - ramsdis/online/images/`.
- Estado inicial: reproduciendo, slider en 0, `#imageryTime` = `2026-05-29 17:50:20Z`, `#map3d.src` = `/ramsdis/online/images//rmtcsasec3vis04_20260529175020.gif`.
- Tras clic en `#playPause`: etiqueta pasa a `<span class="ui-button-text">(P)lay</span>` (detenido).
- `#next` y `#previous` actualizan `src` y hora; el slider refleja el índice.
- Listeners de `#playPause`: todos delegados por jQuery 1.11.1 (`click`, `mouseover/out`, `focus/blur`, `mousedown/up`, `keydown/up`, `remove`), sin handlers nativos propios.
- `#map3d`: un único listener `click` (jQuery) → fullscreen.
- **WebMCP: 0 herramientas** declaradas por la página.
- Sin peticiones de red atribuibles a la app durante la observación (solo recursos estáticos ya cargados), sin consola, sin errores, sin `localStorage`, sin workers propios.
- Cobertura de ejecución confirma que el código activo es jQuery + `x.js`; no hay lógica oculta en otros scripts.
- Estados adicionales verificados por CDP directo sobre Edge: frame 19 deformado, panel avanzado abierto, modo solo-imagen y exportación GIF real (ver §7.1 y §9.2). Capturas y GIF en `artifacts/`.
- Fuera de REA se usaron HTTP directo (contrato de `loop.asp`, §3.1), CDP sobre Edge (móvil, flags de carga, exportación) y WebDriver/geckodriver sobre Firefox (§9.3).

---

## 11. Rarezas, deuda técnica y decisiones para el clon

1. **Doble barra en URLs de imágenes** (`images//archivo`). Replicar o normalizar; el servidor acepta ambas.
2. **`frameDuration` no son segundos, son repeticiones**: `_/100` produce `ceil(_/100)` copias de 100 ms por imagen. Con el intervalo real por defecto (336 ms) → 4 copias → GIF de 76 frames, 7,6 s y ~15 MB. A velocidad máxima (`_=0`) **no se genera ningún frame**.
3. **`setInterval` con 0 ms** en el extremo rápido del slider: el navegador lo limita (~4 ms). Puede saturar en loops largos.
4. **Gates por hostname y extensión**: sin `.cira.colostate.edu` no hay teclado ni tooltips; sin path `.asp` no hay botones. El clon debe desacoplarlos.
5. **IDs duplicados en HTML comentado** (`#advancedControlWrapper` aparece dos veces, una comentada). No afecta en runtime, pero conviene limpiarlo.
6. **`height:100%` en la columna de controles** provoca scrollbars y recorte del logo en alturas pequeñas. Si se busca fidelidad visual exacta, mantener; si no, corregir.
7. **Etiquetas de tiempo duplicadas** (17 frames con la misma hora): el panel avanzado muestra 17 labels idénticas; es correcto según el diseño actual.
8. **Solo se ocultan imágenes en reproducción automática**: `#disableImage` no afecta a los botones siguiente/anterior (documentado en el propio `title`).
9. **El botón `All (C)ontrols`** en realidad oculta controles para ver la imagen más grande; el nombre es engañoso.
10. **Sin accesibilidad formal**: los controles son `<button>`/`<input>` con `title`, pero no hay `aria-*` propios ni `role`s; los sliders de jQuery UI aportan `aria-valuenow` etc.
11. **Analítica**: gtag `G-YX2QTKQHCF`. Prescindible en el clon.
12. **Logo RAMMB** enlaza a `http://rammb.cira.colostate.edu/` y se usa también como marca de agua del GIF.
13. **Disclaimer** enlaza a `/resources/experimental_products_disclaimer.asp` (ruta del sitio original).
14. **La primera imagen define el tamaño**: si el primer archivo no es 640×480, todo el layout y el GIF se adaptan a él, no a `int_image_width_js/height_js`.
15. **Mezcla de relaciones de aspecto**: el PNG VIIRS (4415×2533) se deforma a 4:3 porque `#map3d` tiene width/height fijos. Ocurre en pantalla y en el GIF.
16. **Salir de modo solo-imagen deja `display:block`** en `#controlWrapper` (`.show()` pisa el `inline-block` inicial). Sin efecto visual porque el ancho va inline, pero es observable.
17. **Los checkboxes del panel avanzado no existen en el HTML servido**: se crean por JS. Si `x.js` falla, no hay controles avanzados ni imágenes precargadas.
18. **`#pluginWrapper` permanece oculto hasta que carga la primera imagen**: `h()` solo se ejecuta en el `onload` de esa imagen. Si falla, la página queda en blanco (inferido del flujo de código).
19. **`data_folder` permite traversal** (`?data_folder=../../images` lista archivos fuera de la carpeta) y devuelve **HTTP 500** con rutas absolutas o valores no numéricos en `width`/`height`. No replicar el traversal.
20. **`number_of_images_to_display=0`** genera una página con `str_filenames_js = ""`; `x[0]` no existe y el visor no inicializa (página en blanco). Sin validación en servidor ni en cliente.
21. **`paused_on_last=1` deja la etiqueta en `Sto(p)`** aunque está pausado, y **rompe la exportación GIF** si no se ha pulsado play antes: `_` es `undefined` → GIF de 33 bytes sin frames.
22. **Sin `<meta name="viewport">`**: en un iPhone real/emulado el layout se calcula con un viewport virtual de 980 px, no con el ancho de pantalla; `extraTall` solo agranda tipografías y sliders.

---

## 12. Guía de reconstrucción 1:1

### 12.1 Módulos sugeridos

| Módulo | Responsabilidad |
|---|---|
| `config` | Lista de imágenes, carpeta, servidor, tamaño, velocidad, flags |
| `data` | Construcción de `frames[]` con `filename`, `label`, `display` |
| `time-label` | Parser de timestamps (14/12/13/11/8/7 dígitos + tabla juliana) |
| `layout` | Cálculo `controlSide`/`controlBottom`, escala entera, modo solo-imagen |
| `player` | Estado `index`, `direction`, `mode`; `start/stop/step/advance/boundary` |
| `slider` | jQuery UI o equivalente; sincronización bidireccional con el player |
| `speed` | Mapeo `666 − valor` → ms; teclas ±10 |
| `visibility` | Checkboxes por imagen, `showAll`, recálculo de `g`/`f` |
| `gif-export` | gifshot con marca de agua, texto por frame y progreso |
| `input` | Teclado, clic en imagen, tooltips |
| `analytics` | (Opcional) gtag |

### 12.2 Checklist de fidelidad

- [ ] Misma jerarquía DOM e IDs (`#pluginWrapper`, `#map3d`, `#controlWrapper`, etc.).
- [ ] Mismos textos exactos de botones, labels y `title` (incluidas mayúsculas entre paréntesis).
- [ ] Mismo orden de imágenes y misma formación de URL con doble barra.
- [ ] Misma semántica de `loop` / `rock` / `rev`, incluido el salto en bordes y el reinicio tras `_`.
- [ ] Mismo mapeo de velocidad (`666 − valor`, min 50, max 666, step 10, inicial `666−333` que jQuery UI alinea a 330 → 336 ms).
- [ ] Contrato de servidor equivalente: `data_folder`, `width`, `height`, `number_of_images_to_display` (default 20) y `loop_speed_ms` (default 333), con los mismos defaults.
- [ ] Mismos atajos de teclado y mismo `preventDefault` solo en espacio.
- [ ] Mismo comportamiento de `disableImage` (solo afecta a la reproducción automática).
- [ ] Mismo layout responsivo side/bottom, modo solo-imagen y `extraTall` móvil (viewport virtual de 980 px si se omite `meta viewport`).
- [ ] Misma exportación GIF: todas las imágenes, marca de agua 60 px abajo-derecha, texto blanco 16 px centrado abajo, diálogo 80 %, sin descarga automática.
- [ ] Decidir si se replica el mecanismo real de gifshot (repeticiones de 100 ms, GIF de 76 frames y ~15 MB) o se corrige a una duración por frame exacta.
- [ ] Decidir si se replica el fallo de exportación a velocidad máxima (`frameDuration=0` → sin frames) o se corrige.
- [ ] Mismo panel avanzado: 19 checkboxes generados por JS, 2 columnas y etiquetas de hora repetidas.
- [ ] Mismo comportamiento de imagen fija 4:3 aunque el archivo tenga otra relación de aspecto.
- [ ] Modo solo-imagen: controles ocultos, imagen centrada y sin ampliar más allá de la altura.
- [ ] Flags de carga: `bln_full_screen_js=1` arranca en solo-imagen; `bln_paused_on_last_js=1` arranca en la última (decidir si se replica el label `Sto(p)` desincronizado y el GIF vacío).
- [ ] Mismo resaltado amarillo de la etiqueta actual en el panel avanzado.
- [ ] Tooltips con retardo 1 s y auto-ocultado 3 s.
- [ ] Autoplay al cargar (o pausa en el último si `bln_paused_on_last_js=1`).

### 12.3 Qué se puede omitir sin perder comportamiento

- ASP: basta un HTML estático con el bloque de config.
- gtag y el pixel de analítica.
- `jquery_touch-punch` si se usa jQuery UI moderno o se implementan sliders propios con soporte táctil nativo.
- El gate por hostname/extensión.
- jQuery UI si se reimplementan sliders/diálogo; pero para 1:1 visual conviene conservar el tema Smoothness 1.10.4.

---

## 13. Artefactos y archivos de referencia

```
rea-analysis/
├── FINDINGS.md                       (este documento)
├── artifacts/
│   ├── loop-initial.png              captura inicial (Vivaldi, 753×482)
│   ├── loop-edge.png                 captura final (Edge, 772×496)
│   ├── loop-last-frame.png           frame 19 (VIIRS) deformado a 4:3 (1280×720)
│   ├── loop-advanced-open.png        panel avanzado con 19 checkboxes
│   ├── loop-fullscreen.png           modo solo-imagen centrado
│   ├── exported-loop.gif             GIF real generado (76 frames, ~15 MB)
│   ├── exported-last-image-frame.png frame 19 dentro del GIF exportado
│   ├── (exported-loop-speedmax.gif)  no se generó: fallo a velocidad máxima
│   ├── flag-paused-last.png          carga con paused_on_last=1 (label Sto(p) desincronizado)
│   ├── flag-fullscreen.png           carga con full_screen=1 (solo-imagen desde el inicio)
│   ├── flag-both.png                 ambas flags a la vez
│   ├── mobile-emulation.png          iPhone emulado: extraTall controlBottom, 1170×2532
│   ├── firefox-single-image.png      render correcto en Firefox 161 headless
│   ├── firefox-loaded.png            primera captura Firefox (imágenes aún sin cargar)
│   ├── firefox-rock.png              modo rock en Firefox
│   └── firefox-exported-loop-5.gif   exportación Firefox: 20 frames, 2 s, ~2,9 MB
├── reference/
│   ├── loop.asp.html                 HTML exacto servido
│   ├── html5_looper.css              CSS de layout
│   ├── reset.css                     reset de Meyer
│   ├── x.js                          lógica completa (código minificado original)
│   └── sample.gif                    primer frame (GIF87a 640×480, 1 frame)
└── web-scripts/                      scripts exportados por REA
    ├── manifest.json                 URLs, hashes y rutas
    ├── origins/.../gifshot.min.js
    ├── origins/.../jquery.ui.touch-punch.min.js
    └── isolated/source-*.js          gtag, config, detección móvil, x.js
```

Archivo de inspección completo de REA:
`/home/rook/.local/share/opencode/tool-output/tool_253560e2f001T8LXjcNZVl54E8`
(incluye DOM con 327 nodos, árbol de accesibilidad con 156 nodos, inventario de scripts y recursos).

---

## 14. Limitaciones del análisis

- La observación de red de REA se activa al adjuntarse; no captura la carga inicial completa. La lista de recursos se reconstruyó desde el DOM y desde descargas directas, no desde HAR. Dos `HEAD` de imágenes agotaron el tiempo de espera, aunque un primer barrido confirmó `200` para las 19.
- La exportación GIF se probó de extremo a extremo en Edge (76 frames, 100 ms, 7,6 s, 15 MB) y en Firefox (20 frames, 2 s, ~2,9 MB con 5 imágenes). También se verificaron los fallos a velocidad máxima y con `paused_on_last=1` sin play.
- El **guardado manual** del GIF (clic derecho → *Guardar imagen como…*) es UI del navegador y no se puede automatizar; se verificó el data URL y la ausencia de descarga automática, no el diálogo del sistema.
- Los estados de UI, el móvil, las flags y las mediciones de exportación se obtuvieron con CDP/WebDriver sobre Edge y Firefox; la inspección estructural principal sí se hizo con REA.
- El móvil se probó con emulación de iPhone (UA, 390×844, DPR 3, touch), no en un dispositivo físico. `extraTall` y el viewport virtual de 980 px quedan verificados por comportamiento, no por hardware.
- El contrato de `loop.asp` se probó con `rmtc`, `goes-16` y casos inválidos; no se recorrieron todas las carpetas del sitio. El comportamiento de validación (500, defaults, traversal) es estable en las pruebas.
- No se probó Safari, ni el guardado del GIF en Chrome/Firefox desde la UI, ni sesiones/referrers particulares.
- No se hizo análisis del resto del sitio RAMMB ni de los productos que alimentan las imágenes; el alcance es exclusivamente el visor.

---

## 15. Conclusión

El visor es un ejemplo muy compacto de "reproductor de secuencia de imágenes" del lado del cliente:

- **Contrato mínimo con el servidor**: `loop.asp` genera la lista de nombres y la configuración desde la query (`data_folder`, `width`, `height`, `number_of_images_to_display`, `loop_speed_ms`); un clon estático necesita sustituir esa capa.
- **Animación trivial pero efectiva**: intercambio de `src` sobre una sola `<img>` precargada.
- **UI construida casi por completo con jQuery UI**: sliders, botones, diálogo y progressbar.
- **Exportación GIF 100 % cliente** con gifshot y marca de agua; en la práctica genera 76 frames de 100 ms (~15 MB) y falla con `frameDuration=0` o `NaN`.
- **Cinco trampas** para una réplica exacta: `frameDuration` como contador de repeticiones (con GIF vacío en los casos límite), mezcla de relaciones de aspecto (VIIRS 4415×2533), gates de hostname/extensión, cambio de `display` al salir de modo solo-imagen y etiqueta `Sto(p)` desincronizada con `paused_on_last`.

Con los archivos de `reference/` y este documento, la reconstrucción 1:1 es directa y no requiere acceso al backend original.
