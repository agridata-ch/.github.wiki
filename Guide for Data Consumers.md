# Guide for Data Consumers

As a data consumer, you discover data products, request access, collect producer consents, and query the
agridata.ch data transfer API. Payloads are returned unchanged from the data provider.

---

## Prerequisites & Onboarding

> ℹ️ If your organization is interested in an onboarding to agridata.ch, please
> contact us via the [contact form](https://www.agridata.ch/cms/contact).

1. **Agate account:** All participants authenticate via Agate. Register your organization and obtain client credentials.
2. **Technical account:** Set up a machine-to-machine client in Agate for your application to call the agridata.ch API.
3. **Data request:** Submit a data request specifying which products you want access to and for what purpose. After approval, agridata.ch prepares the contract with the provider.
4. **Consents:** Collect producer consents — either by submitting a list of known producer UIDs, or by sharing the agridata.ch consent link with producers so they can grant consent themselves.

---

## Retrieving Data

agridata.ch uses a single endpoint for all data products. The specific product is identified by its `productId`.

**Endpoint:**

```
GET https://api.agridata.ch/api/data-transfer/v2/product/{productId}/data
```

**Authentication:**

Pass an Agate-issued Bearer token in the `Authorization` header. The token must carry the `Agridata_Datenbezueger` role.

**Query parameters:**

The required query parameters depend on the product's data transfer mode and on parameters defined by the provider. Consult the specific product's documentation to find all required and optional parameters.

**Response:**

- The response payload is returned unchanged from the data provider. The response format is defined by the provider.
- The response always includes an `AGRIDATA-REQUEST-ID` header with a unique identifier for the request, which can be used for support and traceability.
- If authorization fails (no valid data request or missing producer consent), agridata.ch returns **HTTP 403**.

---

## Data Transfer Modes

Each data product is configured with a **data transfer mode** that determines which query parameters you must supply and how agridata.ch enforces authorization.

Consult the product documentation to find out which mode a given product uses.

| Mode                               | Status    | Required parameters       |
|------------------------------------|-----------|---------------------------|
| `UID_BASED_PRE_VALIDATION`         | Available | `uid`                     |
| `UID_BASED_POST_VALIDATION`        | Available | `uid`                     |
| `BUR_BASED_POST_VALIDATION`        | Available | `bur`                     |
| `UNBOUND_POST_VALIDATION`          | Available | _(none required by mode)_ |
| `BUR_BASED_PRE_VALIDATION`         | Planned   | `bur`                     |
| `UID_AND_BUR_BASED_PRE_VALIDATION` | Planned   | `uid` and `bur`           |

### `UID_BASED_PRE_VALIDATION`

For products that return data for a single producer identified by UID.

**Required parameters:** `uid` — the producer's company ID (UID)

agridata.ch verifies consent for the given `uid` before forwarding the request to the provider. If consent is not granted, you receive HTTP 403.

Your Agate token must contain a UID claim.

---

### `UID_BASED_POST_VALIDATION`

For products that return data for a single producer identified by UID, using a provider that manages its own organizational directory.

**Required parameters:** `uid` — the producer's company ID (UID)

The authorization behavior is the same as `UID_BASED_PRE_VALIDATION` from your perspective: either you receive the requested data, or HTTP 403. The difference is internal: depending on whether your Agate token contains a UID, consent may be verified before or after the provider is called.

---

### `BUR_BASED_POST_VALIDATION`

For products that return data for a producer's farm or business unit, identified by BUR.

**Required parameters:** `bur` — the producer's BUR

**Optional parameters:**
- `date` — point-in-time reference date for historical queries (ISO 8601, e.g. `2024-01-15`); defaults to today
- `dateFrom` — start date for a historical range query (ISO 8601); defaults to today

agridata.ch verifies that the producer's consent was valid at the given date. If an operator change occurred within the queried period, the BUR is treated as not permitted and you receive HTTP 403.

---

### `UNBOUND_POST_VALIDATION`

For products that return data for multiple producers in a single response, without specifying a producer identifier upfront.

**Required parameters:** _(none required by the mode — consult the product documentation for provider-specific parameters)_

**Optional parameters:**
- `date` — reference date for historical queries; defaults to today
- `dateFrom` — start date for historical range queries; defaults to today

agridata.ch calls the provider, which declares all included producer UIDs/BURs. agridata.ch then verifies consent for every declared producer. If any producer lacks consent, the entire response is blocked and you receive HTTP 403.

---

### `BUR_BASED_PRE_VALIDATION` _(planned)_

> ⚠️ This mode is not yet available.

For products that return data for a producer's farm or business unit identified by BUR, with all authorization performed before the provider is called.

**Required parameters:** `bur` — the producer's BUR

**Optional parameters:**
- `date` — point-in-time reference date for historical queries (ISO 8601); defaults to today
- `dateFrom` — start date for a historical range query (ISO 8601); defaults to today

Your Agate token must contain a UID claim.

---

### `UID_AND_BUR_BASED_PRE_VALIDATION` _(planned)_

> ⚠️ This mode is not yet available.

For products that require both the producer's UID and BUR in each request.

**Required parameters:**
- `uid` — the producer's company ID (UID)
- `bur` — the producer's BUR

Your Agate token must contain a UID claim.

---

## How Authorization Works

Before data is returned to you, agridata.ch checks two conditions:

1. **Active data request:** A signed agreement between your organization and the data provider must exist for the requested product.
2. **Producer consent:** The producer(s) affected by the request must have granted consent linked to your data request.

If either condition is not met, agridata.ch returns HTTP 403 without forwarding the request (for pre-validation modes), or after the provider is called (for post-validation modes).

---

## Integrating the Consent Flow into Your Application

If you want producers to grant consent directly within your own application, you can integrate the agridata.ch 
consent flow into your UI.

This keeps the consent decision visible and contextual for the producer, and allows your application to check consent status programmatically before calling the data transfer API.

**Flow overview:**

1. The producer authenticates in your application via Agate (their token contains `KT_ID_P`).
2. Your backend queries agridata.ch to check the current consent status for that producer and your data request.
3. If consent is missing, your frontend redirects the producer to the agridata.ch consent page (with a `redirect_uri` so they are returned to your app afterwards).
4. After the redirect, your backend re-checks consent status and proceeds to call the data transfer API once consent is confirmed.

```mermaid
sequenceDiagram
autonumber
participant DataProducer as Data Producer
participant DataConsumerFrontend as Consumer<br/>Frontend
participant DataConsumerBackend as Consumer<br/>Backend
participant agridataFrontend as agridata.ch<br/>Frontend
participant agridataBackend as agridata.ch<br/>Backend
participant DataProvider as Data Provider

DataProducer->>DataConsumerFrontend: Login via Agate<br/>(token contains KT_ID_P)

DataConsumerFrontend->>DataConsumerBackend: Check consent status
DataConsumerBackend->>agridataBackend: GET /api/agreement/v2/data-request/{id}/kt-id-p/{ktIdP}/consent-requests
agridataBackend-->>DataConsumerBackend: Consent status per UID
DataConsumerBackend-->>DataConsumerFrontend: Consent status

alt Consent not available
  DataConsumerFrontend->>agridataFrontend: Redirect to agridata.ch consent page
  Note over DataConsumerFrontend,agridataFrontend: https://agridata.ch/consent-requests/create/{dataRequestId}?uid=...&redirect_uri=...
  DataProducer-->>agridataFrontend: Grant or deny consent
  agridataFrontend->>agridataBackend: Save consent decision
  agridataFrontend-->>DataConsumerFrontend: Redirect back via redirect_uri
  DataConsumerFrontend->>DataConsumerBackend: Re-check consent status
  DataConsumerBackend->>agridataBackend: GET /api/agreement/v1/data-request/{id}/kt-id-p/{ktIdP}/consent-requests
  agridataBackend-->>DataConsumerBackend: Updated consent status
  DataConsumerBackend-->>DataConsumerFrontend: Consent granted
end

DataConsumerFrontend->>DataConsumerBackend: Request data product
DataConsumerBackend->>agridataBackend: GET /api/data-transfer/v2/product/{productId}/data
agridataBackend->>DataProvider: Forward request
DataProvider-->>agridataBackend: Response
agridataBackend-->>DataConsumerBackend: Response
DataConsumerBackend-->>DataConsumerFrontend: Response
```
