# 01 · Antes del proyecto — Planificación y definición

Este documento abre la documentación del proyecto **Revista IA**, una revista digital sobre Inteligencia Artificial desarrollada como trabajo grupal y publicada en GitHub Pages desde el repositorio [RevistaDigital](https://github.com/AngelSixtoR/RevistaDigital) (https://github.com/AngelSixtoR/RevistaDigital). A continuación se presenta la documentación completa del proyecto: primero la planificación (este documento), después la ejecución y, por último, los resultados.

> **Fase:** planificación (previa al desarrollo).
> **Objetivo de este documento:** dejar constancia de cómo se originó el proyecto, qué opciones se evaluaron, con qué tecnologías se decidió trabajar y por qué, así como el alcance, el plan de trabajo y los criterios de aceptación acordados por el equipo antes de escribir la primera línea de código.
>
> Documentos relacionados: [`02-durante-el-proyecto.md`](02-durante-el-proyecto.md) (ejecución) y [`03-despues-del-proyecto.md`](03-despues-del-proyecto.md) (resultados). La guía técnica de uso diario vive en el [`README.md`](../README.md) de la raíz del repositorio.

---

## 1. Resumen ejecutivo

El proyecto consistió en construir **una revista digital estática sobre Inteligencia Artificial**, en la que cada equipo o integrante aporta un artículo elaborado a partir de una exposición que ya había presentado en clase. El sitio se publica en **GitHub Pages**, se versiona con **Git/GitHub** mediante un flujo de *forks* y *pull requests*, mide su tráfico con **Google Analytics 4 a través de Google Tag Manager** y permite **calificar la revista y cada artículo** gracias a **Supabase** (base de datos y autenticación anónima sin backend propio).

El proyecto se planteó desde el inicio como un **trabajo grupal real**: no un ejercicio aislado, sino un sitio público, con contenido de varios autores, revisión por pares y difusión en redes (una cuenta de TikTok con un video promocional) y entre compañeros de la carrera y de otras carreras.

---

## 2. Contexto académico

- **Tipo de trabajo:** proyecto grupal de la materia **Sistemas Inteligentes**.
- **Docente / responsable:** **Javier Rosas**.
- **Periodo de realización:** **[POR COMPLETAR: fecha de inicio]** a **[POR COMPLETAR: fecha de entrega]**.
- **Antecedente directo:** cada equipo ya había investigado y **expuesto en clase** un tema de Inteligencia Artificial (redes neuronales, algoritmos genéticos, NLP, robótica, ciencia de datos, etc.). Esa exposición fue el insumo natural para el contenido de la revista.

El objetivo era: **aprovechar el trabajo de investigación ya realizado** y **publicarlo de forma atractiva, accesible y medible**, demostrando además competencias de trabajo colaborativo y de desarrollo web.

---

## 3. Origen de la idea: de la lluvia de ideas a la revista digital

Antes de decidir el producto final, el equipo discutió varias alternativas. La idea era elegir un formato que cumpliera con cuatro condiciones:

1. Reutilizara el contenido de las exposiciones previas.
2. Permitiera que **todos** los equipos aportaran de forma independiente.
3. Fuera viable con el tiempo y los conocimientos disponibles.
4. Tuviera un componente visual y de difusión que lo hiciera presentable fuera del aula.

### 3.1 Alternativas evaluadas

| Idea | Ventajas | Desventajas | Decisión |
|---|---|---|---|
| Blog con entradas | Fácil de escribir | Poco impacto visual, sin narrativa de "producto" | Descartada |
| Podcast / audio | Atractivo | Requiere grabación, edición y hosting de audio | Descartada |
| Video documental | Alto alcance | Muy costoso en tiempo; difícil de coordinar entre equipos | Descartada |
| Aplicación web con framework | Muy flexible | Curva de aprendizaje, build, despliegue más complejo | Descartada |
| **Revista digital** | Formato familiar, visual, modular por artículo; encaja con el contenido | Requiere diseñar un lector y coordinar estilo | **Elegida** |

### 3.2 Por qué una revista digital

- **Encaja con el material existente:** cada exposición se convierte en un artículo con portada, páginas y contraportada.
- **Es modular:** cada equipo trabaja en su propio archivo sin bloquear a los demás.
- **Es visualmente diferencial:** el lector imita una revista que se abre y pasa páginas, lo que da una experiencia memorable frente a un blog plano.
- **Es escalable:** agregar un artículo nuevo consiste en subir un HTML y una entrada al catálogo.
- **Permite medir:** al ser un sitio web público se puede instrumentar con analítica y con un sistema de calificaciones.

---

## 4. Insumo clave: las exposiciones previas en clase

El punto de partida del contenido no fue una investigación desde cero, sino **la exposición que cada equipo ya había presentado**. Esto aportó varias ventajas:

- **Contenido validado en clase:** los temas ya habían sido investigados, sintetizados y presentados.
- **Menor riesgo de retrabajo:** el equipo no empezaba de cero; traducía una exposición a formato escrito.
- **Cobertura temática amplia:** al sumar los temas de todos los equipos se obtuvo un panorama rico de la IA (fundamentos, aplicaciones, ética, herramientas).
- **Coherencia narrativa:** la revista podía ordenar los artículos por tema y presentarlos como una colección.

La tarea posterior fue **adaptar** ese material al formato de revista: párrafos cortos, una idea por página, apoyo de infografías y un lenguaje accesible para lectores de otras carreras.

---

## 5. Definición del proyecto

### 5.1 Objetivo general

Diseñar, desarrollar y publicar una **revista digital estática sobre Inteligencia Artificial** que reúna los temas expuestos por los equipos, con una experiencia de lectura tipo revista, medición de audiencia y un mecanismo de calificación, y difundirla en redes sociales y entre la comunidad estudiantil.

### 5.2 Objetivos específicos

1. Publicar un sitio web accesible desde internet, sin costo de hosting.
2. Integrar **un artículo por equipo/tema** con un diseño homogéneo.
3. Ofrecer una experiencia de lectura atractiva (volteo de páginas, flechas, teclado y swipe).
4. Incorporar **infografías** complementarias con visor y zoom.
5. Medir el tráfico y el comportamiento de los lectores con **Google Analytics 4**.
6. Permitir que los lectores **califiquen** la revista y cada artículo (1 a 5 estrellas).
7. Promocionar el sitio mediante **un video en TikTok** y difusión directa.
8. Documentar el proceso (planificación, ejecución y resultados).

### 5.3 Alcance

**Incluido en el alcance**

- Sitio estático con página principal (portada, artículos, infografías, sección "nosotros").
- Lector de revista con efecto de volteo y controles.
- Artículos elaborados por los equipos (inicialmente 12, ampliable).
- Infografías en carrusel con visor de imágenes.
- Analítica con Google Tag Manager + Google Analytics 4.
- Componente de calificaciones con Supabase (voto anónimo, promedio y total).
- Publicación en GitHub Pages y promoción en TikTok y entre compañeros.

**Fuera del alcance (decidido entonces)**

- Backend propio o panel de administración.
- Registro de usuarios con correo/contraseña (solo sesión anónima).
- Comentarios públicos por artículo.
- CMS (gestor de contenidos) tradicional.
- Multi-idioma.
- Aplicación móvil nativa.

### 5.4 Entregables

| # | Entregable | Formato |
|---|---|---|
| 1 | Sitio publicado en GitHub Pages | URL pública |
| 2 | Artículos de los equipos | 1 HTML por artículo |
| 3 | Infografías | SVG/PNG/JPEG en carrusel |
| 4 | Componente de calificaciones | HTML/CSS/JS + Supabase |
| 5 | Video promocional | 1 video en TikTok |
| 6 | Documentación | README técnico + 3 documentos de proceso |

### 5.5 Público objetivo

- Compañeros de la propia carrera y de **otras carreras**.
- Docentes y comunidad académica.
- Público general interesado en IA que llegue por TikTok o por enlaces compartidos.

---

## 6. Selección de tecnologías

Se evaluaron las herramientas disponibles y se eligió un conjunto **simple, gratuito y sostenible** para un equipo sin experiencia previa en despliegue y con integrantes trabajando en paralelo. La filosofía fue: **menos infraestructura, más contenido**.

### 6.1 Resumen de la decisión

| Tecnología | Uso en el proyecto | Por qué fue una buena opción |
|---|---|---|
| **HTML, CSS y JavaScript puros** | Estructura, estilos e interactividad del sitio y del lector | Sin *build*, sin dependencias obligatorias; cualquier integrante puede editar su artículo; carga rápida y portable |
| **Git + GitHub** | Control de versiones y colaboración | Historial completo, ramas por artículo, revisión por *pull request*, trabajo en paralelo sin pisarse |
| **GitHub Pages** | Hosting del sitio | Gratuito, HTTPS, publicación automática desde `main`, rutas relativas, ideal para sitios estáticos |
| **Google Tag Manager + Google Analytics 4** | Medición de audiencia | Gestión de etiquetas sin tocar código, métricas de usuarios, fuentes de tráfico y contenido |
| **Supabase** | Base de datos y autenticación para calificaciones | Postgres + Auth anónimo + API REST sin backend propio; plan gratuito; clave publicable con RLS |
| **PageFlip (MIT)** | Efecto de volteo de páginas | Librería madura, incluida en el repo (sin CDN), experiencia de revista real |
| **PhotoSwipe (MIT)** | Visor de infografías con zoom | Visor táctil profesional, también incluido en el repo |

### 6.2 Detalle por tecnología

#### HTML, CSS y JavaScript puros

- **Por qué:** el objetivo era publicar rápido y que **cada equipo pudiera contribuir sin aprender un framework**. Un sitio estático con HTML/CSS/JS es comprensible para cualquier integrante con bases de programación.
- **Para qué:** maquetación de la página principal, estilos del tema oscuro, lógica del lector, catálogo de artículos, carrusel de infografías y componente de calificaciones.
- **Ventajas:** cero configuración de *build*, despliegue trivial en Pages, rendimiento alto, independencia de proveedores y facilidad para revisar cambios en un PR.
- **Riesgos asumidos:** la duplicación de estilos entre artículos se resolvió con una hoja común (`revista.css`) y variables CSS; la falta de módulos se cubrió con scripts clásicos y un par de módulos ES solo para Supabase.

#### Git + GitHub

- **Por qué:** con más de una decena de autores era imprescindible un flujo que evitara sobrescribir trabajo ajeno.
- **Para qué:** repositorio central, ramas por artículo, *pull requests* con revisión, historial trazable y resolución controlada de conflictos.
- **Ventajas:** estándar de la industria, gratuito para repositorios públicos, integración nativa con Pages y con la revisión por pares.
- **Flujo acordado:** *fork* → clonar → rama `articulo-N` → cambios → *commit* → *push* → *pull request* → revisión → *merge* a `main`. Nunca se sube directo a `main`.

#### GitHub Pages

- **Por qué:** necesitábamos una URL pública, estable y sin costo, y el sitio es 100% estático.
- **Para qué:** servir `index.html` y los artículos desde `https://usuario.github.io/repositorio/`.
- **Ventajas:** publicación automática al hacer *push* a `main`, HTTPS incluido, sin servidores que mantener, compatible con rutas relativas y con el archivo `.nojekyll` para evitar el procesamiento de Jekyll.
- **Consideración:** al ser estático, la persistencia de las calificaciones **no** podía vivir en el propio sitio; de ahí la necesidad de Supabase.

#### Google Tag Manager + Google Analytics 4

- **Por qué:** el equipo quería **medir el alcance real** (usuarios, páginas más vistas, fuentes de tráfico) y demostrar el impacto de la difusión.
- **Para qué:** instalar una sola vez el contenedor **`GTM-5WLS67NW`** en todas las páginas y desde ahí publicar la etiqueta de GA4.
- **Ventajas:** centraliza la analítica sin repetir código de medición, permite cambiar etiquetas sin editar cada HTML, es gratuito y se integra con GA4 para informes de páginas, adquisición, geografía y eventos.
- **Decisión de implementación:** el *snippet* de GTM se coloca en el `<head>` y el `<noscript>` justo después de `<body>` en **todas** las páginas (incluida la plantilla de artículos), lo que se verifica automáticamente en cada auditoría.

#### Supabase

- **Por qué:** el componente de calificaciones necesitaba **persistencia** y **un voto por usuario** sin construir un backend. Supabase ofrece base de datos Postgres, autenticación y una API REST listas para usar.
- **Para qué:** almacenar el catálogo de contenidos (`contenidos`), los votos (`calificaciones`) y autenticar a cada lector de forma **anónima** para evitar votos duplicados.
- **Ventajas:** plan gratuito suficiente, sin servidor propio, seguridad con **Row Level Security (RLS)**, clave publicable segura para el cliente y cliente oficial disponible vía `esm.sh`.
- **Modelo de datos:** `contenidos(id, slug)` y `calificaciones(contenido_id, usuario_id, puntuacion)`, con promedio calculado en el cliente y paginación para no depender del límite de filas.

#### PageFlip y PhotoSwipe

- **Por qué:** el "efecto revista" y el visor de infografías eran parte de la propuesta de valor y no convenía programarlos desde cero.
- **Para qué:** PageFlip para el volteo de páginas; PhotoSwipe para ampliar infografías con zoom y gestos.
- **Ventajas:** ambas son librerías **MIT**, se incluyeron en `js/vendor/` (sin depender de CDN) y su integración es acotada.

### 6.3 Alternativas descartadas y por qué

| Alternativa | Motivo del descarte |
|---|---|
| React / Next.js / Vue | Requerían *build*, configuración y curva de aprendizaje; innecesario para un sitio de contenido |
| WordPress u otro CMS | Requiere hosting con PHP y base de datos; más costoso y complejo de administrar |
| Backend propio (Node, Django, etc.) | Tiempo de desarrollo y mantenimiento desproporcionados para solo guardar calificaciones |
| Netlify / Vercel | Excelentes, pero GitHub Pages ya cubría la necesidad sin cuentas adicionales |
| Firebase | Válido, pero Supabase ofrecía Postgres/SQL y RLS de forma más transparente para el equipo |

---

## 7. Arquitectura de información del sitio

```
Revista IA
├── Inicio (index.html)
│   ├── Hero / presentación
│   ├── Artículos (tarjetas generadas desde js/articulos.js)
│   ├── Infografías (carrusel + visor con zoom)
│   ├── Nosotros / equipo
│   └── Calificación general de la revista
├── Artículos (articulos/articulo-N.html)
│   ├── Portada (data-density="hard")
│   ├── Páginas de contenido (numeradas automáticamente)
│   ├── Contraportada (data-density="hard")
│   └── Calificación del artículo
└── Documentación (docs/)
    ├── 01-antes-del-proyecto.md
    ├── 02-durante-el-proyecto.md
    └── 03-despues-del-proyecto.md
```

**Convenciones acordadas**

- Cada artículo es un archivo HTML independiente basado en `articulos/plantilla.html`.
- La portada y la contraportada llevan `data-density="hard"`; el contenido se numera solo.
- Los estilos propios se prefijan con `.art-N` para no colisionar entre artículos.
- Las tarjetas se generan desde `js/articulos.js`; **no** se edita el HTML de `index.html` para agregar artículos.
- Todas las rutas son **relativas** para funcionar en local y en Pages.

---

## 8. Plan de trabajo

### 8.1 Fases previstas

| Fase | Actividades | Entregable |  |
|---|---|---|---|
| 0. Planificación | Lluvia de ideas, elección de formato, selección de tecnologías, definición de alcance | Este documento |
| 1. Prototipo | Maqueta del sitio y del lector, primer despliegue en Pages | URL de prueba | 
| 2. Contenido | Redacción/adaptación de artículos e infografías por equipo | Artículos HTML | 
| 3. Integración | Revisión de PRs, catálogo de tarjetas, estilos comunes | Sitio integrado |
| 4. Analítica y calificaciones | GTM/GA4, Supabase y componente de estrellas | Medición y votos activos |
| 5. QA | Pruebas de lectura, móvil, enlaces, ajuste de páginas | Sitio estable |
| 6. Promoción | Video de TikTok y difusión | Publicación y alcance |

### 8.2 Roles

| Rol | Responsabilidad |
|---|---|
| Coordinación del sitio | Repositorio, despliegue, revisión de PRs, lector y estilos globales |
| Redacción por equipo | Investigación, artículo e infografía de su tema |
| Integración de datos | Supabase, componente de calificaciones y verificación de votos |
| Analítica | Contenedor GTM, propiedad GA4 y lectura de métricas |
| Difusión | Video de TikTok y distribución entre carreras |

> Los nombres de los integrantes se omiten en esta documentación; los aportes quedan trazados en el historial de *commits* y *pull requests* del repositorio.

### 8.3 Herramientas de trabajo

- **Repositorio:** GitHub (`RevistaDigital`), rama principal `main`.
- **Comunicación:** WhatsApp.
- **Edición:** cualquier editor de texto; sin entorno de *build*.
- **Pruebas locales:** abrir `index.html` o servir con `python -m http.server`.
- **Documentación:** este directorio `docs/` y el `README.md`.

---

## 9. Estrategia de promoción (definida antes de empezar)

1. **TikTok:** crear **una cuenta** y publicar **un único video** promocional (así se especificó). El video debía mostrar el sitio, su temática y cómo leerlo, con un llamado a la acción para visitar la URL.
2. **Difusión directa:** compartir el enlace entre compañeros de la carrera y de **otras carreras** (grupos, chat y recomendación personal).
3. **Enlaces medibles:** usar la analítica para distinguir el tráfico proveniente de TikTok, redes y accesos directos.

> Cuenta de TikTok: **@rodrigodubz** · Video: **https://www.tiktok.com/@rodrigodubz/video/7712994670414007604?_r=1&_t=ZS-9Blb2BcsTHp**.

---

## 10. Criterios de aceptación (definición de "terminado")

Un artículo se consideraba terminado cuando:

- [ ] Se basaba en la plantilla y respetaba la estructura de páginas.
- [ ] Portada y contraportada conservaban `data-density="hard"`.
- [ ] Tenía título, autor(es), categoría y resumen en el catálogo.
- [ ] No desbordaba contenido en escritorio ni en móvil.
- [ ] Sus enlaces y recursos usaban rutas relativas correctas.
- [ ] Incluía el *snippet* de GTM (head + noscript).
- [ ] Tenía el componente de calificaciones con su `data-contenido` correspondiente.
- [ ] Pasaba la revisión del PR y se integraba a `main`.

El proyecto se consideraba terminado cuando, además:

- [ ] El sitio estaba publicado en GitHub Pages.
- [ ] Todas las tarjetas de artículos e infografías cargaban correctamente.
- [ ] La analítica registraba visitas.
- [ ] Las calificaciones guardaban votos en Supabase.
- [ ] El video de TikTok estaba publicado y el enlace difundido.

---

## 11. Riesgos identificados y mitigaciones

| Riesgo | Impacto | Mitigación acordada |
|---|---|---|
| Conflictos al integrar muchos artículos | Pérdida de trabajo / retrasos | Ramas por artículo, PRs pequeños, revisión antes de *merge* |
| Estilos dispares entre artículos | Mala imagen de la revista | Plantilla común, hoja `revista.css`, variables CSS |
| Contenido que desborda la página | Texto cortado en el lector | Regla de ~120 palabras por página y sistema de ajuste automático |
| Dependencia de un solo integrante | Bloqueo del proyecto | Documentación en `README.md` y reparto de responsabilidades |
| Fallo de la librería de volteo | Sitio inutilizable | Degradación segura a modo lista si la librería no carga |
| Votos duplicados o spam | Métricas poco fiables | Autenticación anónima de Supabase + un voto por usuario y contenido |
| Pérdida de datos de calificaciones | Se pierde la medición | Base de datos gestionada (Supabase) en lugar de almacenamiento local |
| Imágenes pesadas | Carga lenta en móvil | Formatos comprimidos, `loading="lazy"`, revisión de peso |
| Baja difusión | Pocas visitas | Video de TikTok, difusión entre carreras y enlaces medibles |

---

## 12. Métricas de éxito previstas

| Métrica | Fuente | Meta inicial |
|---|---|---|
| Usuarios | GA4 | 200 |
| Sesiones / eventos | GA4 | 1000 |
| Calificaciones registradas | Supabase | 100 |
| Promedio de calificación | Supabase | ≥ 4.0 / 5 |
| Vistas del video | TikTok | 1000 |

> Los resultados reales se documentan en [`03-despues-del-proyecto.md`](03-despues-del-proyecto.md).

---

## 13. Documentos relacionados

- [`../README.md`](../README.md): guía técnica del repositorio (estructura, cómo crear un artículo, cómo abrir un PR, despliegue, analítica y verificación local).
- [`02-durante-el-proyecto.md`](02-durante-el-proyecto.md): cómo se ejecutó el plan, integraciones y control de calidad.
- [`03-despues-del-proyecto.md`](03-despues-del-proyecto.md): resultados, analítica, promoción y conclusiones.
