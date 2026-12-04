# 03 · Después del proyecto — Resultados, promoción y conclusiones

> **Fase:** cierre (publicación, difusión, medición y retrospectiva).
> **Objetivo de este documento:** registrar el estado final del proyecto, los resultados obtenidos en Google Analytics 4 y en el sistema de calificaciones, la estrategia y resultados de promoción en TikTok y entre la comunidad estudiantil, las lecciones aprendidas y el trabajo futuro.
>
> Documentos relacionados: [`01-antes-del-proyecto.md`](01-antes-del-proyecto.md) (planificación) y [`02-durante-el-proyecto.md`](02-durante-el-proyecto.md) (ejecución). La guía técnica está en el [`README.md`](../README.md).

---

## 1. Resumen

El proyecto concluyó con una **revista digital pública** sobre Inteligencia Artificial, con 12 artículos, 10 infografías, un lector con efecto de volteo, analítica activa y un sistema de calificaciones conectado a Supabase. En el periodo medido, el sitio registró **238 usuarios activos** (221 nuevos), **3,9 mil eventos** y un tiempo medio de interacción de **1 minuto con 06 segundos**. El sistema de calificaciones acumuló **152 calificaciones generales** a la revista y **331 calificaciones** distribuidas entre los artículos.

La difusión combinó **un video en TikTok** (según lo especificado) y el **boca a boca entre compañeros de la carrera y de otras carreras**, lo que se refleja en el peso del tráfico directo y de Instagram en la analítica.

> **Nota sobre los datos:** las cifras de Google Analytics corresponden a la captura del **4 de diciembre de 2026**, con periodo **6 de noviembre – 3 de diciembre de 2026**. Las cifras de calificaciones se consultaron directamente a Supabase el **4 de diciembre de 2026**. Los datos de TikTok se completarán más adelante (marcados como `[POR COMPLETAR]`).

---

## 2. Entregable final

| Componente | Estado |
|---|---|
| Sitio publicado en GitHub Pages | Publicado |
| Artículos | 12 (`articulo-2` a `articulo-13`, sin `articulo-1`) |
| Infografías en carrusel | 10 visibles en la portada |
| Lector con volteo, flechas, teclado y swipe | Funcional |
| Analítica (GTM + GA4) | Activa en todas las páginas |
| Calificaciones (revista + artículos) | Activas con Supabase |
| Documentación técnica (`README.md`) | Disponible |
| Documentación de proceso (`docs/`) | Este conjunto de 3 documentos |
| Promoción en TikTok | [POR COMPLETAR] |

**URL del sitio:** [POR COMPLETAR: enlace de GitHub Pages]
**Repositorio:** [POR COMPLETAR: enlace del repositorio]

---

## 3. Resultados de Google Analytics 4

### 3.1 Panorama general

Periodo: **6 de noviembre – 3 de diciembre de 2026** (últimos 28 días al momento de la captura).

| Métrica | Valor |
|---|---|
| Usuarios activos | **238** |
| Usuarios nuevos | **221** |
| Tiempo medio de interacción | **1 min 06 s** |
| Número de eventos | **3,9 mil** (≈ 3 900) |

**Lectura rápida:** el **92,9 %** de los usuarios fueron nuevos (221 de 238), señal de que la difusión funcionó para atraer audiencia fresca. El tiempo medio de interacción superior a un minuto es razonable para un sitio de contenido y sugiere que una parte de los visitantes exploró más de una página.

![Informe panorámico de Google Analytics 4](../assets/img/google_analytics.png)

*Figura 1. Informe panorámico de GA4 (6 nov – 3 dic 2026): usuarios, páginas, adquisición, ciudades e idioma.*

### 3.2 Páginas más vistas

| Página (título tal como aparece en GA4) | Vistas | Usuarios activos | Eventos | Rebote |
|---|---:|---:|---:|---:|
| Revista IA — Revista Digital de Inteligencia A… (inicio) | 1.139 | 230 | 2,8 mil | 38,5 % |
| ¿Cómo evolutivo — Revista IA | 220 | 24 | 207 | 5,1 % |
| Lógica de la razonamiento con sentido co… | 129 | 38 | 272 | 19,7 % |
| NLP, LLMs, RAG y Vector Search — Revista IA | 82 | 21 | 118 | 8,0 % |
| Robótica inteligente, perfil, razonar y actuar | 59 | 30 | 113 | 8,1 % |
| IA Responsable, Evaluación, Observabilidad | 36 | 18 | 77 | 13,0 % |
| Minería de datos: fundamentos, metodología… | 32 | 18 | 69 | 4,5 % |

