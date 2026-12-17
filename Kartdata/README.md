# Norkart Kartdata: API-er på kartdata.api.norkart.no

> **Få tilgang, se forbruk og hent API-nøkkel på [kartdata.norkart.no](https://kartdata.norkart.no).**

[Kartdata](https://kartdata.norkart.no) er Norkarts selvbetjente løsning for kart-API-er. Du registrerer virksomheten, forhåndskjøper en saldo hos oss, aktiverer tilgang til API-tjenestene du vil bruke og henter en API-nøkkel per tjeneste. Alle tjenestene nås på én adresse:

```
https://kartdata.api.norkart.no
```

## Tjenester

| Tjeneste | Base-URL | Eksempel på inngang | Format | Dokumentasjon |
| --- | --- | --- | --- | --- |
| [Bakgrunnskart vektor API](https://www.norkart.no/datatjenester/vektor-basiskart) | `https://kartdata.api.norkart.no/vektor-basiskart/` | `…/vektor-basiskart/standard/style.json` | Kartstil (style.json) med vektorfliser | [bakgrunnskart-vektor.md](bakgrunnskart-vektor.md) |
| [Flyfoto API](https://www.norkart.no/datatjenester/api-flyfoto) | `https://kartdata.api.norkart.no/flyfoto/` | `…/flyfoto/ortofoto/style.json` | Kartstil (style.json) med rasterfliser | [flyfoto.md](flyfoto.md) |
| [3D-kart API: bygg](https://www.norkart.no/datatjenester/3d-kart-api) | `https://kartdata.api.norkart.no/3d-kart/3d-tiles/` | `…/3d-kart/3d-tiles/tileserver.fcgi/tileset.json` | 3D Tiles | [3d-kart.md](3d-kart.md) |
| [3D-kart API: trær](https://www.norkart.no/datatjenester/3d-kart-api) | `https://kartdata.api.norkart.no/3d-kart/3d-tiles/` | `…/3d-kart/3d-tiles/tileserver_skog.fcgi/tileset.json` | 3D Tiles | [3d-kart.md](3d-kart.md) |
| [3D-kart API: terreng](https://www.norkart.no/datatjenester/3d-kart-api) | `https://kartdata.api.norkart.no/3d-kart/terreng/` | `…/3d-kart/terreng/layer.json` | Cesium quantized mesh | [3d-kart.md](3d-kart.md) |
| [Takgeometri API](https://www.norkart.no/datatjenester/api-takgeometri) | `https://kartdata.api.norkart.no/takgeometri/` | `…/takgeometri/takflater/bygning/{bygningsnummer}/utvidet` | JSON | [takgeometri.md](takgeometri.md) |

Tjenestenavnet lenker til produktsiden på norkart.no. Tjenestene støtter bare `GET`.

## Kom i gang

1. Registrer virksomheten på [kartdata.norkart.no](https://kartdata.norkart.no).
2. Forhåndskjøp en saldo (minst 5 000 kr) og aktiver tilgang til tjenesten du vil bruke.
3. Hent API-nøkkelen for tjenesten i Kartdata. Du får én nøkkel per tjeneste, og nøkkelen gir bare tilgang til den tjenesten.
4. Test nøkkelen. Kommandoen skal skrive ut `200`:

```bash
curl -s -o /dev/null -w "%{http_code}\n" \
  "https://kartdata.api.norkart.no/vektor-basiskart/standard/style.json?api_key=$NORKART_VEKTOR_API_KEY"
```

Bytt ut adressen med inngangen til tjenesten du har aktivert (se tabellen over). Takgeometri API tar nøkkelen i en header, se [takgeometri.md](takgeometri.md#api-nøkkel).

## API-nøkkel

Kartene (Bakgrunnskart vektor API, Flyfoto API og 3D-kart API) tar nøkkelen som query-parameteren `api_key` på **alle** kall til `https://kartdata.api.norkart.no/`:

```
https://kartdata.api.norkart.no/flyfoto/ortofoto/style.json?api_key={DIN_API_NØKKEL}
```

Det gjelder ikke bare inngangen (`style.json`, `tileset.json`, `layer.json`). Kartbiblioteket henter selv fliser, sprites, fonter og 3D-filer ut fra lenkene i responsen, og nøkkelen må med på hvert av disse requestene. Kodeeksemplene for hver tjeneste viser hvordan du gjør det i MapLibre GL JS og CesiumJS.

- **Bruk query-parameter fra nettleseren, ikke header.** En header gir et CORS-preflight-kall per fil, og på 3D-kart blir preflight-kallet avvist. Fra en server (uten CORS) kan du også sende nøkkelen i headeren `x-waapi-token`.
- **Send nøkkelen bare til `kartdata.api.norkart.no`.** Enkelte kartstiler henter fonter fra andre verter, og nøkkelen skal ikke følge med dit. Sjekk at URL-en starter med `https://kartdata.api.norkart.no/` før du legger på nøkkelen.
- **Hold nøkkelen utenfor koden.** Les den fra en miljøvariabel og legg env-filen i `.gitignore`. Med Vite må variabelen starte med `VITE_` for å nå nettleseren, for eksempel `VITE_NORKART_VEKTOR_API_KEY`.
- **Nøkkelen er synlig i en nettleserapp.** Alle kall med nøkkelen telles på virksomheten deres. Hvis nøkkelen har lekket, kontakt oss så får dere en ny.

Takgeometri API er et JSON-API, ikke et kart. Det kalles fra serveren i appen, med nøkkelen i headeren `X-WAAPI-TOKEN`. Se [Takgeometri API](takgeometri.md#api-nøkkel).

## Kildehenvisning

Alle kart som bruker tjenestene i Kartdata, må vise denne kildehenvisningen synlig i kartet:

```text
© 2026 Norkart AS, Geovekst og kommunene, Oslo kommune PBE, OpenStreetMap
```

Det gjelder Bakgrunnskart vektor API, Flyfoto API og 3D-kart API, både i nettsider og i apper.

- **MapLibre GL JS:** legg teksten i `attributionControl: {customAttribution: …, compact: false}`. Uten `compact: false` blir kildehenvisningen en liten i-knapp når kartet er 640 piksler bredt eller smalere.
- **CesiumJS:** legg den til med `viewer.creditDisplay.addStaticCredit(new Cesium.Credit(…, true))`.
- **Ikke skjul den.** Ikke slå av kildehenvisningen med `attributionControl: false` eller skjul den med CSS.

Kodeeksemplene for hver tjeneste viser hvordan.

## Saldo og forbruk

Du betaler ved å forhåndskjøpe en saldo hos oss. Minste kjøp er 5 000 kr, og saldoen gjelder alle tjenestene i Kartdata.

Hvert kall med nøkkelen telles, også flisene og filene kartbiblioteket henter selv, og trekkes fra saldoen. Du ser forbruket og saldoen på [kartdata.norkart.no](https://kartdata.norkart.no). Der fyller du også på saldoen når den er tom.

### Tips til hvordan du begrenser antall kall

Et kart henter mange fliser, og det er antallet kall som teller. Dette gjelder alle tjenestene:

- **Begrens området og zoomen.** I MapLibre holder `maxBounds` kartet innenfor området appen trenger, og `minZoom` hindrer at brukeren zoomer ut over hele landet.
- **Lag kartet én gang.** Et nytt kart henter kartstil, fliser, sprites og fonter på nytt. I React og lignende rammeverk lager en ny rendering eller hot reload ellers kartet på nytt. Bytter du kartstil, bruk `map.setStyle` på kartet du har.
- **La nettleseren mellomlagre.** Fliser nettleseren har lagret, hentes ikke fra oss på nytt. Ikke legg til parametere som endrer seg i URL-en, som et tidsstempel, og bruk den samme nøkkelen hele tiden.
- **La være å hente utløpte fliser på nytt.** MapLibre henter fliser på nytt når de går ut på dato. Står kartet åpent lenge, sparer `refreshExpiredTiles: false` kall. Ulempen er at kartet ikke viser dagens oppdateringer før brukeren laster siden på nytt.
- **Følg med mens du utvikler.** Fanen Nettverk (Network) i utviklerverktøyene i nettleseren viser hvert kall. Filtrer på `kartdata.api.norkart.no`.

3D-kart gjør flest kall. Se tipsene for CesiumJS i [3D-kart](3d-kart.md#tips-til-hvordan-du-begrenser-antall-kall). Et kall til Takgeometri koster mer enn en kartflis, se [Verdt å vite](takgeometri.md#verdt-å-vite) for Takgeometri.

## Feilsøking

| Status | Betyr | Tiltak |
| --- | --- | --- |
| `401` på Bakgrunnskart vektor API eller Flyfoto API | Nøkkelen mangler eller er feil. | Sjekk at `api_key` er med og at nøkkelen er riktig. |
| `401` på Takgeometri API | Nøkkelen mangler eller er feil. | Send nøkkelen for Takgeometri i headeren `X-WAAPI-TOKEN`. |
| `401` bare på fliser, sprites eller fonter | Nøkkelen er lagt på inngangen, men ikke på kallene biblioteket gjør selv. | Legg nøkkelen på alle URL-er til `kartdata.api.norkart.no` (`transformRequest` i MapLibre, `Cesium.Resource` i Cesium). |
| `403` på 3D-kart | Nøkkelen mangler, er feil eller gjelder en annen tjeneste. | Bruk nøkkelen for 3D-kart, og send den som `api_key`. |
| `403` på `style.json` | Kartstilen finnes ikke, eller den er ikke med i tjenesten du har aktivert. | Se hvilke stiler tjenesten gir i dokumentasjonen for tjenesten. |
| `404` | Adressen finnes ikke, eller stilnavnet har store bokstaver. | Sjekk stien mot tabellen over. Stilnavn skrives med små bokstaver. |
| `429` | For mange kall. Grensen gjelder per kunde, så alle brukerne av appen deler den. | Vent litt og prøv igjen. |

Alle responser har headeren `X-Correlation-ID`. Ta den med når du kontakter oss om en feil, så finner vi requestet i loggene våre.

## Bruke en KI-kodeassistent

Ferdige prompter du kan kopiere, for hver tjeneste og for en ny app, står i [Kom i gang med en KI-assistent](ki-prompter.md).

Ber du en KI-assistent (Claude, Copilot, Cursor o.l.) legge inn kartet, gi den disse reglene sammen med adressen til tjenesten:

- Send API-nøkkelen som query-parameteren `api_key` på alle kall til `https://kartdata.api.norkart.no/`, også kallene kartbiblioteket gjør selv (fliser, sprites, fonter). Ikke send den i en header.
- Les nøkkelen fra en miljøvariabel, ikke skriv den i koden, og sørg for at env-filen står i `.gitignore`.
- Med MapLibre GL 6 og Vite: MapLibre GL 6 har ingen default-eksport, og med Vite finner den ikke workeren sin selv. Importer workeren med `maplibre-gl/dist/maplibre-gl-worker.mjs?worker&url` og gi den til `maplibregl.setWorkerUrl`, ellers laster ikke kartet.
- På 3D-kart: kallene til `/flyfoto/` (flyfoto som tekstur) får nøkkelen til Flyfoto API, og den nøkkelen skal bare dit. Alle andre kall får 3D-nøkkelen.

## Kontakt

Spørsmål om tilgang, nøkler eller feil: [datatjenester@norkart.no](mailto:datatjenester@norkart.no).
