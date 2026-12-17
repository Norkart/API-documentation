# Takgeometri API

> **Pris og mer om Takgeometri API finner du på [produktsiden på norkart.no](https://www.norkart.no/datatjenester/api-takgeometri).**
> Tilgang, forbruk og API-nøkkel finner du på [kartdata.norkart.no](https://kartdata.norkart.no).

Takflatene på bygg i Norge, med helning, retning, lengde, bredde og areal for hver takflate, og solinnstrålingen på hver takflate gjennom året. Du slår opp med bygningsnummer, et punkt, en adresse-ID eller en matrikkel-ID, og får svar i JSON.

Takgeometri API er et JSON-API, ikke et kart. Kall det fra serveren i appen din, ikke fra nettleseren (se [API-nøkkel](#api-nøkkel)).

Felles informasjon om forbruk og feilkoder står i [Kartdata-oversikten](README.md).

## Adresser

Alle kall er `GET` og starter med `https://kartdata.api.norkart.no/takgeometri/takflater/`.

| Slå opp med | Adresse |
| --- | --- |
| Bygningsnummer | `…/takgeometri/takflater/bygning/{bygningsnummer}/utvidet` |
| Punkt | `…/takgeometri/takflater/punkt/utvidet?x={lengdegrad}&y={breddegrad}` |
| Adresse-ID | `…/takgeometri/takflater/adresse/{adresseId}/utvidet` |
| Matrikkel-ID | `…/takgeometri/takflater/matrikkel/{matrikkelId}/utvidet` |

`/utvidet` gir solinnstrålingen sammen med takgeometrien. Uten `/utvidet` på slutten får du bare takgeometrien.

- **Bygningsnummer** er bygningsnummeret fra matrikkelen, bare sifre.
- **Punkt** er lengdegrad (`x`) og breddegrad (`y`) i WGS84, for eksempel `x=10.383&y=63.451`. Svaret er **den ene takflaten som ligger nærmest punktet**, ikke alle takflatene på bygget. Ligger punktet utenfor et bygg, kan det være takflaten på nabobygget. Bruk `ByggId` i svaret til å hente hele taket med bygningsnummeret.
- **Adresse-ID** er ID-en til en adresse i Norkarts adressesøk, 20 tegn. Adressesøk er ikke med i Takgeometri API.
- **Matrikkel-ID** er 20 sifre: kommunenummer (4), gårdsnummer (5), bruksnummer (4), festenummer (4) og seksjonsnummer (3), fylt ut med nuller foran. 3005-15/200 skrives `30050001502000000000`. Med `includeSeksjoner=true` får du takflatene for alle seksjonene på eiendommen.

### Valgfrie parametere

Gjelder bygningsnummer, adresse-ID og matrikkel-ID:

| Parameter | Standard | Gir |
| --- | --- | --- |
| `includeTakfotHoyde` | `false` | Feltet `TakfotHoyde`: høyden fra bakken til takfoten, i meter. |
| `includeHeightOverGround` | `false` | Feltet `GeometriBakkehoyde`: geometrien med høyde over bakken i stedet for over havet. |

Begge krever et oppslag i terrengmodellen per takflate, så ta dem bare med når du trenger dem.

## API-nøkkel

Send nøkkelen i headeren `X-WAAPI-TOKEN`:

```bash
curl -s -H "X-WAAPI-TOKEN: $NORKART_TAKGEOMETRI_API_KEY" \
  "https://kartdata.api.norkart.no/takgeometri/takflater/punkt/utvidet?x=10.383&y=63.451"
```

Kommandoen skal skrive ut en liste med én takflate.

- **Kall API-et fra serveren.** En nøkkel i nettleseren kan alle besøkende se og bruke, og hvert kall trekkes fra saldoen deres. Har appen ingen server, bruk en API-rute eller en serverfunksjon (for eksempel i Next.js, Netlify eller Vercel) som kaller Takgeometri og sender svaret videre.
- **Bruk headeren, ikke `api_key`.** Query-parameteren `api_key` virker også, men da står nøkkelen i URL-en, og den kan havne i logger.
- **Hold nøkkelen utenfor koden.** Les den fra en miljøvariabel på serveren, uten prefiks som sender den til nettleseren (ikke `VITE_` eller `NEXT_PUBLIC_`), og legg env-filen i `.gitignore`.

## Svar

Svaret er en liste med takflater. Finner API-et ingen takflater, er listen tom (status `200`).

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

Verdiene i eksempelet er bare for å vise formen, og svaret har flere felt enn dette. Alle feltene står i tabellen.

| Felt | Innhold |
| --- | --- |
| `TakflateId` | ID-en til takflaten. |
| `ByggId` | Bygningsnummeret til bygget takflaten hører til. |
| `ByggType` | Bygningstypen. |
| `Objekttype` | Typen takobjekt. Standard er `Takflate_Omriss`. |
| `Helning` | Takflatens helning, i grader. |
| `Retning` | Himmelretningen takflaten vender mot, i grader. |
| `Lengde`, `Bredde` | Takflatens lengde og bredde, i meter. |
| `Areal2D` | Arealet sett rett ovenfra, i m². |
| `Areal3D` | Det faktiske arealet av den skrå takflaten, i m². |
| `Geometri` | Omrisset av takflaten som et GeoJSON-polygon, **som tekst**. Koordinatene er lengdegrad og breddegrad i WGS84, og høyden over havet i meter. |
| `GeometriBakkehoyde` | Samme omriss, med høyde over bakken. Bare med `includeHeightOverGround=true`. |
| `TakfotHoyde` | Høyden fra bakken til takfoten, i meter. Bare med `includeTakfotHoyde=true`. |
| `Solinnstraaling` | Gjennomsnittlig solinnstråling per år, i kWh/m². Strømmen solcellepaneler gir, er typisk 16–22 % av dette. Bare med `/utvidet`. |
| `Januar` … `Desember` | Gjennomsnittlig solinnstråling per måned, i kWh/m². Bare med `/utvidet`. |
| `Time_maxprod` | Timen på døgnet med mest solinnstråling (0–24). Bare med `/utvidet`. |

`Geometri` er en tekst med GeoJSON i, ikke et GeoJSON-objekt. Bruk `JSON.parse` før du tegner den i et kart.

## Eksempel: Node.js

Eksempelet kjører på serveren, med `fetch` fra Node 18 eller nyere. Det henter takflaten nærmest et punkt, og deretter alle takflatene på bygget som GeoJSON som kan tegnes i et kart.

```javascript
const takflater = 'https://kartdata.api.norkart.no/takgeometri/takflater';

// API-nøkkelen fra env-filen på serveren. Den skal ikke til nettleseren.
const apiKey = process.env.NORKART_TAKGEOMETRI_API_KEY;

async function hent(url) {
  const svar = await fetch(url, {headers: {'X-WAAPI-TOKEN': apiKey}});
  if (!svar.ok) {
    // X-Correlation-ID finner kallet hos oss hvis du må kontakte oss om feilen.
    throw new Error(`Takgeometri svarte ${svar.status}, X-Correlation-ID ${svar.headers.get('X-Correlation-ID')}`);
  }
  return svar.json();
}

// Takflaten nærmest et punkt (lengdegrad og breddegrad i WGS84), eller undefined.
export async function takflateVedPunkt(lengdegrad, breddegrad) {
  const [takflate] = await hent(`${takflater}/punkt/utvidet?x=${lengdegrad}&y=${breddegrad}`);
  return takflate;
}

// Alle takflatene på et bygg, som en GeoJSON FeatureCollection.
export async function takForBygg(bygningsnummer) {
  const flater = await hent(`${takflater}/bygning/${encodeURIComponent(bygningsnummer)}/utvidet`);
  return {
    type: 'FeatureCollection',
    features: flater.map(({Geometri, GeometriBakkehoyde, ...egenskaper}) => ({
      type: 'Feature',
      // Geometri er GeoJSON som tekst.
      geometry: Geometri ? JSON.parse(Geometri) : null,
      properties: egenskaper,
    })),
  };
}

// Bruk: finn bygget i et punkt, og hent hele taket.
const flate = await takflateVedPunkt(10.383, 63.451);
if (flate) {
  const tak = await takForBygg(flate.ByggId);
  const areal = tak.features.reduce((sum, f) => sum + f.properties.Areal3D, 0);
  console.log(`Bygg ${flate.ByggId}: ${tak.features.length} takflater, ${areal.toFixed(1)} m² tak`);
}
```

Vil du vise taket i et kart i nettleseren, la nettleseren kalle din egen server, som kaller Takgeometri. Bakgrunnskartet kan komme fra [Bakgrunnskart vektor API](bakgrunnskart-vektor.md) eller [Flyfoto API](flyfoto.md).

## Verdt å vite

- **Hvert kall trekkes fra saldoen.** Et kall til Takgeometri koster mer enn en kartflis. Lagre svaret for et bygg i appen din i stedet for å hente det på nytt hver gang noen ser på det, og ikke kall API-et mens brukeren skriver eller drar i kartet. Vent til brukeren har valgt et bygg.
- **Ett kall per bygg.** Har du bygningsnummeret, slå opp med det direkte. Punktoppslaget gir bare én takflate, så det trengs et kall til for resten av taket.
- **Grensen for antall kall er lavere enn for kartene.** Får du `429`, vent litt og prøv igjen. Grensen gjelder per kunde, så alle brukerne av appen deler den.

## Feilsøking

| Status | Betyr | Tiltak |
| --- | --- | --- |
| `200` med tom liste | Ingen takflater for bygget, adressen eller eiendommen. | Sjekk nummeret. Ikke alle bygg har takflater. |
| `400` | Nummeret har feil format. | Bygningsnummer er bare sifre. Adresse-ID er 20 tegn. Matrikkel-ID er 20 sifre (se [Adresser](#adresser)). |
| `401` | Nøkkelen mangler eller er feil. | Send nøkkelen for Takgeometri i headeren `X-WAAPI-TOKEN`. |
| `404` | Adressen finnes ikke. | Sjekk stien. Den skal starte med `/takgeometri/takflater/`. |

Se også de [felles feilkodene](README.md#feilsøking).