> Los títulos aparecen truncados en la captura de GA4. La portada concentra la mayor parte de las vistas (1.139), lo que es esperable: es el punto de entrada y desde ahí se accede a los artículos.

**Observaciones**

- La **portada** es la página más vista y con el mayor volumen de eventos, lo que confirma que las tarjetas y el carrusel de infografías invitan a interactuar.
- El artículo con título **"Lógica de la razonamiento…"** destaca por **eventos por usuario** (272 eventos entre 38 usuarios ≈ 7,2) y por una tasa de rebote del 19,7 %, lo que sugiere una lectura profunda.
- Los artículos con menor rebote (**"¿Cómo evolutivo…" 5,1 %**, **NLP 8,0 %**, **Robótica 8,1 %**, **Minería 4,5 %**) retuvieron mejor a quien los abrió.

### 3.3 Adquisición — primera fuente del usuario

| Fuente / medio | Usuarios |
|---|---:|
| (direct) / (none) | 185 |
| linkedin.com / referral | 4 |
| facebook.com / referral | 4 |
| l.facebook.com / referral | 2 |
| web.whatsapp.com / referral | 2 |
| instagram.com / referral | 1 |

**Lectura:** la mayor parte del tráfico es **directo** (185 de 238 usuarios). Esto es coherente con una difusión por enlace compartido (chat, boca a boca, código QR o enlace pegado en el navegador) y con la promoción entre compañeros. Las redes aportan el resto, con Instagram y Facebook a la cabeza.

### 3.4 Sesiones por fuente / medio

| Fuente / medio | Sesiones |
|---|---:|
| (direct) / (none) | 325 |
| instagram.com / referral | 86 |
| github.com / referral | 18 |
| l.facebook.com / referral | 9 |
| m.facebook.com / referral | 4 |
| facebook.com / referral | 4 |

**Lectura:** Instagram es la red que más sesiones aportó (86), seguida de GitHub (18, probablemente revisiones del propio equipo y visitas desde el repositorio). El resto de redes aporta volúmenes menores.

### 3.5 Geografía (usuarios por ciudad)

| Ciudad | Usuarios activos |
|---|---:|
| Madrid | 109 |
| Nezahualcóyotl | 47 |
| Tlaquepaque | 15 |
| Ciudad López Mateos | 13 |
| Ciudad Nezahualcóyotl | 8 |
| Piedras Negras | 7 |
| Estado de México | 6 |

**Lectura:** la audiencia se concentra en **México** (Nezahualcóyotl, Tlaquepaque, Ciudad López Mateos, Piedras Negras y Estado de México), lo que coincide con la difusión entre compañeros. La aparición de **Madrid** como primera ciudad puede deberse a una red compartida, VPN o a una persona que difundió el enlace desde España; conviene contrastarlo con la fuente de tráfico antes de sacar conclusiones.

### 3.6 Idioma 

- **Idioma:** los 238 usuarios activos se agrupan bajo "All Users"; el contenido está íntegramente en español.

---

## 4. Resultados de calificaciones (Supabase)

Consultadas directamente a la base de datos el **4 de diciembre de 2026**. Cada voto es una sesión anónima distinta (un voto por usuario y contenido).

### 4.1 Revista (calificación general)

| Contenido | Votos | Promedio |
|---|---:|---:|
| Revista (general) | **152** | **4,95 / 5** |

La calificación general es muy alta: 4,95 sobre 5 con 152 votos. Es el indicador más fuerte de satisfacción con la experiencia de la revista en conjunto.

![Componente de calificación general en la portada](../assets/img/RevistaIA03.png)

*Figura 2. Carrusel de infografías y componente de calificación general: 5 de 5 estrellas y "152 calificaciones" al momento de la captura.*

### 4.2 Artículos

| Artículo (slug) | Votos | Promedio |
|---|---:|---:|
| articulo-5 | 54 | 4,46 |
| articulo-9 | 40 | 4,42 |
| articulo-2 | 38 | 4,47 |
| articulo-3 | 35 | 4,34 |
| articulo-7 | 31 | 4,26 |
| articulo-6 | 30 | 4,33 |
| articulo-11 | 28 | 4,32 |
| articulo-12 | 25 | 4,12 |
| articulo-10 | 23 | 4,35 |
| articulo-8 | 22 | 4,41 |
| articulo-4 | 5 | 4,80 |
| **Total artículos** | **331** | **4,37** |

> `articulo-1` existe en la tabla `contenidos` pero no está publicado en el sitio, por lo que no tiene votos. `articulo-13` no está dado de alta en `contenidos`, por lo que su componente de calificación no puede registrar votos (ver trabajo futuro).

**Observaciones**

