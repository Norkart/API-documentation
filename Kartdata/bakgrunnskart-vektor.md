# Bakgrunnskart vektor API

> **Pris og mer om Bakgrunnskart vektor API finner du på [produktsiden på norkart.no](https://www.norkart.no/datatjenester/vektor-basiskart).**
> Tilgang, forbruk og API-nøkkel finner du på [kartdata.norkart.no](https://kartdata.norkart.no).

Ferdig stylede bakgrunnskart over hele Norge i vektorformat, med daglig oppdatering fra kommunene. Kartene leveres som en kartstil (`style.json`) etter [MapLibre Style Specification](https://maplibre.org/maplibre-style-spec/), som er den samme som Mapbox Style Specification. De kan brukes i alle kartbiblioteker som leser den, for eksempel MapLibre GL JS, OpenLayers med `ol-mapbox-style` og MapLibre Native på mobil.

Felles informasjon om API-nøkkel, forbruk og feilkoder står i [Kartdata-oversikten](README.md).

## Adresse

```
https://kartdata.api.norkart.no/vektor-basiskart/{stil}/style.json?api_key={DIN_API_NØKKEL}
```

## Kartstiler

| Stil | Viser |
| --- | --- |
| `standard` | Kart i full farge med stedsnavn. Standardvalget. |
| `standard-without-text` | Kart i full farge uten tekst. |
| `greyscale` | Dempet kart i gråtoner, egnet under egne data. |
| `greyscale-without-text` | Dempet kart i gråtoner uten tekst. |
| `darkmode` | Mørkt kart for apper med mørkt tema. |
| `transparent` | Veier, grenser og stedsnavn uten bakgrunn, til å legge over flyfoto eller egne lag. |

Flyfoto finner du i [Flyfoto API](flyfoto.md).

Skriv stilnavnet med små bokstaver. Kartstilene har ingen startposisjon, så appen må sette `center` og `zoom` selv. `center: [15, 65]` og `zoom: 3.5` viser hele Norge.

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
const apiKey = import.meta.env.VITE_NORKART_VEKTOR_API_KEY;

// Nøkkelen skal med på alle kall til Norkart, også fliser, sprites og fonter. Den står i url-en:
// en header gir et CORS-preflight-kall per flis.
const withApiKey = (url) => {
  const withKey = new URL(url);
  withKey.searchParams.set('api_key', apiKey);
  return withKey.toString();
};

new maplibregl.Map({
  container: 'map',
  style: `${norkart}vektor-basiskart/standard/style.json`,
  center: [15, 65],
  zoom: 3.5,
  transformRequest: (url) => ({url: url.startsWith(norkart) ? withApiKey(url) : url}),
  // Kildehenvisningen skal alltid vises i kartet. compact: false hindrer at den blir en i-knapp på smale skjermer.
  attributionControl: {customAttribution: attribution, compact: false},
});
```

Eksempelet bruker Vite. `?worker&url` er Vite sin måte å hente adressen til MapLibre-workeren på. Med et annet byggverktøy gir du `setWorkerUrl` adressen til `maplibre-gl/dist/maplibre-gl-worker.mjs` slik byggverktøyet gjør det.

`transformRequest` kalles for hvert kall kartet gjør. Sjekken på `norkart` gjør at nøkkelen bare sendes til Norkart, ikke til andre verter.

Bytt stil ved å endre `standard` i adressen til en av stilene i tabellen over.

## Slå lag av og på

Alle lagene ligger i `style.json`, og du slår dem av og på med lagets `id`. Slik viser du byggskygge:

```javascript
map.on('load', () => {
  map.setLayoutProperty('bygning_fkbbsk_skyggebygg', 'visibility', 'visible');
});
```

Se `layers` i `style.json` for hvilke lag som finnes.

## Egne tekstlag

Bruker du egne tekstlag oppå kartet, bruk én font som kartstilen selv bruker, for eksempel `Noto Sans Regular`. En liste med flere fonter, eller et fontnavn med tall eller bindestrek, gir `403` på fontene.

## Oppdatering og mellomlagring

Kartene oppdateres hver natt. Nettleseren gjenbruker fliser til kl. 05:00 UTC, så nye data vises dagen etter.

## Feilsøking

Se også de [felles feilkodene](README.md#feilsøking).

| Symptom | Årsak og tiltak |
| --- | --- |
| `401` bare på fliser, sprites eller fonter | Nøkkelen er ikke lagt på alle kall. Bruk `transformRequest` som i eksempelet. |
| `403` på `style.json` | Stilen finnes ikke i tabellen over. |
| `403` bare på fliser | Appen bygger flise-URL-ene selv. Bruk URL-ene fra `style.json`. |
| `403` bare på fonter | Se [Egne tekstlag](#egne-tekstlag). |
| `404` på `style.json` | Stilnavnet har store bokstaver. |
| Kartet åpner langt unna Norge | Kartstilen har ingen startposisjon. Sett `center` og `zoom`. |
