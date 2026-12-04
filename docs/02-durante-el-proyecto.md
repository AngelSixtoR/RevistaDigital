# 02 · Durante el proyecto — Desarrollo e integración

> **Fase:** ejecución (construcción, colaboración e integraciones).
> **Objetivo de este documento:** describir cómo se llevó a la práctica el plan: el prototipo inicial, la estandarización del contenido, el flujo de colaboración con *pull requests*, la integración de Google Analytics, Supabase y el componente de calificaciones, así como las pruebas y correcciones realizadas.
>
> Documentos relacionados: [`01-antes-del-proyecto.md`](01-antes-del-proyecto.md) (planificación) y [`03-despues-del-proyecto.md`](03-despues-del-proyecto.md) (resultados). La guía técnica de uso diario está en el [`README.md`](../README.md).

---

## 1. Resumen

El desarrollo se organizó en fases incrementales: primero un **prototipo funcional** del sitio y del lector, publicado de inmediato en GitHub Pages; después la **estandarización** para que cada equipo pudiera aportar su artículo sin romper el diseño; luego la **integración por pull requests**; y finalmente las **integraciones transversales** (analítica, calificaciones, infografías) y el **control de calidad**.

El resultado de esta fase fue un sitio estático con **12 artículos**, **10 infografías** en carrusel, **calificaciones** por artículo y general, **analítica** activa y un conjunto de auditorías automatizadas para verificar enlaces, etiquetas de GTM y ajuste de páginas en escritorio y móvil.

---

## 2. Cronología general

| Fase | Actividad principal | Resultado |
|---|---|---|
| 0 | Prototipo del sitio y primer despliegue | URL pública de prueba con el lector |
| 1 | Estructura de artículo, plantilla y reglas | `articulos/plantilla.html`, `js/articulos.js` |
| 2 | Aportaciones por equipo vía PR | Artículos integrados a `main` |
| 3 | Analítica con GTM + GA4 | Medición de tráfico activa |
| 4 | Supabase + calificaciones | Votos persistentes por artículo |
| 5 | QA: lector, móvil, enlaces, ajuste | Correcciones y auditorías |
| 6 | Promoción (TikTok y difusión) | [POR COMPLETAR] |

> Fechas exactas de cada fase: **[POR COMPLETAR]**.

---

## 3. Fase 0 — Prototipo y primer despliegue

El punto de partida fue un **prototipo del sitio y del lector** presentado al equipo. Ese prototipo ya incluía:

- Página principal con presentación, sección de artículos e infografías.
- Un **lector tipo revista** con efecto de volteo de páginas.
- Tema oscuro con acento cian y tipografías Space Grotesk / Inter.
- Estructura de carpetas pensada para GitHub Pages (`css/`, `js/`, `articulos/`, `infografias/`, `assets/`).
- Archivo `.nojekyll` para que Pages sirviera los archivos sin procesarlos con Jekyll.

Fue uno de los **primeros despliegues reales en GitHub Pages** del proyecto: sirvió para validar la idea, mostrar el potencial a los demás equipos y acordar el formato de los artículos. La retroalimentación de esa presentación definió la plantilla y las reglas de la siguiente fase.

**Decisiones tomadas a partir del prototipo**

- Mantener el lector basado en una librería de volteo (PageFlip) en lugar de animaciones propias.
- Servir todo desde un único `index.html` que genera las tarjetas desde un catálogo en JavaScript.
- Un archivo HTML independiente por artículo, para que cada equipo trabajara sin conflictos.

![Portada del sitio publicado](../assets/img/RevistaIA01.png)

*Figura 1. Portada del sitio publicado: hero de presentación, navegación y primeras tarjetas de artículos.*

---

## 4. Fase 1 — Estandarización del contenido

Para que 12 autores distintos produjeran un resultado homogéneo se definió una **plantilla** y un conjunto de reglas.

### 4.1 Estructura de un artículo

```html
<div id="revista">
  <div class="pagina portada-revista" data-density="hard" style="--c1:#...; --c2:#...;">
    <!-- Título, autor(es), categoría -->
  </div>

  <div class="pagina"><!-- contenido de la página 1 --></div>
  <div class="pagina"><!-- contenido de la página 2 --></div>
  <!-- ... -->

  <div class="pagina contra-revista" data-density="hard">
    <!-- Contraportada -->
  </div>
</div>
```

### 4.2 Reglas acordadas