- **331 votos** repartidos entre 11 artículos, con un promedio global de **4,37 / 5**. Todos los artículos superan 4,1, lo que indica una percepción positiva consistente.
- **articulo-5** es el más votado (54), seguido de **articulo-9** (40) y **articulo-2** (38): coinciden con los artículos de mayor interés temático.
- **articulo-12** tiene el promedio más bajo (4,12), aunque sigue siendo alto; podría revisarse su legibilidad o extensión.
- **articulo-4** es el más reciente (5 votos), por lo que su 4,80 todavía no es representativo.
- La suma de votos por artículo (331) más los generales (152) da **483 registros** en la tabla `calificaciones`.

### 4.3 Comparación con las metas

| Métrica | Meta inicial | Resultado |
|---|---|---|
| Calificaciones registradas | [POR COMPLETAR] | 483 (152 generales + 331 por artículo) |
| Promedio general | ≥ 4,0 | 4,95 |
| Promedio por artículo | ≥ 4,0 | 4,37 |

---

## 5. Promoción en TikTok

Como se definió en la planificación, se creó **una cuenta** y se publicó **un único video** promocional para dar a conocer la revista.

### 5.1 Ficha del video

| Dato | Valor |
|---|---|
| Cuenta | [POR COMPLETAR: @usuario] |
| Enlace del video | [POR COMPLETAR] |
| Fecha de publicación | [POR COMPLETAR] |
| Duración | [POR COMPLETAR] |
| Contenido del video | [POR COMPLETAR: guion/resumen] |

### 5.2 Métricas de TikTok

| Métrica | Valor |
|---|---|
| Reproducciones / vistas | [POR COMPLETAR] |
| "Me gusta" | [POR COMPLETAR] |
| Comentarios | [POR COMPLETAR] |
| Veces compartido | [POR COMPLETAR] |
| Visitas al perfil | [POR COMPLETAR] |
| Clics al enlace del sitio | [POR COMPLETAR] |
| Tiempo medio de visualización | [POR COMPLETAR] |

### 5.3 Difusión entre la comunidad estudiantil

Además del video, el enlace se compartió **entre compañeros de la carrera y de otras carreras**. Esta difusión se refleja en:

- El alto porcentaje de **tráfico directo** (185 usuarios / 325 sesiones), típico de enlaces compartidos por chat o recomendación personal.
- El volumen de sesiones desde **Instagram** (86) y otras redes.
- La concentración geográfica en ciudades de México, coherente con la comunidad estudiantil.

> Si se desea atribuir con precisión el tráfico de TikTok, se recomienda compartir el enlace con parámetros UTM (por ejemplo `?utm_source=tiktok&utm_medium=social&utm_campaign=revista_ia`) y revisar la sección **Adquisición** de GA4.

---

## 6. Interpretación conjunta de resultados

1. **Alcance real:** 238 usuarios y casi 4 000 eventos en 28 días confirman que el sitio se difundió más allá del aula.
2. **Retención:** el tiempo medio de interacción (1 min 06 s) y las tasas de rebote bajas en varios artículos indican que el formato de revista invita a quedarse.
3. **Satisfacción:** 152 calificaciones generales con 4,95 y 331 calificaciones por artículo con 4,37 muestran una recepción muy positiva.
4. **Canales:** el tráfico directo domina, con Instagram como principal red de referencia; TikTok queda por documentar con sus métricas propias.
5. **Contenido:** los artículos más votados (5, 9 y 2) y los más leídos coinciden en buena medida, lo que sugiere que la promoción y el interés temático se alinearon.
6. **Oportunidad de mejora:** unificar el registro de `articulo-13` en Supabase y revisar el artículo con menor promedio (12).

---

## 7. Retrospectiva del equipo

### 7.1 Qué funcionó bien

- **Formato de revista:** el efecto de volteo y el diseño oscuro diferenciaron el proyecto de un blog convencional.
- **Flujo con PRs:** permitió integrar más de una decena de aportaciones sin perder trabajo, con historial claro.
- **Plantilla y reglas:** redujeron la fricción y homogeneizaron el resultado.
- **Catálogo en JavaScript:** simplificó la incorporación de artículos y evitó conflictos en `index.html`.
- **Integraciones sin backend:** GTM/GA4 y Supabase se configuraron sin infraestructura propia.
- **Auditorías automatizadas:** detectaron enlaces rotos, desbordes y problemas de portadas antes de la entrega.
- **Documentación:** el `README.md` y estos tres documentos facilitan el mantenimiento y la evaluación.

### 7.2 Qué mejoraríamos

