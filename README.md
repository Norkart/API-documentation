# Norkart API Documentation

Welcome to the Norkart API documentation. This repository contains developer documentation, examples, and tutorials for some of our public API offerings. For product listings, API keys, contact, and support, visit [Norkart Data and Analysis](https://www.norkart.no/dataoganalyse/).

## Available Documentation

### Code Examples and Tutorials
Explore our [code examples and tutorials](<code and tutorials/README.md>) to see practical implementations and learn how to use our APIs effectively.

### Kartdata (kartdata.api.norkart.no)
APIs bought self-service through [Kartdata](https://kartdata.norkart.no), all on one base URL, `https://kartdata.api.norkart.no`. Documentation in Norwegian:

* [Kartdata: overview, API key and troubleshooting](Kartdata/README.md)
* [Bakgrunnskart vektor API](Kartdata/bakgrunnskart-vektor.md)
* [Flyfoto API](Kartdata/flyfoto.md)
* [3D-kart API](Kartdata/3d-kart.md)
* [Example prompts for AI coding assistants](Kartdata/ki-prompter.md)

### API Documentation
We provide detailed documentation for the following APIs:

* [API Bakgrunnskart](<API Bakgrunnskart/README.md>)
* [API Vektor Bakgrunnskart](<API Vektor Bakgrunnskart/README.md>)
* [API Adresse- og eiendomssøk](<API Adresse- og eiendomssøk/README.md>)
* [API Eiendomsdata](<API Eiendomsdata/README.md>)
* [API Datavarehus](<API Datavarehus/README.md>)
* [API Takgeometri og solinstråling](<API Takgeometri og solinnstråling/README.md>)

## About Our APIs
Norkart's services are primarily RESTful APIs that support data exchange in JSON format.

### Map Services
We offer two types of map services:
- [Tile Map Services (TMS)](Articles/TMS/README.md)
- [Web Map Services (WMS)](Articles/WMS/README.md)

## Authentication / API Key
Authentication is consistent across all services. Kartdata uses the same `api_key` parameter, see [Kartdata](Kartdata/README.md#api-nøkkel). Include your API key as a URL parameter in your requests. For example:
```bash
https://fritekstsok.api.norkart.no/suggest/matrikkel/adresse?Query=Oslovei&api_key={{YOUR_API_KEY}}
```

## Live Demos
Check out our [Norkart API Demo](https://mango-flower-0fd4d4b03.azurestaticapps.net/) to see a minimalistic map application that uses API Bakgrunnskart, API Adresse- og eiendomssøk, and API Eiendomsdata.

## Request API Access
To request API access, visit [Norkart Data and Analysis](https://www.norkart.no/dataoganalyse/).