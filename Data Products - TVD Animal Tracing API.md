**API Specification:** See https://test-03-tvd-api-at.identitas.ch/swagger/index.html

← [Back to Data Products](./Data-Products)

---

### Tierhaltungsdaten

**Product ID:** `e08af9d2-99ec-41b3-a77c-d4457415944f` · **Flow Code:** `BUR_BASED_POST_VALIDATION`

**Path Template:**
```
GET v1.0/customer/shared-data/localunits/{{bur}}?dataPackage=TVD_FarmDataV1&recipientUid={{recipientUid}}
```

**Required query parameters:** `bur`, `recipientUid`

---

### Bewirtschafterdaten

**Product ID:** `b17ae68a-42a8-47fe-ba7b-ec7105c5c5c7` · **Flow Code:** `BUR_BASED_POST_VALIDATION`

**Path Template:**
```
GET v1.0/customer/shared-data/localunits/{{bur}}/legalunit?dataPackage=TVD_FarmManagerV1&recipientUid={{recipientUid}}
```

**Required query parameters:** `bur`, `recipientUid`

---

### Schafbestand

**Product ID:** `c6f18e45-95f8-47b3-9b11-9cbae351a9b2` · **Flow Code:** `BUR_BASED_POST_VALIDATION`

**Path Template:**
```
GET v1.0/animal/shared-data/sheep/livestock?dataPackage=TVD_SheepLivestockV1&localUnitNumber={{bur}}&dateFrom={{dateFrom}}&dateTo={{dateTo}}&recipientUid={{recipientUid}}
```

**Required query parameters:** `bur`, `dateFrom`, `dateTo`, `recipientUid`

---

### Rinderbestand

**Product ID:** `c4d3b0a3-b486-40b8-a324-5029034433cc` · **Flow Code:** `BUR_BASED_POST_VALIDATION`

**Path Template:**
```
GET v1.0/animal/shared-data/cattle/livestock?dataPackage=TVD_CattleLivestockV1&localUnitNumber={{bur}}&dateFrom={{dateFrom}}&dateTo={{dateTo}}&recipientUid={{recipientUid}}
```

**Required query parameters:** `bur`, `dateFrom`, `dateTo`, `recipientUid`

---

### Ziegenbestand

**Product ID:** `5aa2ee15-4f66-46ed-aaf2-55e6db55f960` · **Flow Code:** `BUR_BASED_POST_VALIDATION`

**Path Template:**
```
GET v1.0/animal/shared-data/goats/livestock?dataPackage=TVD_GoatLivestockV1&localUnitNumber={{bur}}&dateFrom={{dateFrom}}&dateTo={{dateTo}}&recipientUid={{recipientUid}}
```

**Required query parameters:** `bur`, `dateFrom`, `dateTo`, `recipientUid`

---

### Equiden Eigentumsliste

**Product ID:** `298b653c-b326-40d3-a3d1-97e2e9d9ca22` · **Flow Code:** `UID_BASED_POST_VALIDATION`

**Path Template:**
```
GET v1.0/equid/shared-data/legalunits/{{uid}}/ownership?dataPackage=TVD_EquidOwnershipListV1&recipientUid={{recipientUid}}
```

**Required query parameters:** `uid`, `recipientUid`

---

### Rinderdetail

**Product ID:** `6319423c-e4fc-4a47-be6e-43888f58f94f` · **Flow Code:** `UNBOUND_BUR_BASED_POST_VALIDATION`

**Path Template:**
```
GET v1.0/animal/shared-data/cattle/{{eartagNumber}}?dataPackage=TVD_CattleDetailV1&recipientUid={{recipientUid}}
```

**Required query parameters:** `eartagNumber`, `recipientUid`

---

### Schafdetail

**Product ID:** `7e4b1b3e-bcfb-4d94-923d-1277828de70b` · **Flow Code:** `UNBOUND_BUR_BASED_POST_VALIDATION`

**Path Template:**
```
GET v1.0/animal/shared-data/sheep/{{eartagNumber}}?dataPackage=TVD_SheepDetailV1&recipientUid={{recipientUid}}
```

**Required query parameters:** `eartagNumber`, `recipientUid`

---

### Ziegendetail

**Product ID:** `5da9e6e0-4c17-4683-af89-b49206472ae7` · **Flow Code:** `UNBOUND_BUR_BASED_POST_VALIDATION`

**Path Template:**
```
GET v1.0/animal/shared-data/goats/{{eartagNumber}}?dataPackage=TVD_GoatDetailV1&recipientUid={{recipientUid}}
```

**Required query parameters:** `eartagNumber`, `recipientUid`

---

### Equidendetail

**Product ID:** `593913ac-0294-431b-adf3-5227ff8fddff` · **Flow Code:** `UNBOUND_UID_BASED_POST_VALIDATION`

**Path Template:**
```
GET v1.0/equid/shared-data/equids/{{ueln}}?dataPackage=TVD_EquidDetailV1&recipientUid={{recipientUid}}
```

**Required query parameters:** `ueln`, `recipientUid`

---

### Equidendetail Zucht

**Product ID:** `3e0bfd53-94c7-4a73-8d71-0f2c64313c3f` · **Flow Code:** `UNBOUND_UID_BASED_POST_VALIDATION`

**Path Template:**
```
GET v1.0/equid/shared-data/equids/{{ueln}}?dataPackage=TVD_EquidDetailBreedingV1&recipientUid={{recipientUid}}
```

**Required query parameters:** `ueln`, `recipientUid`
