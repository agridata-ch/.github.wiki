**API Specification:** [Download AGIS API Specifiation](files/agis/agis_specification.zip "AGIS Specification")

← [Back to Data Products](./Data-Products)

---

### Nutztiere auf Betrieb

**Product ID:** `085e4b72-964d-4bd5-a3c9-224d8c5585af` · **Flow Code:** `UID_BASED_PRE_VALIDATION`

**Path Template:** `POST structure-data/1/structure`

**Request Body Template:**
```json
{
  "surveyYear": "{{year}}",
  "ids": { "uid": "{{uid}}" },
  "dataTypes": { "structureType": ["animalData"] },
  "dataRequestType": { "finalData": false }
}
```

**Required query parameters:** `uid`, `year`

---

### Nutztiere in Sömmerung

**Product ID:** `a795d0b0-f177-4bb4-8e41-1ed12d358c79` · **Flow Code:** `UID_BASED_PRE_VALIDATION`

**Path Template:** `POST structure-data/1/structure`

**Request Body Template:**
```json
{
  "surveyYear": "{{year}}",
  "ids": { "uid": "{{uid}}" },
  "dataTypes": { "structureType": ["animalSummeringData"] },
  "dataRequestType": { "finalData": false }
}
```

**Required query parameters:** `uid`, `year`

---

### Flächen Hauptkulturen

**Product ID:** `0a808700-d89e-4fa0-a2b8-8edb15f3addd` · **Flow Code:** `UID_BASED_PRE_VALIDATION`

**Path Template:** `POST structure-data/1/structure`

**Request Body Template:**
```json
{
  "surveyYear": "{{year}}",
  "ids": { "uid": "{{uid}}" },
  "dataTypes": { "structureType": ["generalSurfaceData"] },
  "dataRequestType": { "finalData": false }
}
```

**Required query parameters:** `uid`, `year`

---

### Flächen Hanglagen

**Product ID:** `ef4f42dd-eaa9-4af1-988c-86b47bd963fe` · **Flow Code:** `UID_BASED_PRE_VALIDATION`

**Path Template:** `POST structure-data/1/structure`

**Request Body Template:**
```json
{
  "surveyYear": "{{year}}",
  "ids": { "uid": "{{uid}}" },
  "dataTypes": { "structureType": ["slopeSurfaceData"] },
  "dataRequestType": { "finalData": false }
}
```

**Required query parameters:** `uid`, `year`

---

### Rebflächen Hanglagen

**Product ID:** `2375219c-5fe3-458f-bd07-d3c2c87e2539` · **Flow Code:** `UID_BASED_PRE_VALIDATION`

**Path Template:** `POST structure-data/1/structure`

**Request Body Template:**
```json
{
  "surveyYear": "{{year}}",
  "ids": { "uid": "{{uid}}" },
  "dataTypes": { "structureType": ["grapeSurfaceData"] },
  "dataRequestType": { "finalData": false }
}
```

**Required query parameters:** `uid`, `year`

---

### Biodiversitätsförderflächen

**Product ID:** `64e39df0-2e56-4204-9c44-a43e1e26a2e8` · **Flow Code:** `UID_BASED_PRE_VALIDATION`

**Path Template:** `POST structure-data/1/structure`

**Request Body Template:**
```json
{
  "surveyYear": "{{year}}",
  "ids": { "uid": "{{uid}}" },
  "dataTypes": { "structureType": ["biodiversitySurfaceData"] },
  "dataRequestType": { "finalData": false }
}
```

**Required query parameters:** `uid`, `year`

---

### Vernetzungsflächen

**Product ID:** `1dad9f91-30d8-45c9-8c82-ad72f4cb22e7` · **Flow Code:** `UID_BASED_PRE_VALIDATION`

**Path Template:** `POST structure-data/1/structure`

**Request Body Template:**
```json
{
  "surveyYear": "{{year}}",
  "ids": { "uid": "{{uid}}" },
  "dataTypes": { "structureType": ["networkSurfaceData"] },
  "dataRequestType": { "finalData": false }
}
```

**Required query parameters:** `uid`, `year`

---

### Person

**Product ID:** `c661ea48-106d-4d7a-a5d1-a9a6db48dd8c` · **Flow Code:** `UID_BASED_PRE_VALIDATION`

**Path Template:** `POST register-data/1/register`

**Request Body Template:**
```json
{ "personSearchParameters": { "uid": "{{uid}}" } }
```

**Required query parameters:** `uid`

---

### Betrieb

**Product ID:** `7911d98d-59eb-4cf4-be61-bfe77fe9117e` · **Flow Code:** `UID_BASED_PRE_VALIDATION`

**Path Template:** `POST register-data/1/register`

**Request Body Template:**
```json
{ "farmSearchParameters": { "uid": "{{uid}}" } }
```

**Required query parameters:** `uid`

---

### Anmeldungsdaten für die Direktzahlungsarten, den ÖLN und die Kontrollstellen

**Product ID:** `46f8a883-da7c-49b3-b986-10a24b1e09ef` · **Flow Code:** `UID_BASED_PRE_VALIDATION`

**Path Template:** `POST eco-etho-data/1/ecoetho`

**Request Body Template:**
```json
{
  "registrationYear": "{{year}}",
  "ids": { "uid": "{{uid}}" },
  "dataRequestType": { "finalData": false }
}
```

**Required query parameters:** `uid`, `year`