- **Portada y contraportada** llevan `data-density="hard"` (no se quita): son las tapas duras de la revista.
- Las **páginas de contenido se numeran solas**; no se escriben números a mano.
- **Máximo ~120 palabras por página**; si el contenido crece, se agrega otra página.
- Los recursos se referencian con `../` porque el artículo vive en `articulos/`.
- Los estilos propios se prefijan con `.art-N`; el color de acento se define con `body.art-N { --accent: ... }`.
- Se editan `<title>`, meta descripción, el título de la barra del lector y los colores `--c1/--c2` de la portada.

### 4.3 Catálogo de artículos

Las tarjetas de la portada **no** se escriben en `index.html`: se generan desde el arreglo `ARTICULOS` en `js/articulos.js`. Cada entrada contiene:

```js
{
  href: "articulos/articulo-N.html",
  portada: "TEXTO",
  clasePortada: "portada-N",
  imagen: "portadas/portadaN.png",
  categoria: "Categoría",
  fecha: "MM · AAAA",
  titulo: "Título del artículo",
  resumen: "Una frase corta para la tarjeta."
}
```

Ventajas de este enfoque:

- Un solo punto de integración por artículo (menos conflictos en `index.html`).
- Orden automático por número de artículo.
- Posibilidad de usar una **imagen de portada** en lugar de solo un degradado.

### 4.4 El README como documentación viva

El [`README.md`](../README.md) se mantuvo actualizado durante todo el proyecto con:

- Estructura de carpetas.
- Pasos para crear un artículo a partir de la plantilla.
- Cómo registrar el artículo en `js/articulos.js`.
- Flujo de *fork* → rama → *pull request*.
- Cómo agregar infografías.
- Despliegue en GitHub Pages.
- Configuración de GTM.
- Cómo verificar el sitio en local.

Esto permitió que nuevos integrantes se incorporaran sin depender de una persona.

---

## 5. Fase 2 — Colaboración mediante pull requests

### 5.1 Flujo de trabajo

1. **Fork** del repositorio en GitHub.
2. **Clonar** el fork en local.
3. Crear una **rama** descriptiva (`articulo-mi-tema`).
4. Subir el HTML del artículo a `articulos/` y agregar su entrada en `js/articulos.js`.
5. **Commit** y **push** a la rama del fork.
6. Abrir un **pull request** hacia `main` del repositorio original.
7. **Revisión** por parte de la coordinación del sitio.
8. **Merge** a `main` (lo que dispara la publicación en Pages).

Reglas del equipo:

- **Nunca** se sube directo a `main`.
- **Un PR = un artículo** (solo los archivos del autor).
- Si la rama quedó desactualizada, se actualiza con `git pull origin main` antes del PR.

### 5.2 Bitácora de integraciones

Los PRs reflejan el avance real del proyecto. La siguiente tabla resume las integraciones (se omiten nombres de personas; se conservan las ramas como evidencia del flujo):

| PR | Rama / tema | Aporte |
|---|---|---|
| #1 | `articulo-algoritmos-geneticos-redes-neuronales` | Artículo de algoritmos genéticos y redes neuronales |
| #2 | `articulo-tema-e` | Artículo temático |
| #3 | `articulo-mineria-datos` | Artículo de minería de datos (incluyó resolución de conflicto en `index.html`) |
| #4 | `main` (infografías + artículo 7) | Infografías nuevas y artículo |
| #5 | `main` | Renombre de un artículo a `articulo-12.html` |
| #6 | `articulo-8-multimodal` | Artículo de IA multimodal |
| #8 | `articulo-11` | Artículo 11 (con correcciones) |
| #9 | `articulo-9-agentic-ai` | Artículo de Agentic AI |
| #10 | `articulo-robotica` | Artículo de robótica inteligente |
| #11 | `articulo-marco` | Artículo temático |
| #12 | `infografia-marco` | Infografía NLP / LLM / RAG / Vector Search |
| #13 | `articulo-4` | Artículo 4 y su portada |

> El PR #7 no aparece en el historial de *merges* (probablemente cerrado o reemplazado). Las fechas de cada integración están en el historial de Git: `git log --merges`.

### 5.3 Conflictos y su resolución

El conflicto más común fue en `index.html` (cuando aún se editaba a mano) y en `js/articulos.js` (varias entradas agregadas en la misma zona). Se resolvió:

- Migrando la generación de tarjetas a `js/articulos.js` para reducir ediciones del HTML.
- Revisando el PR contra `main` antes del *merge*.
- Actualizando la rama del autor antes de integrar.

