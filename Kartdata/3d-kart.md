# 3D-kart API

Terreng, bygg og trær over Norge i 3D, for [CesiumJS](https://cesium.com/platform/cesiumjs/) eller andre 3D-biblioteker som leser formatene under. Nøkkelen for 3D-kart gir også tilgang til flyfoto som tekstur på terrenget.

Felles informasjon om API-nøkkel, forbruk og feilkoder står i [Kartdata-oversikten](README.md).

## Adresser

| Innhold | Format | Adresse |
| --- | --- | --- |
| Terreng | Cesium quantized mesh | `https://api.kartdata.norkart.no/3d-kart/terreng/layer.json` |
| Bygg | 3D Tiles | `https://api.kartdata.norkart.no/3d-kart/3d-tiles/tileserver.fcgi/tileset.json` |
| Trær | 3D Tiles | `https://api.kartdata.norkart.no/3d-kart/3d-tiles/tileserver_skog.fcgi/tileset.json` |
| Flyfoto som tekstur | Kartstil (style.json) med rasterfliser | `https://api.kartdata.norkart.no/flyfoto/ortofoto/style.json` |

Legg `?api_key={DIN_API_NØKKEL}` på alle kall. I CesiumJS gir du terrenget mappen (`…/3d-kart/terreng/`), så henter Cesium `layer.json` selv.

## Eksempel: CesiumJS

```bash
npm install cesium
```

Cesium trenger de statiske filene sine (`Workers`, `Assets`, `ThirdParty` og `Widgets` fra `cesium/Build/Cesium`) servert fra appen, og `window.CESIUM_BASE_URL` satt til adressen de ligger på, før Cesium lastes. Se [Cesium sin oppsettsguide](https://cesium.com/learn/cesiumjs-learn/cesiumjs-quickstart/) for byggverktøyet ditt.

```javascript
import * as Cesium from 'cesium';
import 'cesium/Build/Cesium/Widgets/widgets.css';

// Kartet tegnes i <div id="map"></div>, som må ha en høyde, for eksempel 500px.
const norkart = 'https://api.kartdata.norkart.no/';

// API-nøkkelen fra env-filen. Med Vite må navnet starte med VITE_ for å nå nettleseren.
const apiKey = import.meta.env.VITE_NORKART_3D_API_KEY;

// Nøkkelen står i url-en, og Cesium tar den med på alle url-er den lager ut fra ressursen.
// En header gir et CORS-preflight-kall per flis.
const resource = (url) => new Cesium.Resource({url, queryParameters: {api_key: apiKey}});

const viewer = new Cesium.Viewer('map', {baseLayer: false, baseLayerPicker: false, geocoder: false});

// Terreng
viewer.terrainProvider = await Cesium.CesiumTerrainProvider.fromUrl(
  resource(`${norkart}3d-kart/terreng/`),
  {requestVertexNormals: true},
);

// Flyfoto som tekstur: rasterkilden i kartstilen. Peker fliseadressen på Norkarts kartserver, skrives den om til
// /flyfoto/ på api.kartdata.norkart.no, og nøkkelen sendes bare dit.
const kartserver = 'https://kvp.maps.norkart.no/mvt/norkart-basemap/';
const styleUrl = `${norkart}flyfoto/ortofoto/style.json`;
const style = await resource(styleUrl).fetchJson();
const raster = Object.values(style.sources).find((source) => source.type === 'raster' && source.tiles?.length);
const tile = new URL(raster.tiles[0], styleUrl).toString();
const tileUrl = tile.startsWith(kartserver) ? `${norkart}flyfoto/${tile.slice(kartserver.length)}` : tile;
const tileSize = raster.tileSize ?? 256;
viewer.imageryLayers.addImageryProvider(
  new Cesium.UrlTemplateImageryProvider({
    url: tileUrl.startsWith(norkart) ? resource(tileUrl) : tileUrl,
    tilingScheme: new Cesium.WebMercatorTilingScheme(),
    maximumLevel: raster.maxzoom ?? 20,
    tileWidth: tileSize,
    tileHeight: tileSize,
  }),
);

// Bygg og trær
for (const tileset of ['tileserver.fcgi', 'tileserver_skog.fcgi']) {
  viewer.scene.primitives.add(
    await Cesium.Cesium3DTileset.fromUrl(resource(`${norkart}3d-kart/3d-tiles/${tileset}/tileset.json`)),
  );
}

// Oslo sentrum
viewer.camera.setView({destination: Cesium.Cartesian3.fromDegrees(10.75, 59.91, 1500)});
```

## Verdt å vite

- **Send nøkkelen som `api_key`, aldri som header.** På 3D-kart avvises CORS-preflight-kallet som en header utløser, så kartet laster ikke i nettleseren.
- **Teksturene til trærne** hentes fra `https://api.kartdata.norkart.no/3d-tiles/models/…`, utenfor `/3d-kart/`. Cesium legger nøkkelen på disse kallene selv når du bruker `Cesium.Resource` som i eksempelet. Har appen en Content Security Policy eller en liste over tillatte adresser, må denne stien være med.
- **Flyfoto som tekstur** bruker samme adresse som [Flyfoto API](flyfoto.md), men 3D-nøkkelen gir bare stilen `ortofoto`.

## Feilsøking

Se de [felles feilkodene](README.md#feilsøking).

| Symptom | Årsak og tiltak |
| --- | --- |
| `403` på `layer.json` eller `tileset.json` | Nøkkelen mangler, er feil eller gjelder en annen tjeneste. Bruk 3D-nøkkelen som `api_key`. |
| CORS-feil i nettleseren | Nøkkelen sendes som header. Send den som `api_key` i URL-en. |
| Trærne mangler tekstur (`403` på `/3d-tiles/models/…`) | Nøkkelen er ikke med på kallene Cesium lager selv. Lag tilesettet med `Cesium.Resource` og `queryParameters`, som i eksempelet. |
| Feil om `Workers` eller `Assets` i konsollen | `CESIUM_BASE_URL` er ikke satt, eller Cesiums statiske filer serveres ikke fra appen. |
