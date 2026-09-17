**API Specification:** See https://test-03-zo-api.identitas.ch/swagger/index.html

← [Back to Data Products](./Data-Products)

---

### Tierhaltungsdaten

**Product ID:** `59115547-cfd5-428a-9863-6cd1b2200013` · **Flow Code:** `BUR_BASED_POST_VALIDATION`

**Path Template:**
```
GET api-zo/v1.0/shared-data/localunits/{{bur}}?dataPackage=ZOAPI_FarmDataV1&recipientUid={{recipientUid}}
```

**Required query parameters:** `bur`, `recipientUid`

---

### Bewirtschafterdaten

**Product ID:** `ec5b9f05-0b8d-4833-9447-d7338fe1dc78` · **Flow Code:** `BUR_BASED_POST_VALIDATION`

**Path Template:**
```
GET api-zo/v1.0/shared-data/localunits/{{bur}}/legalunit?dataPackage=ZOAPI_FarmManagerV1&recipientUid={{recipientUid}}
```

**Required query parameters:** `bur`, `recipientUid`

---

### Rinderbestand Zucht

**Product ID:** `d10b898f-9796-4993-9654-8f092b97989d` · **Flow Code:** `BUR_BASED_POST_VALIDATION`

**Path Template:**
```
GET api-zo/v1.0/shared-data/cattle/livestock?dataPackage=ZOAPI_CattleLivestockV1&localUnitNumber={{bur}}&recipientUid={{recipientUid}}
```

**Required query parameters:** `bur`, `recipientUid`

---

### Schafbestand Zucht

**Product ID:** `e6128e10-5d2b-4096-8356-b6523cb30e92` · **Flow Code:** `BUR_BASED_POST_VALIDATION`

**Path Template:**
```
GET api-zo/v1.0/shared-data/sheep/livestock?dataPackage=ZOAPI_SheepLivestockV1&localUnitNumber={{bur}}&recipientUid={{recipientUid}}
```

**Required query parameters:** `bur`, `recipientUid`

---

### Ziegenbestand Zucht

**Product ID:** `d156f252-c8c0-49de-8541-149c35aada6c` · **Flow Code:** `BUR_BASED_POST_VALIDATION`

**Path Template:**
```
GET api-zo/v1.0/shared-data/goat/livestock?dataPackage=ZOAPI_GoatLivestockV1&localUnitNumber={{bur}}&recipientUid={{recipientUid}}
```

**Required query parameters:** `bur`, `recipientUid`

---

### Rinderdetail Zucht

**Product ID:** `0b42afb7-3683-4065-9cb3-396995a5be97` · **Flow Code:** `UNBOUND_BUR_BASED_POST_VALIDATION`

**Path Template:**
```
GET api-zo/v1.0/shared-data/cattle/{{eartagNumber}}?dataPackage=ZOAPI_CattleDetailV1&recipientUid={{recipientUid}}
```

**Required query parameters:** `eartagNumber`, `recipientUid`

---

### Schafdetail Zucht

**Product ID:** `b0a4ff29-cac4-4413-b8fb-7ff61f4ff2ac` · **Flow Code:** `UNBOUND_BUR_BASED_POST_VALIDATION`

**Path Template:**
```
GET api-zo/v1.0/shared-data/sheep/{{eartagNumber}}?dataPackage=ZOAPI_SheepDetailV1&recipientUid={{recipientUid}}
```

**Required query parameters:** `eartagNumber`, `recipientUid`

---

### Ziegendetail Zucht

**Product ID:** `54decb00-cecd-4c64-b368-8ab999130ac4` · **Flow Code:** `UNBOUND_BUR_BASED_POST_VALIDATION`

**Path Template:**
```
GET api-zo/v1.0/shared-data/goat/{{eartagNumber}}?dataPackage=ZOAPI_GoatDetailV1&recipientUid={{recipientUid}}
```

**Required query parameters:** `eartagNumber`, `recipientUid`

---

### Rinderbewegungsdaten Zucht

**Product ID:** `2f28d2ec-8797-46fd-8149-9c70ac5f2ebe` · **Flow Code:** `UNBOUND_BUR_BASED_POST_VALIDATION`

**Path Template:**
```
GET api-zo/v1.0/shared-data/cattle?dateTimeFrom={{dateTimeFrom}}&dateTimeTo={{dateTimeTo}}&dataPackage=ZOAPI_CattleDeltaV1&recipientUid={{recipientUid}}
```