También hubo renombres para mantener el orden numérico (por ejemplo, un artículo pasó a `articulo-12.html` y otro de `articulo-14.html` a `articulo-3.html`), ajustando las referencias en el catálogo.

---

## 6. Fase 3 — Integraciones transversales

### 6.1 Google Analytics 4 mediante Google Tag Manager

**Objetivo:** medir usuarios, páginas vistas, fuentes de tráfico y eventos sin duplicar código de medición en cada artículo.

**Pasos realizados**

1. **Crear la propiedad de GA4** y su flujo de datos (sitio web) para obtener el identificador de medición.
2. **Crear el contenedor de Tag Manager** con el ID **`GTM-5WLS67NW`**.
3. En GTM, crear la etiqueta **"Google Analytics: GA4 Configuration"** con el ID de medición y el disparador **All Pages**.
4. Usar **Preview / Tag Assistant** para validar que la etiqueta dispara.
5. **Publicar** una versión del contenedor.
6. Insertar el *snippet* de GTM en **todas** las páginas:
   - Script `gtm.js` en el `<head>`.
   - `<noscript>` con el iframe justo después de `<body>`.
   - Incluido también en `articulos/plantilla.html` para que los artículos nuevos lo hereden.
7. **Verificación automatizada:** un script de auditoría comprueba que cada página tenga exactamente **2 apariciones** de GTM (head + noscript). Resultado: `GTM=2` en `index.html` y en los 12 artículos.

**Qué se mide**

- Usuarios activos y nuevos.
- Tiempo medio de interacción.
- Número de eventos.
- Páginas más vistas (portada vs. artículos).
- Adquisición (fuente/medio: directo, Instagram, GitHub, Facebook, LinkedIn, WhatsApp).
- Geografía (ciudad) e idioma.

**Por qué GTM y no el código directo de GA4:** centraliza la configuración, permite cambiar o añadir etiquetas sin tocar los HTML y reduce el riesgo de inconsistencias entre páginas.

### 6.2 Supabase y el componente de calificaciones

**Objetivo:** permitir que cualquier lector califique la revista y cada artículo de 1 a 5 estrellas, con un voto por usuario, sin construir un backend.

**Paso 1 — Proyecto y credenciales**

- Se creó un proyecto en Supabase.
- Se obtuvieron la **URL** del proyecto y la **clave publicable** (`publishable key`), que son seguras para el cliente porque la seguridad real recae en RLS.

**Paso 2 — Modelo de datos**

```sql
-- Catálogo de contenidos calificables
create table contenidos (
  id   bigint generated by default as identity primary key,
  slug text unique not null
);

-- Votos
create table calificaciones (
  id           bigint generated by default as identity primary key,
  contenido_id bigint not null references contenidos(id),
  usuario_id   uuid   not null,
  puntuacion   smallint not null check (puntuacion between 1 and 5),
  creado_en    timestamptz default now(),
  unique (contenido_id, usuario_id)
);
```

Cada artículo y la propia revista tienen una fila en `contenidos` con un `slug` (por ejemplo `revista`, `articulo-2`, `articulo-9`).

**Paso 3 — Autenticación anónima**

- Se habilitó el proveedor **Anonymous Sign-Ins** en Supabase Auth.
- El cliente obtiene (o crea) una sesión anónima y usa `auth.uid()` como `usuario_id`, lo que permite **un voto por usuario y contenido** sin pedir correo ni contraseña.

**Paso 4 — Seguridad con RLS**

- Lectura pública de `calificaciones` y `contenidos`.
- Inserción permitida solo a usuarios autenticados (incluidos los anónimos) y con la restricción de que `usuario_id = auth.uid()`.
- Restricción `unique (contenido_id, usuario_id)` para impedir votos duplicados; el cliente hace *upsert* para actualizar el voto si el usuario cambia de opinión.

**Paso 5 — Cliente de Supabase**

Archivo `js/supabase-config.js`:

```js
import { createClient } from 'https://esm.sh/@supabase/supabase-js@2';

export const MODO = 'supabase';
export const SUPABASE_URL = 'https://<proyecto>.supabase.co';
export const SUPABASE_PUBLISHABLE_KEY = '<clave-publicable>';

export const supabase = MODO === 'supabase'
  ? createClient(SUPABASE_URL, SUPABASE_PUBLISHABLE_KEY)
  : null;
```

El cliente se carga como **módulo ES** desde `esm.sh` para no tener que empaquetar dependencias. Existe un modo `demo` (sin Supabase) que usa datos en memoria como respaldo para pruebas.

**Paso 6 — Componente de calificaciones**

