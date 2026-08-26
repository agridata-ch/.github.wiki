As a data provider, you publish versioned data products behind your own API. agridata.ch acts as a broker and
authorization layer between data consumers and your services.

- agridata.ch verifies data requests and producer consents before any consumer receives data.
- agridata.ch does not store, wrap, filter, or transform your payloads. Payloads are forwarded as-is.

---

## Prerequisites & Onboarding

> ℹ️ If your organization is interested in an onboarding to agridata.ch, please
> contact us via the [contact form](https://www.agridata.ch/cms/contact).

Before your first product is available through agridata.ch:

1. **Agate account:** Agate is the identity provider used by all agridata.ch participants. Register your organization and service in Agate.
2. **Technical service account:** agridata.ch creates a dedicated client for each data provider. Providers must 
configure their API to trust requests from this client. The integration is done in collaboration with agridata.ch.
3. **Product registration:** Work with the agridata.ch team to register your data products (see [Product Registration](#product-registration) below).

---

## Data Transfer Modes

Each data product must be configured with exactly one **data transfer mode**. The mode determines:

- what query parameters consumers must supply,
- when and how agridata.ch enforces authorization, and
- what your API must implement.

There are currently five available data transfer modes, with two more planned:

| Mode                               | Status    | Consumer must supply | Authorization strategy                                       |
|------------------------------------|-----------|----------------------|--------------------------------------------------------------|
| `UID_BASED_PRE_VALIDATION`         | Available | `uid`                | Consent always verified before your API is called            |
| `UID_BASED_POST_VALIDATION`        | Available | `uid`                | Consent verified before or after, depending on token         |
| `BUR_BASED_PRE_VALIDATION`         | Planned   | `bur`                | Consent always verified before your API is called            |
| `BUR_BASED_POST_VALIDATION`        | Available | `bur`                | Consent verified before or after, depending on token         |
| `UID_AND_BUR_BASED_PRE_VALIDATION` | Planned   | `uid` and `bur`      | Consent always verified before your API is called            |
| `UNBOUND_UID_BASED_POST_VALIDATION` | Available | _(none required)_    | Your API declares producer UIDs; consent verified on return path |
| `UNBOUND_BUR_BASED_POST_VALIDATION` | Available | _(none required)_    | Your API declares producer BURs; consent verified on return path |

### Date Parameters for Historical Queries

The modes `BUR_BASED_POST_VALIDATION`, `BUR_BASED_PRE_VALIDATION`, and `UNBOUND_BUR_BASED_POST_VALIDATION`
support the following optional consumer parameters to control the validation window:

- `date` — shorthand for a point-in-time query (ISO 8601, e.g. `2024-01-15`); sets both the start and end of
  the validation window to this date. Takes precedence over `dateFrom` and `dateTo` if all are supplied.
- `dateFrom` — start of the validation window (ISO 8601 date); defaults to today if not supplied.
- `dateTo` — end of the validation window (ISO 8601 date); defaults to today if not supplied.
- `dateTimeFrom` — start of the validation window as an ISO 8601 date-time (e.g. `2024-01-15T14:30:00`); only the
  date portion is used for the window. Combined with `dateFrom`, the earliest of the two is taken.
- `dateTimeTo` — end of the validation window as an ISO 8601 date-time; only the date portion is used. Combined
  with `dateTo`, the latest of the two is taken.

If none of the date parameters are supplied, agridata.ch validates consent as of today.

For BUR-based modes, agridata.ch checks that valid consent exists from every operator who was responsible for
the BUR throughout the validation window. If consent from any responsible operator is missing, the BUR is
treated as not permitted and the consumer receives HTTP 403.

---

### `UID_BASED_PRE_VALIDATION`

**When to choose this mode:** Your product returns data for a single producer identified by UID, and you rely on agridata.ch to confirm that the consumer is authorized before your API is called.

**How it works:**

1. The consumer sends a request including the producer's UID.
2. agridata.ch resolves the consumer's UID from their Agate token (required — the request is rejected if absent).
3. agridata.ch verifies that the consumer has an active data request for the product and that the producer has granted consent.
4. Only if all checks pass does agridata.ch forward the request to your API.

```mermaid
sequenceDiagram
autonumber
participant C as Consumer
participant A as agridata.ch
participant P as Your API

C->>A: GET /api/data-transfer/v2/product/{productId}/data?uid=...
A->>A: Resolve consumer UID from token (required)
A->>A: Verify data request and consent for uid

alt Not authorized
  A->>C: HTTP 403 Forbidden
else Authorized
  A->>P: Forward request
  P->>A: Response
  A->>C: Response
end
```

**Headers your API receives from agridata.ch:**

| Header                             | Always present | Description                   |
|------------------------------------|----------------|-------------------------------|
| `AGRIDATA-CONSUMER-UID`            | ✓              | The consumer's company UID    |
| `AGRIDATA-CONSUMER-AGATE-LOGIN-ID` | ✓              | The consumer's Agate login ID |

**Headers your API must return:** None. Your response is forwarded to the consumer as-is.

---

### `UID_BASED_POST_VALIDATION`

**When to choose this mode:** Your product returns data for a single producer identified by UID, and you manage your own organizational directory where Agate users are linked to company UIDs. Because the UID is stored in your system — not in Agate — it does not appear in the consumer's Agate token. Your API receives the Agate login ID, looks up the UID in your directory, and returns it to agridata.ch so that consent can be verified.

> If the consumer's Agate token happens to contain a UID (e.g. because Agate does carry it for some users), agridata.ch will verify consent before calling your API, and your API does not need to return the `AGRIDATA-CONSUMER-UID` header.

**How it works:**

*When the consumer UID is present in the Agate token:*

1. agridata.ch verifies the data request and producer consent upfront.
2. agridata.ch forwards the request to your API with the consumer UID already known.
3. No special response headers needed.

*When the consumer UID is absent from the Agate token:*

1. agridata.ch forwards the request to your API immediately (without upfront consent check).
2. Your API resolves the consumer UID from `AGRIDATA-CONSUMER-AGATE-LOGIN-ID` using your own directory.
3. Your API returns the resolved UID in the `AGRIDATA-CONSUMER-UID` response header.
4. agridata.ch reads that header and verifies the data request and producer consent.
5. If consent is missing, the response is blocked before it reaches the consumer.

```mermaid
sequenceDiagram
autonumber
participant C as Consumer
participant A as agridata.ch
participant P as Your API

C->>A: GET /api/data-transfer/v2/product/{productId}/data?uid=...

alt Consumer UID present in token
  A->>A: Verify data request and consent
  alt Not authorized
    A->>C: HTTP 403 Forbidden
  else Authorized
    A->>P: Forward request (AGRIDATA-CONSUMER-UID included)
    P->>A: Response
    A->>C: Response
  end
else Consumer UID absent from token
  A->>P: Forward request (AGRIDATA-CONSUMER-UID absent)
  P->>P: Look up consumer UID via AGRIDATA-CONSUMER-AGATE-LOGIN-ID
  P->>A: Response (includes AGRIDATA-CONSUMER-UID header)
  A->>A: Verify data request and consent
  alt Not authorized
    A->>C: HTTP 403 Forbidden
  else Authorized
    A->>C: Response
  end
end
```

**Headers your API receives from agridata.ch:**

| Header                             | Always present           | Description                   |
|------------------------------------|--------------------------|-------------------------------|
| `AGRIDATA-CONSUMER-UID`            | Only if known from token | The consumer's company UID    |
| `AGRIDATA-CONSUMER-AGATE-LOGIN-ID` | ✓                        | The consumer's Agate login ID |

**Headers your API must return:**

| Header                  | When required                                                   | Format | Description                                                                          |
|-------------------------|-----------------------------------------------------------------|--------|--------------------------------------------------------------------------------------|
| `AGRIDATA-CONSUMER-UID` | When `AGRIDATA-CONSUMER-UID` was absent in the incoming request | Plain string | The consumer's company UID, resolved via your own directory using the Agate login ID. See [Header Format Reference](#header-format-reference). |

---

### `BUR_BASED_PRE_VALIDATION` _(planned)_

> ⚠️ This mode is not yet available. The description below reflects the intended behaviour.

**When to choose this mode:** Your product returns data for a producer's farm or business unit identified by BUR, and you want agridata.ch to fully verify authorization before your API is called — without requiring your API to resolve the consumer UID.

This mode is the BUR-equivalent of `UID_BASED_PRE_VALIDATION`. All consent checks, including consent validity
from every operator responsible for the BUR throughout the validation window, are performed upfront.

**Consumer query parameters for this mode:**

- `bur` (required) — the producer's BUR
- `date`, `dateFrom`, `dateTo` (optional) — see
  [Date Parameters for Historical Queries](#date-parameters-for-historical-queries) above.
- additional product-specific parameters

**How it works:**

1. The consumer sends a request including the producer's BUR.
2. agridata.ch resolves the consumer's UID from their Agate token (required).
3. agridata.ch verifies the data request and that valid consent exists from every operator responsible for
   the BUR throughout the validation window.
4. Only if all checks pass does agridata.ch forward the request to your API.

```mermaid
sequenceDiagram
autonumber
participant C as Consumer
participant A as agridata.ch
participant P as Your API

C->>A: GET /api/data-transfer/v2/product/{productId}/data?bur=...&date=...
A->>A: Resolve consumer UID from token (required)
A->>A: Verify data request and consent for bur<br/>(checks UID-BUR relation at requested date)

alt Not authorized
  A->>C: HTTP 403 Forbidden
else Authorized
  A->>P: Forward request
  P->>A: Response
  A->>C: Response
end
```

**Headers your API receives from agridata.ch:**

| Header                             | Always present | Description                   |
|------------------------------------|----------------|-------------------------------|
| `AGRIDATA-CONSUMER-UID`            | ✓              | The consumer's company UID    |
| `AGRIDATA-CONSUMER-AGATE-LOGIN-ID` | ✓              | The consumer's Agate login ID |

**Headers your API must return:** None. Your response is forwarded to the consumer as-is.

---

### `BUR_BASED_POST_VALIDATION`

**When to choose this mode:** Your product returns data for a producer's farm or business unit identified by BUR. The same logic applies for consumer UID resolution as in `UID_BASED_POST_VALIDATION`.

In addition to consent validity, agridata.ch checks that valid consent exists from every operator responsible
for the BUR throughout the validation window.

**Consumer query parameters for this mode:**

- `bur` (required) — the producer's BUR
- `date`, `dateFrom`, `dateTo` (optional) — see
  [Date Parameters for Historical Queries](#date-parameters-for-historical-queries) above.
- additional product-specific parameters

**How it works:** Same two-path structure as `UID_BASED_POST_VALIDATION`, but using `bur` instead of `uid`.
When verifying consent, agridata.ch additionally checks that the UID–BUR relationship was valid throughout the
entire validation window.

```mermaid
sequenceDiagram
autonumber
participant C as Consumer
participant A as agridata.ch
participant P as Your API

C->>A: GET /api/data-transfer/v2/product/{productId}/data?bur=...&date=...

alt Consumer UID present in token
  A->>A: Verify data request and consent<br/>(checks UID-BUR relation at requested date)
  alt Not authorized
    A->>C: HTTP 403 Forbidden
  else Authorized
    A->>P: Forward request (AGRIDATA-CONSUMER-UID included)
    P->>A: Response
    A->>C: Response
  end
else Consumer UID absent from token
  A->>P: Forward request (AGRIDATA-CONSUMER-UID absent)
  P->>P: Look up consumer UID via AGRIDATA-CONSUMER-AGATE-LOGIN-ID
  P->>A: Response (includes AGRIDATA-CONSUMER-UID header)
  A->>A: Verify data request and consent<br/>(checks UID-BUR relation at requested date)
  alt Not authorized
    A->>C: HTTP 403 Forbidden
  else Authorized
    A->>C: Response
  end
end
```

**Headers your API receives from agridata.ch:**

| Header                             | Always present           | Description                   |
|------------------------------------|--------------------------|-------------------------------|
| `AGRIDATA-CONSUMER-UID`            | Only if known from token | The consumer's company UID    |
| `AGRIDATA-CONSUMER-AGATE-LOGIN-ID` | ✓                        | The consumer's Agate login ID |

**Headers your API must return:**

| Header                  | When required                                                   | Format | Description                                                                          |
|-------------------------|-----------------------------------------------------------------|--------|--------------------------------------------------------------------------------------|
| `AGRIDATA-CONSUMER-UID` | When `AGRIDATA-CONSUMER-UID` was absent in the incoming request | Plain string | The consumer's company UID, resolved via your own directory using the Agate login ID. See [Header Format Reference](#header-format-reference). |

---

### `UID_AND_BUR_BASED_PRE_VALIDATION` _(planned)_

> ⚠️ This mode is not yet available. The description below reflects the intended behaviour.

**When to choose this mode:** Your product requires both a producer UID and a BUR in every request — for example, when you need to verify that the consumer is requesting data for a BUR that is associated with the given UID. All authorization is verified by agridata.ch before your API is called.

**Consumer query parameters for this mode:**

- `uid` (required) — the producer's company UID
- `bur` (required) — the producer's BUR
- additional product-specific parameters

**How it works:**

1. The consumer sends a request including both the producer's UID and BUR.
2. agridata.ch resolves the consumer's UID from their Agate token (required).
3. agridata.ch verifies the data request and that the producer has granted consent, checking both the UID and the BUR.
4. Only if all checks pass does agridata.ch forward the request to your API.

```mermaid
sequenceDiagram
autonumber
participant C as Consumer
participant A as agridata.ch
participant P as Your API

C->>A: GET /api/data-transfer/v2/product/{productId}/data?uid=...&bur=...
A->>A: Resolve consumer UID from token (required)
A->>A: Verify data request and consent for uid and bur

alt Not authorized
  A->>C: HTTP 403 Forbidden
else Authorized
  A->>P: Forward request
  P->>A: Response
  A->>C: Response
end
```

**Headers your API receives from agridata.ch:**

| Header                             | Always present | Description                   |
|------------------------------------|----------------|-------------------------------|
| `AGRIDATA-CONSUMER-UID`            | ✓              | The consumer's company UID    |
| `AGRIDATA-CONSUMER-AGATE-LOGIN-ID` | ✓              | The consumer's Agate login ID |

**Headers your API must return:** None. Your response is forwarded to the consumer as-is.

---

### `UNBOUND_UID_BASED_POST_VALIDATION`

**When to choose this mode:** Your product returns data for multiple producers in a single response, and neither the consumer nor agridata.ch knows the producer identifiers upfront. Producers are identified by **UID**. Your API determines which producers are included in the response, and declares their UIDs in the `AGRIDATA-RESPONSE-PRODUCER-UIDS` response header. agridata.ch then verifies consent for every declared UID before passing the response to the consumer.

> If any declared producer lacks valid consent, the **entire response is blocked**. It is your responsibility to ensure that the UID list in the response header exactly matches the producers in the payload.

**Consumer query parameters for this mode:**

- additional product-specific parameters
- no `uid` or `bur` parameter

**How it works:**

1. If the consumer's UID is in the Agate token: agridata.ch verifies the data request before calling your API.
2. agridata.ch forwards the request to your API.
3. Your API returns the response, declaring all included producer UIDs in the `AGRIDATA-RESPONSE-PRODUCER-UIDS` response header.
4. If the consumer's UID was absent from the token: agridata.ch reads `AGRIDATA-CONSUMER-UID` from your response and verifies the data request.
5. agridata.ch verifies that consent is granted for all declared producer UIDs.
6. If all producers are authorized, the response is forwarded to the consumer.

```mermaid
sequenceDiagram
autonumber
participant C as Consumer
participant A as agridata.ch
participant P as Your API

C->>A: GET /api/data-transfer/v2/product/{productId}/data

opt Consumer UID in token
  A->>A: Verify data request
end

A->>P: Forward request
P->>A: Response
Note over P,A: AGRIDATA-RESPONSE-PRODUCER-UIDS header required<br/>(+ AGRIDATA-CONSUMER-UID if consumer UID was absent)

opt Consumer UID absent from token
  A->>A: Read AGRIDATA-CONSUMER-UID, verify data request
end

A->>A: Verify consent for all declared producer UIDs

alt Any producer not authorized
  A->>C: HTTP 403 Forbidden
else All authorized
  A->>C: Response
end
```

**Headers your API receives from agridata.ch:**

| Header                             | Always present           | Description                   |
|------------------------------------|--------------------------|-------------------------------|
| `AGRIDATA-CONSUMER-UID`            | Only if known from token | The consumer's company UID    |
| `AGRIDATA-CONSUMER-AGATE-LOGIN-ID` | ✓                        | The consumer's Agate login ID |

**Headers your API must return:**

| Header                            | When required                                                   | Format                | Description                                                                                 |
|-----------------------------------|-----------------------------------------------------------------|-----------------------|---------------------------------------------------------------------------------------------|
| `AGRIDATA-RESPONSE-PRODUCER-UIDS` | Always (may be empty)                                           | CSV string            | All producer UIDs whose data is in the response. Example: `CHE123456789,CHE987654321`. See [Header Format Reference](#header-format-reference). |
| `AGRIDATA-CONSUMER-UID`           | When `AGRIDATA-CONSUMER-UID` was absent in the incoming request | Plain string          | The consumer's company UID, resolved via your own directory. See [Header Format Reference](#header-format-reference).                           |

> The `AGRIDATA-RESPONSE-PRODUCER-UIDS` header must be present (it may be empty). If it is absent, agridata.ch treats the response as invalid.

---

### `UNBOUND_BUR_BASED_POST_VALIDATION`

**When to choose this mode:** Your product returns data for multiple producers in a single response, and neither the consumer nor agridata.ch knows the producer identifiers upfront. Producers are identified by **BUR**. Your API determines which producers are included in the response, and declares their BURs in the `AGRIDATA-RESPONSE-PRODUCER-BURS` response header. agridata.ch then verifies consent for every declared BUR before passing the response to the consumer.

> If any declared producer lacks valid consent, the **entire response is blocked**. It is your responsibility to ensure that the BUR list in the response header exactly matches the producers in the payload.

**Consumer query parameters for this mode:**

- `date`, `dateFrom`, `dateTo` (optional) — see
  [Date Parameters for Historical Queries](#date-parameters-for-historical-queries) above.
- additional product-specific parameters
- no `uid` or `bur` parameter

**How it works:**

1. If the consumer's UID is in the Agate token: agridata.ch verifies the data request before calling your API.
2. agridata.ch forwards the request to your API.
3. Your API returns the response, declaring all included producer BURs in the `AGRIDATA-RESPONSE-PRODUCER-BURS` response header.
4. If the consumer's UID was absent from the token: agridata.ch reads `AGRIDATA-CONSUMER-UID` from your response and verifies the data request.
5. agridata.ch verifies that consent was valid throughout the entire validation window for all declared producer BURs.
6. If all producers are authorized, the response is forwarded to the consumer.

```mermaid
sequenceDiagram
autonumber
participant C as Consumer
participant A as agridata.ch
participant P as Your API

C->>A: GET /api/data-transfer/v2/product/{productId}/data

opt Consumer UID in token
  A->>A: Verify data request
end

A->>P: Forward request
P->>A: Response
Note over P,A: AGRIDATA-RESPONSE-PRODUCER-BURS header required<br/>(+ AGRIDATA-CONSUMER-UID if consumer UID was absent)

opt Consumer UID absent from token
  A->>A: Read AGRIDATA-CONSUMER-UID, verify data request
end

A->>A: Verify consent for all declared producer BURs

alt Any producer not authorized
  A->>C: HTTP 403 Forbidden
else All authorized
  A->>C: Response
end
```

**Headers your API receives from agridata.ch:**

| Header                             | Always present           | Description                   |
|------------------------------------|--------------------------|-------------------------------|
| `AGRIDATA-CONSUMER-UID`            | Only if known from token | The consumer's company UID    |
| `AGRIDATA-CONSUMER-AGATE-LOGIN-ID` | ✓                        | The consumer's Agate login ID |

**Headers your API must return:**

| Header                            | When required                                                   | Format                | Description                                                                                 |
|-----------------------------------|-----------------------------------------------------------------|-----------------------|---------------------------------------------------------------------------------------------|
| `AGRIDATA-RESPONSE-PRODUCER-BURS` | Always (may be empty)                                           | CSV string            | All producer BURs whose data is in the response. Example: `123456,789012`. See [Header Format Reference](#header-format-reference).             |
| `AGRIDATA-CONSUMER-UID`           | When `AGRIDATA-CONSUMER-UID` was absent in the incoming request | Plain string          | The consumer's company UID, resolved via your own directory. See [Header Format Reference](#header-format-reference).                           |

> The `AGRIDATA-RESPONSE-PRODUCER-BURS` header must be present (it may be empty). If it is absent, agridata.ch treats the response as invalid.

---

## Historical Queries and Temporal Consent Validation

agridata.ch performs temporal consent validation only when it recognizes the standard date parameters
(`date`, `dateFrom`, `dateTo`, `dateTimeFrom`, `dateTimeTo`). If you define your own date parameters (for example `from` and `to`),
agridata.ch treats them as opaque product-specific parameters — it forwards them to your API unchanged, but
**does not perform any temporal consent check**. In that case, agridata.ch validates consent as of today only,
regardless of the historical period the consumer is querying.

**Recommendation:** If your product returns historical data for BURs, always use the standard date parameters.
This is the only way to ensure agridata.ch validates consent for the correct time period.

---

## Product Registration

Product registration is currently done in collaboration with the agridata.ch team. Contact us via the
[contact form](https://www.agridata.ch/cms/contact) to start the registration process.

> A self-service registration via the agridata.ch web application is planned for the future.

To register a product, you need to provide the following information:

### 1. Product description

Describe your product for two different target groups:

- **For data producers (plain language):** A non-technical explanation of what data the product contains. Producers need this to make an informed consent decision.
- **For developers (technical):** A detailed API specification — ideally an OpenAPI spec — including all fields, types, units, enumerations, and versioning.

The product name and description support multiple languages (German, French, Italian, English).

### 2. Data transfer mode

Choose one data transfer mode from the list above. The mode is binding for all requests to this product.
Refer to the [Data Transfer Modes](#data-transfer-modes) section to decide which mode fits your product.

### 3. API endpoint

Provide the URL and HTTP method of the endpoint in your API that agridata.ch should call.

### 4. Parameters

Define the full set of parameters for your product:

**Required parameters** are a combination of:
- Mode-required parameters (determined by the data transfer mode, e.g. `uid` for UID-based modes, `bur` for BUR-based modes)
- Parameters you define that appear as `{{placeholders}}` in your path template or request body template — agridata.ch validates that these are present in every request

**Optional parameters** are any additional parameters your API accepts. agridata.ch forwards them to your API without validation.

Document all required and optional parameters with their name, type, and description. This documentation is shown to data consumers.

### 5. Path template

Provide the path relative to your API base URL, using `{{parameterName}}` placeholders for any parameters that should be substituted into the URL path.

Example:
```
/farms/{{bur}}/animals
```

Any query parameters that are not consumed by path placeholders or the body template are automatically appended to the URL as query parameters by agridata.ch.

### 6. Request body template (POST only)

If your endpoint uses `POST`, provide a JSON body template with `{{parameterName}}` placeholders for request parameters.

Example:
```json
{
  "ids": {
    "ber": "{{bur}}"
  }
}
```

---

## Data Protection Responsibilities

agridata.ch and the data provider share responsibility for ensuring that consumers receive only data for which valid producer consent exists. The distribution of responsibilities differs by data transfer mode.

### Pre-validation modes: `UID_BASED_PRE_VALIDATION`, `BUR_BASED_PRE_VALIDATION` _(planned)_, `UID_AND_BUR_BASED_PRE_VALIDATION` _(planned)_

| Party             | Responsibility                                                                                                                                        |
|-------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------|
| **agridata.ch**   | Ensures that only requests with valid producer consent are forwarded to the provider. Requests without consent are rejected before reaching your API. |
| **Data provider** | Ensures that the response contains only the data for the producer(s) identified in the request (UID and/or BUR).                                      |

### Post-validation modes: `UID_BASED_POST_VALIDATION`, `BUR_BASED_POST_VALIDATION`

These modes have two execution paths depending on whether the consumer's UID is present in the Agate token.

**When the consumer UID is present in the token**, responsibilities are identical to the pre-validation modes above.

**When the consumer UID is absent from the token:**

| Party             | Responsibility                                                                                                                                                                                                                    |
|-------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **agridata.ch**   | Forwards the request to the provider without upfront consent check. After receiving the response, agridata.ch verifies consent based on the `AGRIDATA-CONSUMER-UID` header and blocks the response if consent is missing.         |
| **Data provider** | Returns the correct consumer UID in the `AGRIDATA-CONSUMER-UID` response header, resolved from the `AGRIDATA-CONSUMER-AGATE-LOGIN-ID` request header. Also ensures the response contains only data for the requested producer(s). |

### `UNBOUND_UID_BASED_POST_VALIDATION`

| Party             | Responsibility                                                                                                                                                                                                     |
|-------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Data provider** | Declares the correct producer UID list in the `AGRIDATA-RESPONSE-PRODUCER-UIDS` response header. This list must exactly match the producers whose data appears in the payload — no more, no less.                   |
| **agridata.ch**   | Verifies consent for all UIDs declared in the response header before forwarding the response to the consumer. If any producer lacks consent, the entire response is blocked.                                        |

### `UNBOUND_BUR_BASED_POST_VALIDATION`

| Party             | Responsibility                                                                                                                                                                                                     |
|-------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Data provider** | Declares the correct producer BUR list in the `AGRIDATA-RESPONSE-PRODUCER-BURS` response header. This list must exactly match the producers whose data appears in the payload — no more, no less.                   |
| **agridata.ch**   | Verifies consent for all BURs declared in the response header before forwarding the response to the consumer. If any producer lacks consent, the entire response is blocked.                                        |

### Return-path with consent context _(planned)_

This planned mode extends the unbound post-validation modes by providing your API with the permitted producer list upfront, so your API can build a response that is scoped to consented producers from the start.

| Party             | Responsibility                                                                                                                                                                                                                                                                                     |
|-------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **agridata.ch**   | Computes the set of producer UIDs and BURs for which consent exists for the current request, and provides this list to your API before the response is built. After receiving the response, agridata.ch verifies that all producers declared in the response headers are within the permitted set. |
| **Data provider** | Builds the response based exclusively on the permitted producers provided by agridata.ch. Declares all included producer UIDs and BURs in the response headers.                                                                                                                                    |

---

## Header Format Reference

All identifier-bearing headers exchanged between agridata.ch and provider APIs follow a uniform format. The same rules apply both to request headers sent by agridata.ch to your API and to response headers your API returns.

### General rules

- **Character set:** every identifier value must consist of alphanumeric ASCII characters only (`A–Z`, `a–z`, `0–9`). Hyphens, underscores, slashes, dots, whitespace, quotes, brackets, and any other punctuation are not allowed inside a value.
- **Encoding:** plain text. Values must not be wrapped in JSON quotes (`"…"`), brackets (`[…]`), or any other structure.
- **Trimming:** leading and trailing whitespace around a value — and, for CSV headers, around each individual entry — is trimmed by agridata.ch before validation.
- **Case sensitivity:** header names are matched case-insensitively. Values are taken as-is; agridata.ch does not change their case.
- **Failure mode:** if a response header from your API violates these rules, agridata.ch rejects the response. The consumer receives HTTP 502 and the underlying error is logged on the agridata.ch side.

### Single-value headers

Headers that carry exactly one identifier are sent as a plain string.

| Header                             | Direction                                  | Example value  |
|------------------------------------|--------------------------------------------|----------------|
| `AGRIDATA-CONSUMER-UID`            | agridata.ch → your API, your API → agridata.ch | `CHE123456789` |
| `AGRIDATA-CONSUMER-AGATE-LOGIN-ID` | agridata.ch → your API                     | `A1234567`     |

Examples that are rejected:

| Value                              | Reason                                                   |
|------------------------------------|----------------------------------------------------------|
| `"CHE123456789"`                   | Quotes are not alphanumeric                              |
| `CHE-123456789` / `CHE 123456789`  | Hyphen / internal whitespace not allowed                 |
| `CHE123456789,CHE987654321`        | Multiple values are not allowed in a single-value header |

### Multi-value headers (CSV)

Headers that may carry a list of identifiers use **comma-separated values**. The comma is the only allowed separator. Whitespace around each entry is trimmed; empty entries are ignored.

| Header                            | Direction              | Example (single entry) | Example (multiple entries)     |
|-----------------------------------|------------------------|------------------------|--------------------------------|
| `AGRIDATA-RESPONSE-PRODUCER-UIDS` | your API → agridata.ch | `CHE123456789`         | `CHE123456789,CHE987654321`    |
| `AGRIDATA-RESPONSE-PRODUCER-BURS` | your API → agridata.ch | `A1234567`             | `A1234567, A7654321`           |

Examples that are rejected:

| Value                                    | Reason                                                                        |
|------------------------------------------|-------------------------------------------------------------------------------|
| `["CHE123456789","CHE987654321"]`        | JSON arrays are no longer accepted (brackets and quotes are not alphanumeric) |
| `"CHE123456789"`                         | Quotes around the value are not alphanumeric                                  |
| `CHE123456789;CHE987654321`              | Semicolon is not a separator; the whole value is treated as one invalid entry |
| `CHE-123456789,CHE987654321`             | Any single non-alphanumeric entry invalidates the entire header               |

---

## Technical Limitations

For post-validation modes (`UID_BASED_POST_VALIDATION`, `BUR_BASED_POST_VALIDATION`, `UNBOUND_UID_BASED_POST_VALIDATION`, `UNBOUND_BUR_BASED_POST_VALIDATION`), your API is called before consent is fully verified. If consent is missing, the response is blocked — but your API has already processed the request.

For the unbound post-validation modes (`UNBOUND_UID_BASED_POST_VALIDATION`, `UNBOUND_BUR_BASED_POST_VALIDATION`), the producer UID or BUR list is transported via HTTP response headers:

- By default, reliable processing is guaranteed for response headers up to 8 KB in size.
- If your API returns large producer lists, ensure your infrastructure (application server, proxies, API gateways) is configured to allow larger header sizes.
