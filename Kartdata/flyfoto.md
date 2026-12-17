# Flyfoto API

> **Pris og mer om Flyfoto API finner du på [produktsiden på norkart.no](https://www.norkart.no/datatjenester/api-flyfoto).**
> Tilgang, forbruk og API-nøkkel finner du på [kartdata.norkart.no](https://kartdata.norkart.no).

Oppdaterte flyfoto (ortofoto) over hele Norge. Flyfotoene leveres som en kartstil (`style.json`) med rasterfliser, etter [MapLibre Style Specification](https://maplibre.org/maplibre-style-spec/). Den kan brukes i MapLibre GL JS og andre kartbiblioteker som leser MapLibre-stiler.

Felles informasjon om API-nøkkel, forbruk og feilkoder står i [Kartdata-oversikten](README.md).

## Adresse

```
https://kartdata.api.norkart.no/flyfoto/{stil}/style.json?api_key={DIN_API_NØKKEL}
```

## Kartstiler

| Stil | Viser |
| --- | --- |
| `ortofoto` | Bare flyfoto. |
| `hybrid` | Flyfoto med veier og stedsnavn. |

Skriv stilnavnet med små bokstaver. Kartstilene har ingen startposisjon, så appen må sette `center` og `zoom` selv.

Historiske flyfoto er ikke med i Flyfoto API.

## Eksempel: MapLibre GL JS

```bash
npm install maplibre-gl
```

```javascript
import * as maplibregl from 'maplibre-gl';
import 'maplibre-gl/dist/maplibre-gl.css';
import maplibreWorkerUrl from 'maplibre-gl/dist/maplibre-gl-worker.mjs?worker&url';

// Med Vite finner ikke MapLibre workeren sin selv, så pek på den.
maplibregl.setWorkerUrl(maplibreWorkerUrl);

// Kartet tegnes i <div id="map"></div>, som må ha en høyde, for eksempel 500px.
const norkart = 'https://kartdata.api.norkart.no/';

// Kildehenvisningen som skal vises i alle kart.
const attribution = '© 2026 Norkart AS, Geovekst og kommunene, Oslo kommune PBE, OpenStreetMap';

// API-nøkkelen fra env-filen. Med Vite må navnet starte med VITE_ for å nå nettleseren.
const apiKey = import.meta.env.VITE_NORKART_FLYFOTO_API_KEY;

// Nøkkelen skal med på alle kall til Norkart, også fliser, sprites og fonter. Den står i url-en:
// en header gir et CORS-preflight-kall per flis.
const withApiKey = (url) => {
  const withKey = new URL(url);
  withKey.searchParams.set('api_key', apiKey);
  return withKey.toString();
};

new maplibregl.Map({
  container: 'map',
  style: `${norkart}flyfoto/ortofoto/style.json`,
  center: [15, 65],
  zoom: 3.5,
  transformRequest: (url) => ({url: url.startsWith(norkart) ? withApiKey(url) : url}),
  // Kildehenvisningen skal alltid vises i kartet. compact: false hindrer at den blir en i-knapp på smale skjermer.
  attributionControl: {customAttribution: attribution, compact: false},
});
```

Eksempelet bruker Vite. `?worker&url` er Vite sin måte å hente adressen til MapLibre-workeren på. Med et annet byggverktøy gir du `setWorkerUrl` adressen til `maplibre-gl/dist/maplibre-gl-worker.mjs` slik byggverktøyet gjør det.

Sjekken på `norkart` er viktig her: `ortofoto`-stilen henter fonter fra en annen vert, og nøkkelen skal ikke sendes dit.

## Flyfoto i andre kartbiblioteker

Biblioteker som ikke leser MapLibre-stiler, kan bruke rasterkilden i `style.json` direkte:

1. Hent `style.json` med nøkkelen.
2. Finn kilden med `"type": "raster"` under `sources`. Flise-URL-en står i `tiles`, og `tileSize` og `maxzoom` står på samme kilde.
3. Bruk flise-URL-en i biblioteket ditt, med `api_key` lagt på hvert kall.

Bruk flise-URL-en slik den står i `style.json`, ikke en du bygger selv. [3D-kart](3d-kart.md#eksempel-cesiumjs) viser hvordan Cesium bruker rasterkilden som tekstur.

## Feilsøking

Se de [felles feilkodene](README.md#feilsøking). Får du `403` på `style.json`, sjekk at stilen er `ortofoto` eller `hybrid`.
