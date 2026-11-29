# DittoDex

Buscador y catálogo de cartas de Pokémon TCG con precios de mercado de Cardmarket, construido con Next.js y la [Pokémon TCG API v2](https://docs.pokemontcg.io).

## Puesta en marcha

```bash
npm install
npm run dev
```

Abre [http://localhost:3000](http://localhost:3000).

## Arquitectura

DittoDex es una aplicación **Next.js (App Router) + React 19** que se ejecuta en el navegador y consume directamente la **Pokémon TCG API v2**. No tiene backend propio: el estado global (idioma y favoritos) vive en un Context de React y el idioma se guarda en `localStorage`.

```mermaid
flowchart TB
    User(["👤 Usuario"])

    subgraph Browser["Navegador · Next.js App Router"]
        direction TB

        subgraph Layout["layout.tsx (RootLayout)"]
            Nav["Navigator"]
            Footer["Footer"]
        end

        subgraph Routes["Rutas · src/app"]
            RHome["/ → Inicio"]
            RCards["/cartas → Catalogo"]
            RFav["/favoritos → Favoritos"]
            RNews["/noticias → Noticias"]
        end

        subgraph UI["Componentes · src/app/components"]
            Filtros["Filtros"]
            CardGrid["CardGrid"]
            Paginador["Paginador"]
            Modal["CartaModal"]
            Grafica["GraficaPrecios"]
            Energy["EnergyIcon"]
        end

        Ctx["ListProvider · src/context<br/>idioma · favoritos · t()"]

        subgraph Utils["Utilidades · src/app/utils"]
            I18n["i18n.ts<br/>diccionarios ES / EN / JP"]
            Prices["prices.ts<br/>resumen y formato de precios"]
            Reconnect["useReconnect.ts<br/>reintento al volver online"]
        end

        subgraph Api["Capa de datos · src/api"]
            TCG["pokemonTcg.ts<br/>getCards · getSets · getTypes · getRarities"]
            Axios["axios.ts<br/>cliente + reintentos (429 / 5xx / offline)"]
        end

        LS[("localStorage<br/>dittodex:idioma")]
    end

    subgraph External["Servicios externos"]
        PokeAPI[["Pokémon TCG API v2<br/>api.pokemontcg.io"]]
        Images[["CDN de imágenes<br/>images.pokemontcg.io"]]
        CM[["Cardmarket<br/>precios incluidos en la API"]]
    end

    subgraph Data["Módulos de datos (en desarrollo)"]
        Scraper["web_scraping/<br/>scraper.ipynb · data_cleaning.ipynb"]
        ML["machine_learning/<br/>machine_learning.ipynb"]
    end

    User --> Layout
    Layout --> Routes
    RCards --> Filtros & CardGrid & Paginador & Modal
    RFav --> CardGrid & Modal
    Modal --> Grafica & Energy
    Filtros --> Energy

    Layout -. useLista .-> Ctx
    UI -. useLista .-> Ctx
    Ctx <--> LS
    Ctx --> I18n
    Modal --> Prices
    RCards --> Reconnect

    RCards --> TCG
    TCG --> Axios
    Axios -->|HTTPS + X-Api-Key| PokeAPI
    PokeAPI --- CM
    CardGrid -->|next/image| Images

    Scraper -.-> ML
    ML -. futuro .-> Browser
```

### Capas

| Capa | Ubicación | Responsabilidad |
| --- | --- | --- |
| **Rutas** | `src/app/*/page.tsx` | Páginas del App Router: inicio, catálogo de cartas, favoritos y noticias. |
| **Layout** | `src/app/layout.tsx` | Envuelve toda la app en `ListProvider` y monta `Navigator` y `Footer`. |
| **Componentes** | `src/app/components` | UI reutilizable: filtros, rejilla de cartas, paginación, modal de detalle y gráfica de precios. |
| **Estado global** | `src/context/Provider.tsx` | Context de React con idioma activo, traducciones y lista de favoritos (`useLista`). |
| **Utilidades** | `src/app/utils` | Internacionalización (ES/EN/JP), cálculo de precios de Cardmarket y hook de reconexión. |
| **Datos** | `src/api` | Cliente Axios con reintentos y backoff exponencial, y funciones tipadas para la Pokémon TCG API. |
| **Tipos** | `src/app/types/type.ts` | Modelos compartidos (`Card`, `CardSet`, `CardFilters`, `Lang`…). |
| **Datos / ML** | `src/web_scraping`, `src/machine_learning` | Notebooks para scraping, limpieza de datos y modelos de machine learning (en desarrollo). |

### Flujo de una búsqueda

```mermaid
sequenceDiagram
    actor U as Usuario
    participant F as Filtros
    participant C as Catalogo
    participant T as pokemonTcg.ts
    participant A as axios.ts
    participant P as Pokémon TCG API

    U->>F: Escribe nombre / elige set, tipo o rareza
    F->>C: Actualiza filtros
    C->>T: getCards(filtros, página, signal)
    T->>T: buildQuery() → q=name:"*texto*" ...
    T->>A: GET /cards
    A->>P: Petición HTTPS
    alt 429 / 5xx / sin conexión
        P-->>A: Error
        A->>A: Espera (Retry-After o backoff) y reintenta
    end
    P-->>A: Lista de cartas + precios Cardmarket
    A-->>C: data
    C->>U: CardGrid + Paginador
```