- `js/calificaciones.js` busca todos los elementos `[data-contenido]` de la página y monta el componente en cada uno.
- Flujo:
  1. Resuelve el `slug` a `contenido_id` (con caché).
  2. Obtiene/crea la sesión anónima.
  3. Consulta los votos **paginando de 1000 en 1000** para calcular promedio y total sin depender del límite por defecto.
  4. Consulta el voto del usuario actual (si existe) para preseleccionar estrellas.
  5. Al enviar, hace *upsert* del voto y refresca promedio y total.
- `css/calificaciones.css` define estrellas, mensajes de estado y botón.

**Paso 7 — Incrustación en las páginas**

En cada artículo (y en la portada para la revista general) se agregó:

```html
<link rel="stylesheet" href="../css/calificaciones.css">

<!-- ... dentro del contenido ... -->
<div data-contenido="articulo-9"></div>

<script type="module" src="../js/calificaciones.js"></script>
```

La portada usa `data-contenido="revista"`.

**Paso 8 — Verificación**

- El componente renderiza encabezado, subtítulo, 5 estrellas, mensaje de selección, estadísticas (`★ promedio / 5 · N calificaciones`) y botón "Enviar calificación".
- Se comprobó la conexión con Supabase y la lectura de estadísticas.
- Se documentó que cada `slug` debe existir en la tabla `contenidos` para que el voto funcione.

### 6.3 Infografías con PhotoSwipe

- Las infografías se colocan en `infografias/` (SVG preferentemente).
- En `index.html`, dentro del carrusel, cada tarjeta `<a class="tarjeta-info">` declara `data-pswp-width` y `data-pswp-height` con las dimensiones reales.
- `js/infografias.js` maneja el carrusel (flechas y puntos) y PhotoSwipe aporta el visor con zoom y gestos.
- Se usó `loading="lazy"` para no bloquear la carga con imágenes grandes.

---

## 7. Fase 4 — Control de calidad y correcciones

### 7.1 Tarjetas con imagen de portada

Se evolucionó de tarjetas con degradado y texto a **tarjetas con imagen de portada** (`con-foto`), usando `background-size: contain` para no recortar las portadas. La imagen se toma del campo `imagen` del catálogo (`portadas/portadaN.png`).

![Rejilla de artículos con tarjetas ilustradas](../assets/img/RevistaIA02.png)

*Figura 2. Rejilla de artículos: cada tarjeta muestra imagen de portada, categoría, fecha, título y resumen.*

### 7.2 Corrección del color de las portadas

**Síntoma:** todas las portadas de los artículos se veían con el mismo azul por defecto, ignorando los colores `--c1/--c2` definidos en el HTML.

**Causa:** la librería de volteo, al dibujar las páginas duras, reescribe el atributo `style` (`cssText`) de la página y **eliminaba las variables CSS en línea** de la portada.

**Solución:** en `js/lectura.js` se leen los colores en línea de cada portada y se instala un `MutationObserver` sobre el atributo `style` que **restaura** `--c1/--c2` cuando la librería los borra (solo si faltan, para evitar bucles). Se verificó por capturas que cada artículo conserva su degradado, incluso después de pasar de página y volver.

> No se podía asignar el color por clase del `body` porque varios artículos comparten la misma clase (por ejemplo, `art-6`), lo que provocaba colisiones. El observador resuelve el problema sin tocar la librería.

### 7.3 Sistema de ajuste de páginas

Para evitar que el contenido se desbordara o quedara diminuto, se implementó un sistema de ajuste automático en `js/lectura.js`:

- Mide cada página de contenido con `height:auto` y compara `scrollHeight` contra la altura real del lector.
- Aplica clases de ajuste (`fit-*`) y, si hace falta, habilita desplazamiento interno (`pagina-scroll`).
- Recalcula al cambiar de orientación, al redimensionar y cuando las fuentes terminan de cargar.
- Se añadieron protecciones para imágenes, tablas y bloques de código (`max-height` con `!important` cuando era necesario).

Resultado de la auditoría: **0 páginas desbordadas** en escritorio para los 12 artículos y **0 desbordes** en la simulación móvil de 390×844.

### 7.4 Correcciones de móvil

- Tipografía y espaciado específicos para pantallas pequeñas.
- Rejillas de dos columnas en móvil para componentes que en escritorio usan más columnas (por ejemplo, `.art-grid`), mediante una regla con especificidad suficiente (`#revista .pagina .art-grid`) dentro de `@media (max-width: 640px)`.
- Corrección de colores de texto en tarjetas pastel del artículo 12 para garantizar contraste.
- Verificación de flechas, teclado y swipe en orientación vertical.