- **Pruebas desde el inicio:** incorporar antes las verificaciones de ajuste y móvil para evitar correcciones tardías.
- **Peso de imágenes:** comprimir portadas e infografías antes de subirlas (algunos artículos usan PNG de varios MB).
- **Estandarizar slugs:** registrar en Supabase todos los artículos publicados (falta `articulo-13`).
- **UTM en la difusión:** medir con precisión el aporte de TikTok y de cada red.
- **Revisión de contenido:** una guía de estilo más estricta (longitud por página, jerarquía de títulos, alt text).
- **Accesibilidad:** auditar contraste y navegación con teclado de forma sistemática.

### 7.3 Lecciones aprendidas

- Un **flujo de colaboración claro** (fork → rama → PR → revisión) es tan importante como el código.
- Las **librerías de terceros pueden modificar el DOM** de formas inesperadas; hay que aislar y probar esas interacciones (caso de los colores de portada).
- **Documentar mientras se construye** ahorra tiempo y facilita la incorporación de nuevos integrantes.
- La **medición** convierte un trabajo escolar en un producto evaluable con datos.
- **Simular móvil correctamente** en pruebas automatizadas evita falsos diagnósticos.

---

## 8. Mantenimiento y trabajo futuro

### 8.1 Tareas inmediatas

1. **Registrar `articulo-13`** en la tabla `contenidos` de Supabase para habilitar sus calificaciones.
2. **Completar las métricas de TikTok** en este documento.
3. **Agregar UTM** a los enlaces de difusión para atribuir el tráfico.
4. **Revisar `articulo-12`** (menor promedio) y su legibilidad en móvil.
5. **Comprimir imágenes pesadas** de portadas e infografías.

### 8.2 Cómo agregar un nuevo artículo

1. Copiar `articulos/plantilla.html` a `articulos/articulo-N.html`.
2. Redactar el contenido respetando la estructura de páginas y `data-density`.
3. Agregar la entrada en `js/articulos.js` (incluida la imagen de portada).
4. Incluir `<div data-contenido="articulo-N"></div>` y el script de calificaciones.
5. Dar de alta el `slug` en la tabla `contenidos` de Supabase.
6. Abrir un PR siguiendo el flujo del [`README.md`](../README.md).

### 8.3 Posibles siguientes iteraciones

- Comentarios o reacciones por artículo.
- Panel público de estadísticas (calificaciones y más leídos).
- Modo claro/oscuro.
- Compartir artículos individuales en redes con metadatos Open Graph.
- Búsqueda y filtros por categoría.
- Optimización de imágenes (WebP/AVIF) y precarga de portadas.
- Migrar la analítica a eventos personalizados (por ejemplo, "voto emitido", "infografía abierta").

---

## 9. Conclusiones

El proyecto cumplió sus objetivos: se publicó una revista digital funcional y accesible, se integraron los temas de todos los equipos, se añadieron analítica y calificaciones sin backend propio y se difundió el resultado en TikTok y entre la comunidad estudiantil. Los datos respaldan el esfuerzo: **238 usuarios**, **3,9 mil eventos**, **152 calificaciones generales (4,95/5)** y **331 calificaciones por artículo (4,37/5)**.

Más allá de las cifras, el proyecto dejó aprendizajes valiosos sobre **trabajo colaborativo con Git**, **integración de servicios sin servidor**, **control de calidad en un sitio estático** y **medición de resultados**. La documentación reunida aquí —junto con el [`README.md`](../README.md) técnico— permite que el proyecto se mantenga, crezca y sirva como base para futuras ediciones de la revista.

---

## 10. Anexos

### 10.1 Cómo consultar los resultados

- **Google Analytics 4:** informes → *Panorámico*, *Páginas y pantallas*, *Adquisición* y *Geografía*. Periodo recomendado: últimos 28 días.
- **Google Tag Manager:** contenedor `GTM-5WLS67NW` → *Versiones* y *Vista previa* para validar etiquetas.
- **Supabase:** *Table Editor* → `calificaciones` y `contenidos`; o consultas SQL para promedio y conteo por `contenido_id`.
- **TikTok:** *Analytics* de la cuenta → *Contenido* para el video publicado.

### 10.2 Consulta SQL de referencia (Supabase)

```sql
select c.slug,
       count(*)                as votos,
       round(avg(r.puntuacion), 2) as promedio
from calificaciones r
join contenidos c on c.id = r.contenido_id
group by c.slug
order by votos desc;
```

### 10.3 Documentos del proyecto

- [`01-antes-del-proyecto.md`](01-antes-del-proyecto.md)
- [`02-durante-el-proyecto.md`](02-durante-el-proyecto.md)
- [`../README.md`](../README.md) — guía técnica
