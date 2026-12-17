# Kom i gang med en KI-assistent

> **Få tilgang, se forbruk og hent API-nøkkel på [kartdata.norkart.no](https://kartdata.norkart.no).**

Bygger du med en KI-assistent, som Claude, Cursor, Copilot, Lovable eller Bolt, kan du kopiere en av promptene under. De inneholder adressene og reglene assistenten trenger for å få kartet til å virke første gang.

Felles informasjon om API-nøkkel, forbruk og feilkoder står i [Kartdata-oversikten](README.md).

## Slik gjør du det

1. Aktiver tilgang til tjenesten og hent API-nøkkelen på [kartdata.norkart.no](https://kartdata.norkart.no).
2. Kopier prompten for tjenesten din og lim den inn hos assistenten.
3. Assistenten legger til en env-fil, som oftest `.env`, og sier hvilken fil nøkkelen skal inn i. Lim inn nøkkelen der. Ikke lim den inn i chatten.
4. Start appen på nytt, slik at den leser nøkkelen.

Promptene ber assistenten bruke kartbiblioteket appen allerede har. Har appen ingen, bruker den MapLibre GL JS for 2D-kart og CesiumJS for 3D.

## Ny app med kart over Norge

Bruk denne hvis du starter fra null. Den lager en enkel nettside med Vite og Bakgrunnskart vektor API.

```text
Lag en ny nettside med Vite og MapLibre GL JS som viser et kart over hele Norge i full skjerm, med bakgrunnskart fra Norkart Bakgrunnskart vektor API. Legg til en knapp som bytter mellom kartstilene standard, greyscale og darkmode.

Adresser (bytt standard i adressen med stilnavnet):
- Kartstil (style.json): https://kartdata.api.norkart.no/vektor-basiskart/standard/style.json

Regler:
- Send API-nøkkelen som query-parameteren api_key på alle kall til https://kartdata.api.norkart.no/, også kallene kartbiblioteket gjør selv (fliser, sprites, fonter og lignende). Bruk transformRequest i MapLibre til det. Ikke send nøkkelen til andre verter, og ikke send den i en header: fra nettleseren gir det et CORS-preflight-kall per fil, og det slipper ikke gjennom.
- MapLibre GL 6 har ingen default-eksport: importer med import * as maplibregl from 'maplibre-gl'. Med Vite finner MapLibre ikke workeren sin selv: importer den med 'maplibre-gl/dist/maplibre-gl-worker.mjs?worker&url' og gi den til maplibregl.setWorkerUrl.
- Kartstilene har ingen startposisjon. Sett center: [15, 65] og zoom: 3.5.
- Vis kildehenvisningen «© 2026 Norkart AS, Geovekst og kommunene, Oslo kommune PBE, OpenStreetMap» synlig i kartet hele tiden. I MapLibre: attributionControl: {customAttribution: ..., compact: false}, så den ikke blir en i-knapp på smale skjermer. Ikke slå den av eller skjul den.
- Les API-nøkkelen fra miljøvariabelen VITE_NORKART_VEKTOR_API_KEY. Ikke spør meg om den, og ikke skriv den i koden.
- Legg variabelen i .env, sørg for at .env står i .gitignore, og si hvilken fil jeg skal lime nøkkelen inn i.

Dokumentasjon: https://github.com/Norkart/API-documentation/blob/main/Kartdata/bakgrunnskart-vektor.md
```

## Bakgrunnskart vektor API i en app du har

```text
Legg til et bakgrunnskart fra Norkart Bakgrunnskart vektor API i appen min, zoomet slik at hele Norge vises. Bruk kartbiblioteket appen har, eller MapLibre GL JS hvis den ikke har noe.

Adresser:
- Kartstil (style.json): https://kartdata.api.norkart.no/vektor-basiskart/standard/style.json

Regler:
- Send API-nøkkelen som query-parameteren api_key på alle kall til https://kartdata.api.norkart.no/, også kallene kartbiblioteket gjør selv (fliser, sprites, fonter og lignende). Ikke send nøkkelen til andre verter, og ikke send den i en header: fra nettleseren gir det et CORS-preflight-kall per fil, og det slipper ikke gjennom.
- Bruker du MapLibre GL 6: importer med import * as maplibregl from 'maplibre-gl' (ingen default-eksport). Med Vite: importer workeren med 'maplibre-gl/dist/maplibre-gl-worker.mjs?worker&url' og gi den til maplibregl.setWorkerUrl.
- Vis kildehenvisningen «© 2026 Norkart AS, Geovekst og kommunene, Oslo kommune PBE, OpenStreetMap» synlig i kartet hele tiden. I MapLibre: attributionControl: {customAttribution: ..., compact: false}, så den ikke blir en i-knapp på smale skjermer. Ikke slå den av eller skjul den.
- Les API-nøkkelen fra miljøvariabelen NORKART_VEKTOR_API_KEY, med det prefikset byggverktøyet krever for at den skal nå nettleseren (VITE_NORKART_VEKTOR_API_KEY med Vite). Ikke spør meg om den, og ikke skriv den i koden.
- Legg til variabelen i env-filen prosjektet bruker (lag .env hvis ingen finnes, og la resten av filen være). Sørg for at filen står i .gitignore, og si hvilken fil jeg skal lime nøkkelen inn i.

Dokumentasjon: https://github.com/Norkart/API-documentation/blob/main/Kartdata/bakgrunnskart-vektor.md
```

## Flyfoto API

```text
Legg til Norkart Flyfoto API som bakgrunnskart i appen min, zoomet slik at hele Norge vises. Bruk kartbiblioteket appen har, eller MapLibre GL JS hvis den ikke har noe.

Adresser:
- Kartstil (style.json): https://kartdata.api.norkart.no/flyfoto/ortofoto/style.json
- Flyfoto med veier og stedsnavn: bytt ortofoto med hybrid i adressen.

Regler:
- Send API-nøkkelen som query-parameteren api_key på alle kall til https://kartdata.api.norkart.no/, også kallene kartbiblioteket gjør selv (fliser, sprites, fonter og lignende). Ikke send nøkkelen til andre verter: kartstilen henter fonter fra en annen vert. Ikke send den i en header: fra nettleseren gir det et CORS-preflight-kall per fil, og det slipper ikke gjennom.
- Bruker du MapLibre GL 6: importer med import * as maplibregl from 'maplibre-gl' (ingen default-eksport). Med Vite: importer workeren med 'maplibre-gl/dist/maplibre-gl-worker.mjs?worker&url' og gi den til maplibregl.setWorkerUrl.
- Vis kildehenvisningen «© 2026 Norkart AS, Geovekst og kommunene, Oslo kommune PBE, OpenStreetMap» synlig i kartet hele tiden. I MapLibre: attributionControl: {customAttribution: ..., compact: false}, så den ikke blir en i-knapp på smale skjermer. Ikke slå den av eller skjul den.
- Les API-nøkkelen fra miljøvariabelen NORKART_FLYFOTO_API_KEY, med det prefikset byggverktøyet krever for at den skal nå nettleseren (VITE_NORKART_FLYFOTO_API_KEY med Vite). Ikke spør meg om den, og ikke skriv den i koden.
- Legg til variabelen i env-filen prosjektet bruker (lag .env hvis ingen finnes, og la resten av filen være). Sørg for at filen står i .gitignore, og si hvilken fil jeg skal lime nøkkelen inn i.

Dokumentasjon: https://github.com/Norkart/API-documentation/blob/main/Kartdata/flyfoto.md
```

## 3D-kart API

Bytt ut `[ADRESSE]` med stedet kartet skal starte på. Flyfoto som tekstur krever at du også har aktivert tilgang til Flyfoto API. Uten den viser kartet terreng, bygg og trær uten tekstur.

```text
Vis Norkart 3D-kart API med terreng, bygg og trær i appen min, sentrert på [ADRESSE]. Bruk 3D-biblioteket appen har, eller CesiumJS hvis den ikke har noe.

Legg flyfoto som tekstur på terrenget når det finnes en Flyfoto-nøkkel, og vis kartet uten tekstur når den mangler. Flyfotoet er ikke med i 3D-kart API, men er Norkart Flyfoto API, med en egen nøkkel. Flyfotoet er en kartstil (style.json): bruk rasterkilden i den som tekstur. Fliseadressen i den kan peke på https://kvp.maps.norkart.no/mvt/norkart-basemap/: skriv den om til https://kartdata.api.norkart.no/flyfoto/.

Adresser:
- Terreng (Cesium quantized mesh): https://kartdata.api.norkart.no/3d-kart/terreng/
- Bygg (3D Tiles): https://kartdata.api.norkart.no/3d-kart/3d-tiles/tileserver.fcgi/tileset.json
- Trær (3D Tiles): https://kartdata.api.norkart.no/3d-kart/3d-tiles/tileserver_skog.fcgi/tileset.json
- Flyfoto som tekstur (style.json, krever Flyfoto API): https://kartdata.api.norkart.no/flyfoto/ortofoto/style.json

Regler:
- Send 3D-nøkkelen som query-parameteren api_key på alle kall til https://kartdata.api.norkart.no/, unntatt kallene til https://kartdata.api.norkart.no/flyfoto/, som får Flyfoto-nøkkelen i stedet (og den nøkkelen bare dit). Det gjelder også kallene biblioteket gjør selv. I CesiumJS: bruk Cesium.Resource med queryParameters, så følger nøkkelen med på alle url-er Cesium lager. Ikke send nøklene i en header: fra nettleseren gir det et CORS-preflight-kall per fil, og det slipper ikke gjennom.
- CesiumJS trenger de statiske filene sine (Workers, Assets, ThirdParty og Widgets fra cesium/Build/Cesium) servert fra appen, og window.CESIUM_BASE_URL satt før Cesium lastes. Sett det opp for byggverktøyet appen bruker.
- Hvert kall koster penger, så hold antallet nede: sett screenSpaceCameraController.maximumZoomDistance til 20000, globe.maximumScreenSpaceError til 4 og globe.tileCacheSize til 300, gi tilesettene maximumScreenSpaceError 24, og vis trærne bare når kameraet er under 2000 meter (show = false på tilesettet ellers). Lag Viewer bare én gang, også når komponenten rendres på nytt.
- Vis kildehenvisningen «© 2026 Norkart AS, Geovekst og kommunene, Oslo kommune PBE, OpenStreetMap» synlig i kartet hele tiden. I CesiumJS: viewer.creditDisplay.addStaticCredit(new Cesium.Credit(tekst, true)). Ikke skjul den.
- Les 3D-nøkkelen fra miljøvariabelen NORKART_3D_API_KEY og Flyfoto-nøkkelen fra NORKART_FLYFOTO_API_KEY, med det prefikset byggverktøyet krever for at de skal nå nettleseren (VITE_ med Vite). Ikke spør meg om dem, og ikke skriv dem i koden.
- Legg til variablene i env-filen prosjektet bruker (lag .env hvis ingen finnes, og la resten av filen være). Sørg for at filen står i .gitignore, og si hvilken fil jeg skal lime nøklene inn i.

Dokumentasjon: https://github.com/Norkart/API-documentation/blob/main/Kartdata/3d-kart.md
```

## Takgeometri API

Takgeometri API er et JSON-API, ikke en karttjeneste, og nøkkelen skal bare ligge i backend. Har appen ingen backend, sier assistenten fra før den skriver kode. Bytt ut `[ADRESSE]` med bygget du vil teste med.

```text
Vis takflatene og solinnstrålingen for bygget på [ADRESSE] i appen min, med helning, retning, areal og solinnstråling per år for hver takflate. Bruk Norkart Takgeometri API.

Endepunkter:
- Takflaten nærmest en koordinat: https://kartdata.api.norkart.no/takgeometri/takflater/punkt/utvidet?x={lengdegrad}&y={breddegrad}
- Alle takflatene på et bygg: https://kartdata.api.norkart.no/takgeometri/takflater/bygning/{bygningsnummer}/utvidet

Regler:
- Kall API-et fra backend (API-rute eller serverless-funksjon), ikke fra klienten i nettleseren. Har appen ingen backend, si fra før du skriver kode: en nøkkel i nettleseren kan alle besøkende se og bruke, og hvert request trekkes fra saldoen vår.
- Send API-nøkkelen i headeren X-WAAPI-TOKEN, ikke i url-en.
- Koordinatoppslaget returnerer bare den ene takflaten nærmest koordinaten. Bruk ByggId fra responsen i et nytt request mot bygningsnummer-endepunktet for å hente alle takflatene på bygget.
- Feltet Geometri er GeoJSON serialisert som string, i WGS84. Deserialiser det med JSON.parse før du rendrer det.
- Hvert request koster penger. Cache responsen for et bygg, og send requestet først når brukeren har valgt et bygg, ikke for hver bokstav brukeren skriver eller hver gang kartet flyttes.
- Les API-nøkkelen fra miljøvariabelen NORKART_TAKGEOMETRI_API_KEY på serveren, uten prefiks som sender den til nettleseren (ikke VITE_ eller NEXT_PUBLIC_). Ikke spør meg om den, og ikke skriv den i koden.
- Legg til variabelen i env-filen prosjektet bruker (lag .env hvis ingen finnes, og la resten av filen være). Sørg for at filen står i .gitignore, og si hvilken fil jeg skal lime nøkkelen inn i.

Dokumentasjon: https://github.com/Norkart/API-documentation/blob/main/Kartdata/takgeometri.md
```

Takgeometri API har ikke adressesøk. Assistenten trenger koordinaten eller bygningsnummeret til bygget for å gjøre oppslaget.

## Når kartet ikke vises

Lim inn denne hvis kartet er blankt eller bare delvis lastet:

```text
Kartet fra Norkart vises ikke som det skal. Finn feilen slik:
1. Se i nettleserkonsollen og nettverksfanen etter kall til https://kartdata.api.norkart.no/ og hvilken status de får.
2. 401 eller 403 bare på fliser, sprites, fonter eller 3D-filer betyr at api_key ikke er med på kallene kartbiblioteket gjør selv. Legg den på alle url-er til https://kartdata.api.norkart.no/ (transformRequest i MapLibre, Cesium.Resource med queryParameters i CesiumJS).
3. 401 eller 403 på alle kall betyr at nøkkelen mangler eller er feil. Sjekk at env-variabelen har riktig navn og prefiks, og at appen er startet på nytt etter at nøkkelen ble lagt inn.
4. CORS-feil betyr at nøkkelen sendes i en header. Send den som query-parameteren api_key i stedet.
5. 404 på style.json betyr feil sti eller stilnavn med store bokstaver.
6. Feil om workeren i MapLibre betyr at maplibregl.setWorkerUrl mangler (MapLibre GL 6 med Vite).
Fiks feilen og forklar kort hva som var galt.

Feilkoder: https://github.com/Norkart/API-documentation/blob/main/Kartdata/README.md#feilsøking
```

## Verdt å vite

- **Nøkkelen til kartene er synlig i nettleseren.** Alle kall med den telles på virksomheten deres. Legg den aldri i koden eller i git, og ikke del den i chatten med assistenten. Nøkkelen til Takgeometri API skal bare ligge på serveren.
- **Kildehenvisningen skal vises i kartet.** Promptene ber assistenten legge den inn. Sjekk at den står i kartet før du publiserer. Se [Kildehenvisning](README.md#kildehenvisning).
- **Hvert kall trekkes fra saldoen deres**, også flisene kartet henter. Følg med på forbruket i Kartdata mens du tester.
