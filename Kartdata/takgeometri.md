# Takgeometri API

> **Pris og mer om Takgeometri API finner du på [produktsiden på norkart.no](https://www.norkart.no/datatjenester/api-takgeometri).**
> Tilgang, forbruk og API-nøkkel finner du på [kartdata.norkart.no](https://kartdata.norkart.no).

REST-API med takflatene på bygg i Norge: helning, retning, lengde, bredde og areal per takflate, og solinnstrålingen på hver takflate gjennom året. Du gjør oppslag på bygningsnummer, koordinat, adresse-ID eller matrikkel-ID, og får en JSON-respons.

Takgeometri API er et JSON-API, ikke en karttjeneste. Kall det fra backend, ikke fra klienten i nettleseren (se [API-nøkkel](#api-nøkkel)).

Saldoen er felles for alle tjenestene i Kartdata. Se [Saldo og forbruk](README.md#saldo-og-forbruk) i Kartdata-oversikten.

## Endepunkter

Base-URL: `https://kartdata.api.norkart.no/takgeometri/takflater/`. Alle endepunktene tar `GET`.

| Oppslag på | Endepunkt |
| --- | --- |
| Bygningsnummer | `GET /takgeometri/takflater/bygning/{bygningsnummer}/utvidet` |
| Koordinat | `GET /takgeometri/takflater/punkt/utvidet?x={lengdegrad}&y={breddegrad}` |
| Adresse-ID | `GET /takgeometri/takflater/adresse/{adresseId}/utvidet` |
| Matrikkel-ID | `GET /takgeometri/takflater/matrikkel/{matrikkelId}/utvidet` |

Endepunktene med `/utvidet` returnerer solinnstrålingen sammen med takgeometrien. Uten `/utvidet` inneholder responsen bare takgeometrien.

- **`bygningsnummer`** (path) er bygningsnummeret fra matrikkelen, bare sifre.
- **`x` og `y`** (query) er lengdegrad og breddegrad i WGS84 (EPSG:4326), for eksempel `x=10.383&y=63.451`. Responsen inneholder **bare den ene takflaten som ligger nærmest koordinaten**, ikke alle takflatene på bygget. Ligger koordinaten utenfor et bygg, kan det være takflaten på nabobygget. Bruk `ByggId` fra responsen i et nytt request mot bygningsnummer-endepunktet for å hente hele taket.
- **`adresseId`** (path) er ID-en til en adresse i Norkarts adressesøk, 20 tegn. Adressesøk er ikke med i Takgeometri API.
- **`matrikkelId`** (path) er 20 sifre: kommunenummer (4), gårdsnummer (5), bruksnummer (4), festenummer (4) og seksjonsnummer (3), nullutfylt. 3005-15/200 blir `30050001502000000000`. Med query-parameteren `includeSeksjoner=true` får du takflatene for alle seksjonene på eiendommen.

### Valgfrie query-parametere

Gjelder endepunktene for bygningsnummer, adresse-ID og matrikkel-ID:

| Parameter | Default | Effekt |
| --- | --- | --- |
| `includeTakfotHoyde` | `false` | Legger til feltet `TakfotHoyde`: høyden fra bakken til takfoten, i meter. |
| `includeHeightOverGround` | `false` | Legger til feltet `GeometriBakkehoyde`: geometrien med z som høyde over bakken i stedet for over havet. |

Begge gjør et oppslag i terrengmodellen per takflate og gir lengre responstid. Sett dem bare når du trenger feltene.

## API-nøkkel

Send nøkkelen i request-headeren `X-WAAPI-TOKEN`:

```bash
curl -s -H "X-WAAPI-TOKEN: $NORKART_TAKGEOMETRI_API_KEY" \
  "https://kartdata.api.norkart.no/takgeometri/takflater/punkt/utvidet?x=10.383&y=63.451"
```

Responsen skal være et JSON-array med én takflate.

- **Kall API-et fra backend.** En nøkkel i klientkoden kan alle besøkende lese ut og bruke, og hvert request trekkes fra saldoen deres. Har appen ingen backend, legg kallet i en API-rute eller serverless-funksjon (for eksempel i Next.js, Netlify eller Vercel) som proxyer requestet og returnerer responsen til klienten.
- **Bruk headeren, ikke `api_key`.** Query-parameteren `api_key` virker også, men da står nøkkelen i URL-en og kan havne i logger.
- **Hold nøkkelen utenfor kildekoden.** Les den fra en miljøvariabel på serveren, uten et prefiks som eksponerer den for klienten (ikke `VITE_` eller `NEXT_PUBLIC_`), og legg env-filen i `.gitignore`.

## Respons

Responsen er et JSON-array med takflater. Finner API-et ingen takflater, er arrayet tomt og statuskoden `200`.

```json
[
  {
    "TakflateId": "…",
    "ByggId": "21068292",
    "Helning": 27.4,
    "Retning": 184.2,
    "Areal3D": 61.3,
    "Solinnstraaling": 812,
    "Geometri": "{\"type\":\"Polygon\",\"coordinates\":[[[10.4016,63.4407,21.5], …]]}"
  }
]
```

Verdiene i eksempelet viser bare strukturen, og responsen har flere felt enn dette. Alle feltene står i tabellen.

![Et hus med saltak der én takflate er markert, med feltene Geometri, Helning, Bredde, Lengde, Areal3D, Areal2D, Retning, TakfotHoyde og Solinnstraaling tegnet inn](images/takgeometri.svg)

| Felt | Type | Innhold |
| --- | --- | --- |
| `TakflateId` | string | ID-en til takflaten. |
| `ByggId` | string | Bygningsnummeret til bygget takflaten hører til. |
| `ByggType` | string | Bygningstypen. |
| `Objekttype` | string | Typen takobjekt. Default er `Takflate_Omriss`. |
| `Helning` | number | Takflatens helning, i grader. |
| `Retning` | number | Himmelretningen takflaten vender mot, i grader. |
| `Lengde`, `Bredde` | number | Takflatens lengde og bredde, i meter. |
| `Areal2D` | number | Arealet projisert ned i planet (sett rett ovenfra), i m². |
| `Areal3D` | number | Det faktiske arealet av den skrå takflaten, i m². |
| `Geometri` | string | Omrisset av takflaten som GeoJSON-polygon, **serialisert som string**. Koordinatene er lengdegrad og breddegrad i WGS84, og z er høyden over havet i meter. |
| `GeometriBakkehoyde` | string | Samme omriss, med z som høyde over bakken. Bare med `includeHeightOverGround=true`. |
| `TakfotHoyde` | number \| null | Høyden fra bakken til takfoten, i meter. Bare med `includeTakfotHoyde=true`. |
| `Solinnstraaling` | integer | Gjennomsnittlig solinnstråling per år, i kWh/m². Effekten fra solcellepaneler er typisk 16–22 % av dette. Bare med `/utvidet`. |
| `Januar` … `Desember` | integer | Gjennomsnittlig solinnstråling per måned, i kWh/m². Bare med `/utvidet`. |
| `Time_maxprod` | integer | Timen på døgnet med mest solinnstråling (0–24). Bare med `/utvidet`. |

`Geometri` er en string med GeoJSON, ikke et GeoJSON-objekt. Deserialiser den med `JSON.parse` før du rendrer den i et kart.

## Eksempel: Node.js

Eksempelet kjører på serveren, med `fetch` fra Node 18 eller nyere. Det henter takflaten nærmest en koordinat, og deretter alle takflatene på bygget som en GeoJSON FeatureCollection du kan rendre i et kart.

```javascript
const baseUrl = 'https://kartdata.api.norkart.no/takgeometri/takflater';

// API-nøkkelen fra env-filen på serveren. Den skal ikke eksponeres for klienten.
const apiKey = process.env.NORKART_TAKGEOMETRI_API_KEY;

async function get(url) {
  const response = await fetch(url, {headers: {'X-WAAPI-TOKEN': apiKey}});
  if (!response.ok) {
    // Med X-Correlation-ID finner vi requestet i loggene våre hvis du kontakter oss om feilen.
    throw new Error(`Takgeometri returnerte ${response.status}, X-Correlation-ID ${response.headers.get('X-Correlation-ID')}`);
  }
  return response.json();
}

// Takflaten nærmest en koordinat (lengdegrad og breddegrad i WGS84), eller undefined.
export async function takflateVedKoordinat(lengdegrad, breddegrad) {
  const [takflate] = await get(`${baseUrl}/punkt/utvidet?x=${lengdegrad}&y=${breddegrad}`);
  return takflate;
}

// Alle takflatene på et bygg, som en GeoJSON FeatureCollection.
export async function takForBygg(bygningsnummer) {
  const takflater = await get(`${baseUrl}/bygning/${encodeURIComponent(bygningsnummer)}/utvidet`);
  return {
    type: 'FeatureCollection',
    features: takflater.map(({Geometri, GeometriBakkehoyde, ...properties}) => ({
      type: 'Feature',
      // Geometri er GeoJSON serialisert som string.
      geometry: Geometri ? JSON.parse(Geometri) : null,
      properties,
    })),
  };
}

// Bruk: finn bygget på en koordinat, og hent hele taket.
const takflate = await takflateVedKoordinat(10.383, 63.451);
if (takflate) {
  const tak = await takForBygg(takflate.ByggId);
  const areal = tak.features.reduce((sum, f) => sum + f.properties.Areal3D, 0);
  console.log(`Bygg ${takflate.ByggId}: ${tak.features.length} takflater, ${areal.toFixed(1)} m² tak`);
}
```

Skal taket vises i et kart i nettleseren, lar du klienten kalle ditt eget backend-endepunkt, som kaller Takgeometri API. Bakgrunnskartet kan komme fra [Bakgrunnskart vektor API](bakgrunnskart-vektor.md) eller [Flyfoto API](flyfoto.md).

## Verdt å vite

- **Hvert request trekkes fra saldoen.** Et request mot Takgeometri koster mer enn en kartflis. Cache responsen per bygg i stedet for å hente den på nytt hver gang noen ser på bygget, og ikke send requester mens brukeren skriver eller panorerer i kartet. Vent til brukeren har valgt et bygg (debounce).
- **Ett request per bygg.** Har du bygningsnummeret, bruk bygningsnummer-endepunktet direkte. Koordinatoppslaget returnerer bare én takflate, så du trenger et request til for resten av taket.
- **Lavere rate limit enn kartene.** Får du `429`, vent litt og prøv igjen (backoff). Grensen gjelder per kunde, så alle brukerne av appen deler den.

## Feilsøking

| Statuskode | Betyr | Tiltak |
| --- | --- | --- |
| `200` med tomt array | Ingen takflater for bygget, adressen eller eiendommen. | Sjekk ID-en. Ikke alle bygg har takflater. |
| `400` | Path-parameteren har feil format. | Bygningsnummer er bare sifre. Adresse-ID er 20 tegn. Matrikkel-ID er 20 sifre (se [Endepunkter](#endepunkter)). |
| `401` | Nøkkelen mangler eller er ugyldig. | Send nøkkelen for Takgeometri i headeren `X-WAAPI-TOKEN`. |
| `404` | Endepunktet finnes ikke. | Sjekk pathen. Den skal starte med `/takgeometri/takflater/`. |
| `429` | For mange requester. Grensen gjelder per kunde, så alle brukerne av appen deler den. | Vent litt og prøv igjen (backoff). |

Alle responser har headeren `X-Correlation-ID`. Ta den med når du kontakter oss om en feil, så finner vi requestet i loggene våre.
