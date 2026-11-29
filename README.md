<div align="center">

<img src="public/ditto-logo.png" alt="DittoDex" width="120" />

# DittoDex

**Buscador y catálogo de cartas de Pokémon TCG con precios de mercado de Cardmarket**

Aplicación web que consulta en tiempo real la Pokémon TCG API v2 para buscar y filtrar cartas,
muestra su ficha completa con un historial de precios de Cardmarket en gráfica interactiva,
y permite guardar cartas favoritas en una interfaz disponible en tres idiomas.

![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![Axios](https://img.shields.io/badge/HTTP-Axios-5A29E4?logo=axios&logoColor=white)
![Jupyter](https://img.shields.io/badge/Datos%20y%20ML-Jupyter-F37626?logo=jupyter&logoColor=white)

</div>

---

## Tabla de Contenidos

- [Descripción del Proyecto](#descripción-del-proyecto)
- [Estructura de Directorios](#estructura-de-directorios)
- [Funcionalidades Principales](#funcionalidades-principales)
- [Prerrequisitos y Dependencias](#prerrequisitos-y-dependencias)
- [Instalación y Configuración](#instalación-y-configuración)
- [Guía de Ejecución](#guía-de-ejecución)

---

## Descripción del Proyecto

**DittoDex** es una aplicación web que responde a una pregunta:
*¿Qué carta de Pokémon TCG estoy buscando y cuánto vale hoy en el mercado?*

La aplicación está construida con **Next.js (App Router) + React 19**, se ejecuta en el navegador y consume
directamente la **Pokémon TCG API v2**, que incluye los precios de **Cardmarket** de cada carta. No tiene backend propio.
Se compone de cuatro capas principales:

| Fase | Módulo | Descripción |
|------|--------|-------------|
| **Datos** | `src/api/` | Cliente HTTP con reintentos automáticos y funciones tipadas para la Pokémon TCG API |
| **Estado** | `src/context/` | Context de React con el idioma activo, las traducciones y la lista de favoritos |
| **Visualización** | `src/app/` | Páginas, componentes de interfaz, gráfica de precios e internacionalización (ES / EN / JP) |
| **Datos / ML** | `src/web_scraping/`, `src/machine_learning/` | Notebooks para scraping, limpieza de datos y modelos de Machine Learning *(en desarrollo)* |

### Problema que resuelve

Para saber cuánto vale una carta hay que buscarla en varias webs y comparar precios a mano. DittoDex reúne en una
sola pantalla la **búsqueda por nombre**, los **filtros por set, tipo y rareza**, la **ficha completa de la carta**
(PS, ataques, ilustrador, número de colección) y la **evolución de su precio en Cardmarket**
(media de 30 días, 7 días, 24 h y tendencia), con enlace directo a la carta en Cardmarket.

---

## Estructura de Directorios

```
DittoDex/
│
├── README.md                    # ← Este archivo
├── package.json                 # Dependencias y scripts de npm
├── next.config.ts               # Configuración de Next.js 
├── tsconfig.json                # Configuración de TypeScript 
├── eslint.config.mjs            # Reglas de ESLint (eslint-config-next)
│
├── public/                      # Recursos estáticos
│   ├── ditto-logo.png            # Logo de la aplicación
│   └── inicio.mp4                # Vídeo de la página de inicio
│
└── src/
    ├── api/                     # Capa de datos
    │   ├── axios.ts              # Cliente Axios: API key, reintentos y tipos de error
    │   └── pokemonTcg.ts         # getCards · getSets · getTypes · getRarities · buildQuery
    │
    ├── context/
    │   └── Provider.tsx          # ListProvider + hook useLista(): idioma, traducciones y favoritos
    │
    ├── app/                     # Next.js App Router
    │   ├── layout.tsx            # Layout raíz: ListProvider + Navigator + Footer
    │   ├── page.tsx              # Ruta /            → Inicio
    │   ├── cartas/page.tsx       # Ruta /cartas      → Catalogo
    │   ├── favoritos/page.tsx    # Ruta /favoritos   → Favoritos
    │   ├── noticias/page.tsx     # Ruta /noticias    → Noticias
    │   ├── globals.css           # Estilos globales y variables CSS
    │   ├── layout.css / page.css # Estilos del layout y de las páginas
    │   │
    │   ├── components/          # Componentes de interfaz (cada uno con index.tsx + style.css)
    │   │   ├── Navigator/        # Barra de navegación con logo y enlaces
    │   │   ├── Footer/           # Pie de página
    │   │   ├── Inicio/           # Portada con vídeo que lleva al catálogo
    │   │   ├── Catalogo/         # Página de cartas: filtros, resultados y paginación 
    │   │   ├── Filtros/          # Buscador, selector de set, tipo, rareza e idioma
    │   │   ├── CardGrid/         # Animación mientras se espera que carguen las cartas
    │   │   ├── Paginador/        # Paginación con ventana de 5 páginas
    │   │   ├── CartaModal/       # Ficha de la carta con datos, favoritos y precios
    │   │   ├── GraficaPrecios/   # Gráfica SVG interactiva del historial de precios
    │   │   ├── EnergyIcon/       # Icono de energía por tipo (Fuego, Agua, Planta…)
    │   │   ├── Favoritos/        # Página de cartas favoritas
    │   │   ├── Noticias/         # Página de noticias (próximamente)
    │   │   └── Logo/             # Logo de DittoDex
    │   │
    │   ├── utils/
    │   │   ├── i18n.ts           # Diccionarios ES / EN / JP y traducción de tipos, rarezas y series (cartas siempre en ingles)
    │   │   ├── prices.ts         # Resumen de precios de Cardmarket y formato en euros
    │   │   └── useReconnect.ts   # Hook que reintenta al volver la conexión o el foco
    │   │
    │   └── types/
    │       └── type.ts           # Modelos compartidos: Card, CardSet, CardFilters, Lang…
    │
    ├── web_scraping/            # Módulo de extracción y limpieza de datos (en desarrollo)
    │   ├── scraper.ipynb         # Notebook: extracción de datos
    │   ├── data_cleaning.ipynb   # Notebook: limpieza y normalización
    │   └── processed/            # Datos procesados (vacío por ahora)
    │
    └── machine_learning/        # Módulo de Machine Learning (en desarrollo)
        └── machine_learning.ipynb # Notebook: entrenamiento y predicción
```

---

## Funcionalidades Principales

### Capa de datos (`src/api/`)

| Componente | Funcionalidad |
|-----------|---------------|
| **`axios.ts`** | Crea el cliente HTTP contra `https://api.pokemontcg.io/v2` con un timeout de 30 s y añade la cabecera `X-Api-Key` si hay clave configurada. Un interceptor reintenta automáticamente las peticiones fallidas: si el navegador está **sin conexión**, espera a que vuelva y reintenta sin gastar intentos; ante un **429** o un **5xx**, reintenta hasta **5 veces** respetando la cabecera `Retry-After` o con backoff exponencial. Las peticiones se pueden cancelar con `AbortSignal`. Expone `getErrorKind()` para distinguir errores de límite de peticiones, de red y de servidor. |
| **`pokemonTcg.ts`** | Funciones tipadas para la API: **`getCards`** (36 cartas por página, ordenadas por fecha de lanzamiento del set descendente y número de carta), **`getSets`** (hasta 250 sets), **`getTypes`** y **`getRarities`**. **`buildQuery`** construye la consulta de búsqueda a partir de los filtros activos. |

#### Consulta de búsqueda y reintentos

```
q        = name:"*<texto>*"  set.id:<set>  types:<tipo>  rarity:"<rareza>"
orderBy  = -set.releaseDate,number
pageSize = 36

espera   = Retry-After × 1000 ms                  (si la API la envía)
         = min(4000 ms, 400 ms × 2^intento)       (en caso contrario, máximo 5 reintentos)
```

### Estado global (`src/context/`)

| Componente | Funcionalidad |
|-----------|---------------|
| **`Provider.tsx`** | `ListProvider` envuelve toda la aplicación y el hook **`useLista()`** da acceso a: el **idioma activo** (`ES`, `EN` o `JP`), el diccionario de traducciones `t`, y la **lista de favoritos** con `isFavorite`, `addFavorite`, `removeFavorite` y `toggleFavorite`. El idioma se guarda en `localStorage` (clave `dittodex:idioma`) y actualiza el atributo `lang` del documento. |

### Interfaz (`src/app/`)

| Componente | Funcionalidad |
|-----------|---------------|
| **`Inicio`** | Portada con un vídeo en bucle que lleva al catálogo de cartas. |
| **`Catalogo`** | Página principal de búsqueda. Carga sets, tipos y rarezas al entrar, aplica un **debounce de 400 ms** al buscador, vuelve a la página 1 al cambiar un filtro y cancela las peticiones antiguas. Si una petición falla, muestra el motivo (límite de peticiones, red o servidor), ofrece un botón de reintentar y **reintenta solo cada 10 s** o al recuperar la conexión. |
| **`Filtros`** | Barra con buscador por nombre, selector de **set agrupado por serie**, selector de **tipo con iconos de energía**, selector de **rareza** y selector de **idioma**. |
| **`CardGrid`** | Rejilla de cartas con imágenes de `images.pokemontcg.io`, marca ★ en las favoritas y skeletons mientras carga. |
| **`Paginador`** | Paginación con ventana de 5 páginas, botones de anterior / siguiente y saltos de 5 páginas con `…`. |
| **`CartaModal`** | Ficha de la carta: imagen grande, tipo, colección, número, rareza, ilustrador, subtipo y PS; botón para **añadir o quitar de favoritos**; y sección de precios con **precio actual, máximo y mínimo**, fecha de actualización y enlace a Cardmarket. Se cierra con `Esc`, con el botón o haciendo clic fuera. |
| **`GraficaPrecios`** | Gráfica **SVG hecha a mano** (sin librerías) con curvas suavizadas, dos series (precio medio y media acumulada), tooltip al pasar el ratón y una tabla oculta para lectores de pantalla. |
| **`Favoritos`** | Lista de las cartas marcadas como favoritas, con acceso a su ficha. |
| **`Noticias`** | Página reservada para noticias (próximamente). |
| **`EnergyIcon`** | Icono y color de cada tipo de energía: Fuego, Agua, Rayo, Planta, Psíquico, Lucha, Oscuro, Metal, Hada, Dragón e Incoloro. |

### Utilidades (`src/app/utils/`)

| Componente | Funcionalidad |
|-----------|---------------|
| **`i18n.ts`** | Textos de la interfaz en **español, inglés y japonés**, y traducción de tipos, rarezas y series de cartas. |
| **`prices.ts`** | `getPriceSummary()` resume los precios de Cardmarket de una carta y `formatEuro()` los formatea en euros según el idioma. |
| **`useReconnect.ts`** | Hook que ejecuta una acción cuando vuelve la conexión, cuando la ventana recupera el foco o cuando la pestaña vuelve a ser visible. |

#### Cálculo de precios

```
puntos de la gráfica = [ avg30 (30 días), avg7 (7 días), avg1 (24 h), trendPrice (tendencia) ]   (solo valores > 0)
precio actual        = trendPrice
precio mínimo        = lowPrice  (si no existe → avg30)
precio máximo        = max(puntos de la gráfica)
media acumulada[i]   = media(puntos[0..i])
```

### Módulos de datos y Machine Learning (`src/web_scraping/`, `src/machine_learning/`)

| Componente | Funcionalidad |
|-----------|---------------|
| **`scraper.ipynb`** | Extracción de datos *(en desarrollo, todavía vacío)*. |
| **`data_cleaning.ipynb`** | Limpieza y normalización de los datos extraídos *(en desarrollo, todavía vacío)*. |
| **`machine_learning.ipynb`** | Entrenamiento y predicción a partir de los datos procesados *(en desarrollo, todavía vacío)*. |
| **`processed/`** | Carpeta destinada a los datasets procesados *(vacía por ahora)*. |

### Flujo de una búsqueda

Cada búsqueda en `/cartas` sigue estos pasos:

1. **Filtros** → el usuario escribe un nombre o elige set, tipo o rareza
2. **Catalogo** → espera 400 ms sin cambios y llama a `getCards(filtros, página, signal)`
3. **pokemonTcg.ts** → `buildQuery()` construye la consulta `q` y lanza `GET /cards`
4. **axios.ts** → envía la petición y, si falla por 429, 5xx o falta de conexión, espera y reintenta
5. **Pokémon TCG API** → devuelve la lista de cartas con sus precios de Cardmarket
6. **CardGrid + Paginador** → muestran los resultados y el total de cartas encontradas

---

## Prerrequisitos y Dependencias

### Requisitos del sistema

| Requisito | Versión mínima | Notas |
|-----------|---------------|-------|
| **Node.js** | 20.9+ | Versión mínima que exige Next.js 16 |
| **npm** | Incluido con Node.js | Para instalar dependencias y ejecutar los scripts |
| **Git** | 2.0+ | Para clonar el repositorio |
| **Navegador web** | Moderno | Chrome, Firefox, Edge o Safari |
| **Clave de la Pokémon TCG API** | — | Opcional. Sin clave la API funciona, pero con un límite de peticiones más bajo |
| **Python + Jupyter** | 3.12+ | Solo para los notebooks de datos y ML (en desarrollo) |

### Dependencias

Definidas en [`package.json`](package.json):

| Paquete | Versión | Propósito |
|---------|---------|-----------|
| `next` | 16.4.6 | Framework web (App Router, `next/image`, Turbopack) |
| `react` | 19.3.0 | Librería de interfaz |
| `react-dom` | 19.3.0 | Renderizado de React en el navegador |
| `axios` | ^1.21.1 | Cliente HTTP para la Pokémon TCG API |

Dependencias de desarrollo:

| Paquete | Versión | Propósito |
|---------|---------|-----------|
| `typescript` | ^5 | Tipado estático |
| `tailwindcss` | 4.3.3 | Framework de utilidades CSS |
| `@tailwindcss/turbopack` | 4.3.3 | Integración de Tailwind con Turbopack |
| `eslint` | ^9 | Análisis estático del código |
| `eslint-config-next` | 16.4.6 | Reglas de ESLint para Next.js |
| `@types/node`, `@types/react`, `@types/react-dom` | ^20 / ^19 | Tipos de TypeScript |

---

## Instalación y Configuración

### 1. Instalar Node.js

Comprueba si ya lo tienes:

```bash
node -v
npm -v
```

Si alguno de los dos comandos no se reconoce, instala la versión **LTS** de Node.js (npm viene incluido).

**Windows** (con `winget`, desde PowerShell o CMD):

```powershell
winget install --id OpenJS.NodeJS.LTS -e
```

**macOS / Linux**: descarga el instalador LTS desde [nodejs.org](https://nodejs.org) o usa tu gestor de paquetes (`brew install node`, `nvm install --lts`…).

> [!IMPORTANT]
> Cuando termine la instalación, **cierra y vuelve a abrir la terminal** (o VS Code entero) para que se reconozcan `node` y `npm`.

### 2. Permitir scripts en PowerShell (solo Windows)

Si al ejecutar `npm` en PowerShell aparece este error:

```
npm : No se puede cargar el archivo C:\Program Files\nodejs\npm.ps1 porque la ejecución de scripts está deshabilitada en este sistema.
```

ejecuta **una sola vez** en PowerShell:

```powershell
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
```

Después **abre una terminal nueva** y `npm` funcionará con normalidad.

> [!NOTE]
> - `RemoteSigned` solo afecta a tu usuario: permite los scripts locales y sigue bloqueando los descargados de Internet que no estén firmados.
> - Si prefieres no cambiar la política, puedes usar `npm.cmd run dev` en vez de `npm run dev`, o cambiar la terminal de VS Code a **Command Prompt** o **Git Bash**.

### 3. Clonar el repositorio

```bash
git clone https://github.com/jorgefdeez/DittoDex.git
cd DittoDex
```

### 4. Instalar dependencias

```bash
npm install
```

Para comprobar que todo está bien instalado, puedes compilar el proyecto:

```bash
npm run build
```

### 5. Configurar la clave de la API (opcional)

Crea un archivo `.env.local` en la raíz del proyecto con tu clave de la [Pokémon TCG API](https://dev.pokemontcg.io):

```bash
NEXT_PUBLIC_POKEMON_TCG_API_KEY=tu_clave_aqui
```

> [!NOTE]
> - La clave es **opcional**: sin ella la aplicación funciona, pero la API aplica un límite de peticiones más bajo.
> - Los archivos `.env*` están en `.gitignore`, así que la clave no se sube al repositorio.
> - Al llevar el prefijo `NEXT_PUBLIC_`, la clave se incluye en el código que se envía al navegador.
> - Si añades o cambias la clave, reinicia el servidor de desarrollo.

> [!TIP]
> Si usas **VS Code**, instala la extensión de **ESLint** para ver los avisos del linter mientras escribes.

---

## Guía de Ejecución

### Modo desarrollo

Arranca el servidor de desarrollo con recarga automática:

```bash
npm run dev
```

Una vez arrancado, abre en el navegador:

```
http://localhost:3000
```

Para detener el servidor, pulsa `Ctrl + C` en la terminal.

> [!IMPORTANT]
> Si el **puerto 3000** está ocupado, Next.js usará automáticamente el siguiente libre (3001, 3002…) y lo indicará en la terminal.

---

### Modo producción

Genera la versión optimizada y sírvela:

```bash
npm run build
npm start
```

---

### Scripts disponibles

| Script | Comando | Acción |
|--------|---------|--------|
| `npm run dev` | `next dev` | Servidor de desarrollo con recarga automática |
| `npm run build` | `next build` | Compila la aplicación para producción en `.next/` |
| `npm start` | `next start` | Sirve la versión compilada |
| `npm run lint` | `eslint` | Revisa el código con ESLint |

---

### Rutas de la aplicación

| Ruta | Página | Contenido |
|------|--------|-----------|
| `/` | Inicio | Portada con vídeo que lleva al catálogo |
| `/cartas` | Cartas | Buscador, filtros, rejilla de cartas, paginación y ficha con precios |
| `/favoritos` | Favoritos | Cartas marcadas como favoritas |
| `/noticias` | Noticias | Próximamente |

---

### Ejecución interactiva con Jupyter (VS Code)

Los notebooks de datos y Machine Learning están **en desarrollo** y todavía no tienen contenido. Para trabajar en ellos:

1. Abre el proyecto en **VS Code**
2. Selecciona un intérprete de Python con Jupyter instalado
3. Abre el notebook (`.ipynb`) y ejecuta las celdas en orden

| Notebook | Propósito |
|----------|-----------|
| `src/web_scraping/scraper.ipynb` | Extracción de datos |
| `src/web_scraping/data_cleaning.ipynb` | Limpieza y normalización de datos |
| `src/machine_learning/machine_learning.ipynb` | Entrenamiento y predicción |

---

### Datos guardados en el navegador

DittoDex no tiene base de datos ni backend propio. Esto es lo que se conserva entre visitas:

| Dato | Dónde se guarda | Duración |
|------|-----------------|----------|
| Idioma de la interfaz | `localStorage` (`dittodex:idioma`) | Se conserva al recargar la página |
| Lista de favoritos | Memoria (Context de React) | Se pierde al recargar la página |

---

<div align="center">

Hecho con datos de la [Pokémon TCG API](https://pokemontcg.io) y precios de Cardmarket

*Idiomas disponibles: Español · English · 日本語*

<sub>Proyecto no oficial. Pokémon y sus nombres son marcas registradas de Nintendo, Creatures Inc. y GAME FREAK inc.</sub>

</div>
