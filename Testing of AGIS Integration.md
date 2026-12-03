← [Back to Testing](./Testing)

This page explains how to test your AGIS integration on the agridata.ch integration environment. On
this environment everything you need to retrieve data is already in place, so you can focus on calling the API
and processing the responses.

> ℹ️ The integration environment is reachable at `https://api.int.agridata.ch`.

## Your test setup on the integration environment

As part of onboarding, agridata.ch creates the data request
**Testdatenantrag AGIS** for your organization. It is active immediately and includes all AGIS data
products with the consents of all AGIS test producers listed below — you do not need to sign agreements
or collect consents first. You can retrieve data for every test producer right away.

AGIS data products are UID-based: the consent is given per producer UID, and you query the data with the
`uid` of the producer.

> ℹ️ This is specific to the integration environment. In production you submit your own data
> requests and collect producer consents yourself — see the
> [Guide for Data Consumers](./Guide-for-Data-Consumers).

## Test producers

The AGIS test environment contains seven producers (UIDs). The consent of each of them is already granted in
the test data request.

| UID            | Producer                                      | Farms (BUR)                                                       |
|----------------|-----------------------------------------------|------------------------------------------------------------------------------|
| `CHE101000001` | Erika Musterfrau                              | `A99910002`, `A99910003`, `A99910004`, `A99910005`       |
| `CHE102000001` | Jonas Testmann                                | `A99920004`, `A99920006`                                           |
| `CHE102000002` | Testpartner GmbH (Sofia und Jonas)            | `A99920005`                                                             |
| `CHE103000001` | Max Mustermann                                | `A99930004`                                                             |
| `CHE103000002` | Testfirma GmbH (c/o Max Mustermann)           | `A99930005`                                                             |
| `CHE103000003` | Laura Beispiel                                | `A99930006`                                                             |
| `CHE104000002` | Testbetrieb AG                                | `A99940003`, `A99940004`                                           |

## Which UID has which data

Not every test producer has data for every product. The *Person* and *Betrieb* data exist for all producers; the
other products only return data for the producers marked below. For a producer without data the request is
authorized (consent is granted), but AGIS has nothing to return.

| UID            | Anmeldungsdaten DZ/ÖLN/Kontrollstellen | Nutztiere auf Betrieb | Nutztiere in Sömmerung | Flächen Hauptkulturen | Flächen Hanglagen | Rebflächen Hanglagen | Biodiversitätsförderflächen | Vernetzungsflächen |
|----------------|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| `CHE101000001` | ✓ | ✓ | – | ✓ | ✓ | – | ✓ | ✓ |
| `CHE102000001` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `CHE102000002` | ✓ | ✓ | – | ✓ | ✓ | – | ✓ | ✓ |
| `CHE103000001` | ✓ | – | – | – | – | – | – | ✓ |
| `CHE103000002` | – | – | – | – | – | – | – | – |
| `CHE103000003` | ✓ | ✓ | – | ✓ | ✓ | – | ✓ | ✓ |
| `CHE104000002` | – | – | – | – | – | – | – | – |

The data are test values and similar across producers. They serve to
check that your integration handles the structure correctly, not to fully represent realistic farms.

Structural data are available for the survey year **2026**, the registration data for the year **2026**.

## Retrieving data

For testing, the primary endpoint is the agridata.ch data transfer endpoint. The product is identified by its
`productId`:

```
GET https://api.int.agridata.ch/api/data-transfer/v2/product/{productId}/data
```

**Authentication:** Pass your Agate-issued Bearer token (the technical account you received during onboarding)
in the `Authorization` header. The token must carry the `Agridata_Datenbezueger` role.

**Query parameters:** All parameters that are meant to go to AGIS must be passed as query parameters at
agridata.ch. For the general parameter and data-transfer-mode logic, see
[Guide for Data Consumers → Retrieve Data](./Guide-for-Data-Consumers#step-4-retrieve-data). The AGIS products
use these parameters:

- `uid` — the producer's UID (all products).
- `year` — the survey year (structural data products) or the registration year (*Anmeldungsdaten*). Use `2026`.

**Response:** The provider payload is returned unchanged. Every response carries an `AGRIDATA-REQUEST-ID`
header (keep it when contacting support).

## Data products

All products are listed with their description in the
[data catalog](https://agridata.ch/cms/data-catalog?system=5335d715-e95c-4777-a424-ab73f2ff5618).

## Examples

**1. Person** — Person data of Erika Musterfrau:

```
GET https://api.int.agridata.ch/api/data-transfer/v2/product/c661ea48-106d-4d7a-a5d1-a9a6db48dd8c/data?uid=CHE101000001
```

**2. Betrieb** — the two farms of Jonas Testmann (`A99920004` and `A99920006`):

```
GET https://api.int.agridata.ch/api/data-transfer/v2/product/7911d98d-59eb-4cf4-be61-bfe77fe9117e/data?uid=CHE102000001
```

**3. Flächen Hauptkulturen** — areas of Erika Musterfrau for survey year 2026:

```
GET https://api.int.agridata.ch/api/data-transfer/v2/product/0a808700-d89e-4fa0-a2b8-8edb15f3addd/data?uid=CHE101000001&year=2026
```

**4. Rebflächen Hanglagen** — only Jonas Testmann has grape areas:

```
GET https://api.int.agridata.ch/api/data-transfer/v2/product/2375219c-5fe3-458f-bd07-d3c2c87e2539/data?uid=CHE102000001&year=2026
```

**5. Nutztiere in Sömmerung** — only Jonas Testmann has summering livestock:

```
GET https://api.int.agridata.ch/api/data-transfer/v2/product/a795d0b0-f177-4bb4-8e41-1ed12d358c79/data?uid=CHE102000001&year=2026
```

**6. Anmeldungsdaten** — registration data of Laura Beispiel:

```
GET https://api.int.agridata.ch/api/data-transfer/v2/product/46f8a883-da7c-49b3-b986-10a24b1e09ef/data?uid=CHE103000003&year=2026
```

**7. Producer without data** — the request is authorized (consent granted), but AGIS has no
*Flächen Hauptkulturen* for Max Mustermann, so you get no area data back:

```
GET https://api.int.agridata.ch/api/data-transfer/v2/product/0a808700-d89e-4fa0-a2b8-8edb15f3addd/data?uid=CHE103000001&year=2026
```