**Required query parameters:** `dateTimeFrom`, `dateTimeTo`, `recipientUid`

---

### Schafbewegungsdaten Zucht

**Product ID:** `720aa209-7aa8-4faf-8b1a-013a041084f2` · **Flow Code:** `UNBOUND_BUR_BASED_POST_VALIDATION`

**Path Template:**
```
GET api-zo/v1.0/shared-data/sheep?dateTimeFrom={{dateTimeFrom}}&dateTimeTo={{dateTimeTo}}&dataPackage=ZOAPI_SheepDeltaV1&recipientUid={{recipientUid}}
```

**Required query parameters:** `dateTimeFrom`, `dateTimeTo`, `recipientUid`

---

### Ziegenbewegungsdaten Zucht

**Product ID:** `88dcf0f9-8502-4596-b035-45c5d548d262` · **Flow Code:** `UNBOUND_BUR_BASED_POST_VALIDATION`

**Path Template:**
```
GET api-zo/v1.0/shared-data/goat?dateTimeFrom={{dateTimeFrom}}&dateTimeTo={{dateTimeTo}}&dataPackage=ZOAPI_GoatDeltaV1&recipientUid={{recipientUid}}
```

**Required query parameters:** `dateTimeFrom`, `dateTimeTo`, `recipientUid`

### Rinderschlachtdaten Zucht

> ℹ️ **Public-law data product.** No producer consent is required, but a data request is — and its `dataRequestId` must always be passed as a query parameter. See [Public-law data products](./Data-Products#public-law-data-products).

**Product ID:** `4176737b-95b3-40b0-a73b-d03c45ebd632` · **Flow Code:** `UNBOUND_BUR_BASED_POST_VALIDATION`

**Path Template:**
```
GET api-zo/v1.0/shared-data/cattle/slaughter?dateTimeFrom={{dateTimeFrom}}&dateTimeTo={{dateTimeTo}}&dataPackage=ZOAPI_CattleSlaughterV1&recipientUid={{recipientUid}}
```

**Required query parameters:** `dataRequestId`, `dateTimeFrom`, `dateTimeTo`, `recipientUid`

---

### Rinderdetail öffentlich

> ℹ️ **Public-law data product.** No producer consent is required, but a data request is — and its `dataRequestId` must always be passed as a query parameter. See [Public-law data products](./Data-Products#public-law-data-products).

**Product ID:** `481372c6-d4f9-4a67-9a53-8d25c3cfcbe5` · **Flow Code:** `UNBOUND_BUR_BASED_POST_VALIDATION`

**Path Template:**
```
GET api-zo/v1.0/public-data/cattle/{{eartagNumber}}?dataPackage=ZOAPI_Public_CattleDetailV1&recipientUid={{recipientUid}}
```

**Required query parameters:** `dataRequestId`, `eartagNumber`, `recipientUid`

---

### Ziegendetail öffentlich

> ℹ️ **Public-law data product.** No producer consent is required, but a data request is — and its `dataRequestId` must always be passed as a query parameter. See [Public-law data products](./Data-Products#public-law-data-products).

**Product ID:** `a28b7cde-1d56-43a9-802c-aad6adbfdca3` · **Flow Code:** `UNBOUND_BUR_BASED_POST_VALIDATION`

**Path Template:**
```
GET api-zo/v1.0/public-data/goat/{{eartagNumber}}?dataPackage=ZOAPI_Public_GoatDetailV1&recipientUid={{recipientUid}}
```

**Required query parameters:** `dataRequestId`, `eartagNumber`, `recipientUid`

---

### Schafdetail öffentlich

> ℹ️ **Public-law data product.** No producer consent is required, but a data request is — and its `dataRequestId` must always be passed as a query parameter. See [Public-law data products](./Data-Products#public-law-data-products).

**Product ID:** `9c9d82e8-90f2-42ba-b388-ff5a3171ddd3` · **Flow Code:** `UNBOUND_BUR_BASED_POST_VALIDATION`

**Path Template:**
```
GET api-zo/v1.0/public-data/sheep/{{eartagNumber}}?dataPackage=ZOAPI_Public_SheepDetailV1&recipientUid={{recipientUid}}
```

**Required query parameters:** `dataRequestId`, `eartagNumber`, `recipientUid`

---