### 7.5 Navegación del lector

- Flechas laterales, teclado (←/→) y swipe.
- Se ajustó la configuración de la librería para que el botón "anterior" funcionara correctamente en modo retrato (la librería usa un punto de clic que en móvil no caía en la esquina).
- El contador de páginas se actualiza con cada cambio y muestra el rango en escritorio y la página individual en móvil.
- La revista permanece en la portada al cargar; solo las flechas/teclado cambian de página.

### 7.6 Reorganización y renombres

- Se renombró `articulos/articulo-14.html` a `articulos/articulo-3.html` y se actualizó su entrada en `js/articulos.js`.
- Se ajustó el orden y las imágenes del catálogo (incluida la reasignación de portadas para evitar duplicados).
- Se normalizó la tarjeta de la infografía de NLP para que coincidiera con el resto del carrusel.

### 7.7 Auditorías automatizadas

Para sostener la calidad con muchos archivos se crearon verificaciones con Chrome en modo *headless* y scripts auxiliares:

| Verificación | Qué comprueba | Resultado |
|---|---|---|
| Enlaces y GTM | Recursos/enlaces existentes y 2 snippets de GTM por página | 0 enlaces rotos, `GTM=2` en todas |
| Ajuste en escritorio | Páginas que desbordan en cada artículo | 0 desbordes |
| Ajuste en móvil | Simulación real de 390×844 dentro de un iframe | 0 desbordes |
| Tarjetas | Número, orden, imagen y texto de las tarjetas | 12 tarjetas correctas |
| Flechas | Que los botones invoquen el cambio de página | Funcional |
| Errores JS | Errores de ejecución en el lector | Sin errores |

> Nota técnica: en pruebas automatizadas con Chrome *headless* conviene simular el móvil dentro de un iframe de tamaño fijo, porque `--window-size` tiene un ancho mínimo (~500 px) que falsea las capturas a 390 px.

---

## 8. Problemas encontrados y soluciones

| Problema | Causa | Solución |
|---|---|---|
| Todas las portadas en azul | La librería borraba `--c1/--c2` del `style` | `MutationObserver` que restaura las variables |
| Texto cortado en algunas páginas | Contenido excedía la altura de la página | Sistema `fit-*` + `pagina-scroll` + regla de palabras por página |
| Botón "anterior" no respondía en móvil | Configuración de clic de la librería en retrato | Ajuste de `disableFlipByClick` y manejo por flechas |
| Tarjetas sin imagen o con imagen recortada | Faltaban rutas/`background-size` | Campo `imagen` y `background-size: contain` |
| Catálogo sin tarjetas | Error de sintaxis en `js/articulos.js` | Corrección del objeto y `node --check` |
| Conflictos en `index.html` | Edición manual simultánea | Catálogo en JS y PRs pequeños |
| Componente de calificaciones sin datos | `slug` inexistente en `contenidos` | Alta del `slug` en Supabase |
| Capturas móviles incorrectas | Ancho mínimo de Chrome headless | Simulación con iframe de 390×844 |
| Fuentes externas retrasan capturas | Google Fonts en headless | Espera a `document.fonts.ready` y bloqueo de fuentes en pruebas |

---

## 9. Buenas prácticas adoptadas

- **Un artículo, un archivo, un PR.**
- **No tocar** el lector ni archivos de otros equipos sin coordinación.
- **Rutas relativas** siempre, para que el sitio funcione en local y en Pages.
- **Plantilla** como única fuente de estructura.
- **Documentación viva** en el `README.md`.
- **Verificación antes del merge:** enlaces, GTM, ajuste y lectura.
- **Seguridad:** solo la clave publicable de Supabase en el cliente; permisos con RLS.
- **Accesibilidad básica:** contraste, textos alternativos, navegación por teclado en el lector.

---

## 10. Estado al cierre de esta fase

- Sitio publicado y estable en GitHub Pages.
- 12 artículos integrados, con portada, contenido y contraportada.
- 10 infografías en carrusel con visor y zoom.
- Calificaciones funcionando (revista + artículos) con Supabase.
- Analítica activa con GTM/GA4.
- Auditorías en verde: enlaces, GTM, ajuste en escritorio y móvil, tarjetas y flechas.
- Documentación técnica (`README.md`) y de proceso (`docs/`) disponibles.

El detalle de resultados y métricas se encuentra en [`03-despues-del-proyecto.md`](03-despues-del-proyecto.md).
