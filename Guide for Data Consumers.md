A data consumer is any organization that wants to access agricultural data through agridata.ch — for example
a label organization that needs farm structure data when onboarding a new member, a breeding organization
that processes animal data, or a member organization that accesses operational data on behalf of its members.

agridata.ch acts as a neutral broker: it enforces contracts and producer consents, and mediates access to the
APIs of data providers. You never interact directly with these provider APIs — agridata.ch handles
authorization and forwards your request transparently.

> ℹ️ The available data products are listed in [Data Products](./Data-Products).

---

## Roles: Data Consumer and Application Operator

Two roles are involved in accessing data, and they may or may not be the same organization:

- **Data consumer** — the organization that wants to use the data. It creates the data request, defines the
  purpose of the data use, is the contracting party with the data provider, and receives the producer consents.
- **Application operator** — whoever runs the application that actually fetches the data and owns the technical
  integration with agridata.ch.

In the common case the data consumer operates its own application, so both roles are the **same organization**.
They differ when a **third party runs the application on the consumer's behalf** — then the consumer requests
the technical account during [onboarding](#step-1-onboarding) and hands it over to the application operator, who
integrates the API.

> ℹ️ The standard way to integrate is a **technical account** (machine-to-machine), described below. For
> **TVD/Identitas** data products there are additional starting situations — for example accessing data through
> the TVD web application or via an end-user login. See **[TVD Integration](./TVD-Integration)**.

---

## Overview: The Journey as a Data Consumer

Before you can retrieve data, three things must be in place:

1. **Onboarding** — your organization is registered with agridata.ch and has an Agate technical account.
2. **Data request** — you have a signed agreement with the data provider for the specific product(s) you want.
3. **Producer consent** — each data producer whose data you want to access has explicitly granted consent for your data request.

Once all three conditions are met, you can call the agridata.ch data transfer API and receive data directly from
the provider.

---

## Step 1: Onboarding

To get started, contact agridata.ch at **support@agridata.ch**. The team will set up your organization's access
and guide you through the process.

As part of onboarding, you receive:

- Access to the **agridata.ch web application**, where you can manage data requests and producer consents.
- A **technical Agate account** (machine-to-machine client) for your application to authenticate against the
  agridata.ch API. This account carries your organization's UID in its token, which agridata.ch uses to
  identify you as a consumer.

If a third party operates your application on your behalf (see
[Roles](#roles-data-consumer-and-application-operator)), you request this technical account during onboarding and
hand it over to that application operator.

> **What is Agate?** Agate is the central identity provider for participants in Switzerland's agri-food sector.
> See the [official Agate documentation](https://www.blw.admin.ch/de/anwendung-agate).

---

## Step 2: Submit a Data Request

A **data request** is the formal agreement between your organization and a data provider that grants you access
to one or more data products.

You create and sign data requests digitally through the agridata.ch web application. Each request specifies:

- which data product(s) you want access to,
- the purpose for which you intend to use the data.

After you submit a request, agridata.ch coordinates with the data provider. Once the request is approved and
the contract is in place, you can proceed to collect producer consents.

You can track the status of your data requests at any time in the agridata.ch web application.

---

## Step 3: Collect Producer Consents

A **data producer** is the individual or organization that owns the data — typically a farmer.
Even after your data request is approved, you can only retrieve data for a specific producer if that producer
has explicitly granted consent for your data request.

**Consent is producer-specific:** you need a separate consent from each producer whose data you want to access.
Consents have no expiry date, but a producer can revoke consent at any time. If consent is revoked, subsequent
requests for that producer will return HTTP 403.

### How to collect consents

You manage consents in the agridata.ch web application. The typical approach is to point producers to the
agridata.ch consent page, where they log in with their Agate account and grant or deny consent.

If your application has its own UI and you want producers to grant consent without leaving your platform, see
[Integrating the Consent Flow into Your Application](#integrating-the-consent-flow-into-your-application) below.

---

## Step 4: Retrieve Data

Once onboarding, data request, and producer consents are in place, you can retrieve data through the
agridata.ch data transfer API.

agridata.ch uses a single endpoint for all data products. The specific product is identified by its `productId`.

**Endpoint:**

```
GET https://api.agridata.ch/api/data-transfer/v2/product/{productId}/data
```

**Authentication:**

Authenticate with your **technical Agate account** using the OAuth 2.0 **client credentials** grant, and pass the
resulting Bearer token in the `Authorization` header. The token must carry your organization's **UID claim**
(which agridata.ch uses to identify you as the consumer) and the **`Agridata_Datenbezueger`** role.

**Query parameters:**

The required query parameters depend on the product's **data transfer mode** and on any additional parameters
defined by the provider. Consult the specific product's documentation for the full parameter list.

The most common parameters are:

- `uid` — the **UID** (Unternehmensidentifikationsnummer) of the producer's company. This is the Swiss company
  identifier used for most products.
- `bur` — the **BUR** (Betriebs-/Unternehmenseinheit) of the producer's farm or business unit. Used for
  products where data is organized by farm rather than company.

**Response:**

- The response payload is returned **unchanged** from the data provider. The response format is defined by
  the provider and documented per product.
- Every response includes an `AGRIDATA-REQUEST-ID` header with a unique identifier for the request. Keep this
  ID when contacting support.
- If authorization fails (no valid data request or missing producer consent), agridata.ch returns **HTTP 403**.

---

## Data Transfer Modes

Each data product is configured with a **data transfer mode**. This is a technical property of the product
— you do not choose it, and for most requests you only need to know which parameters to supply. Consult the
product's documentation.

| Mode                                | Status    | Required parameters       |
|-------------------------------------|-----------|---------------------------|
| `UID_BASED_PRE_VALIDATION`          | Available | `uid`                     |
| `UID_BASED_POST_VALIDATION`         | Available | `uid`                     |
| `BUR_BASED_POST_VALIDATION`         | Available | `bur`                     |
| `UNBOUND_UID_BASED_POST_VALIDATION` | Available | _(none required by mode)_ |
| `UNBOUND_BUR_BASED_POST_VALIDATION` | Available | _(none required by mode)_ |
| `BUR_BASED_PRE_VALIDATION`          | Planned   | `bur`                     |
| `UID_AND_BUR_BASED_PRE_VALIDATION`  | Planned   | `uid` and `bur`           |

### Date Parameters for Historical Queries

The modes `BUR_BASED_POST_VALIDATION`, `BUR_BASED_PRE_VALIDATION`, and `UNBOUND_BUR_BASED_POST_VALIDATION`
support the following optional parameters to control the validation window:

- `date` — shorthand for a point-in-time query (ISO 8601, e.g. `2024-01-15`); sets both the start and end of
  the validation window to this date. Takes precedence over `dateFrom` and `dateTo` if all are supplied.
- `dateFrom` — start of the validation window (ISO 8601 date, e.g. `2024-01-15`); defaults to today if not supplied.
- `dateTo` — end of the validation window (ISO 8601 date); defaults to today if not supplied.
- `dateTimeFrom` — start of the validation window as an ISO 8601 date-time (e.g. `2024-01-15T14:30:00`); only the
  date portion is used for the window. Combined with `dateFrom`, the earliest of the two is taken.
- `dateTimeTo` — end of the validation window as an ISO 8601 date-time; only the date portion is used. Combined
  with `dateTo`, the latest of the two is taken.

If none of the date parameters are supplied, agridata.ch validates consent as of today.

For BUR-based modes, agridata.ch checks that valid consent exists from every operator who was responsible for
the BUR throughout the validation window. If consent from any responsible operator is missing, the BUR is
treated as not permitted and you receive HTTP 403.

---

### `UID_BASED_PRE_VALIDATION`

For products that return data for a single producer identified by UID.

**Required parameters:** `uid` — the producer's company ID (UID)

agridata.ch verifies consent for the given `uid` before forwarding the request to the provider. If consent is
not granted, you receive HTTP 403.

Your Agate token must contain a UID claim. This is the case for technical accounts set up during onboarding.

---

### `UID_BASED_POST_VALIDATION`

For products that return data for a single producer identified by UID, using a provider that manages its own
organizational directory.

**Required parameters:** `uid` — the producer's company ID (UID)

The authorization behavior is the same as `UID_BASED_PRE_VALIDATION` from your perspective: either you receive
the requested data, or HTTP 403. The difference is internal: depending on whether your Agate token contains a
UID, consent may be verified before or after the provider is called.

---

### `BUR_BASED_POST_VALIDATION`

For products that return data for a producer's farm or business unit, identified by BUR.

**Required parameters:** `bur` — the producer's BUR

**Optional parameters:** `date`, `dateFrom`, `dateTo` — see
[Date Parameters for Historical Queries](#date-parameters-for-historical-queries) above.

---

### `UNBOUND_UID_BASED_POST_VALIDATION`

For products that return data for multiple producers in a single response, without specifying a producer
identifier upfront, where producers are identified by **UID**.

**Required parameters:** _(none required by the mode — consult the product documentation for provider-specific
parameters)_

agridata.ch calls the provider, which declares all included producer UIDs in the response. agridata.ch then
verifies consent for every declared UID. If any producer's consent is missing, the entire response is blocked
and you receive HTTP 403.

---

### `UNBOUND_BUR_BASED_POST_VALIDATION`

For products that return data for multiple producers in a single response, without specifying a producer
identifier upfront, where producers are identified by **BUR**.

**Required parameters:** _(none required by the mode — consult the product documentation for provider-specific
parameters)_

**Optional parameters:** `date`, `dateFrom`, `dateTo` — see
[Date Parameters for Historical Queries](#date-parameters-for-historical-queries) above.

agridata.ch calls the provider, which declares all included producer BURs in the response. agridata.ch then
verifies consent for every declared BUR throughout the validation window. If any producer's consent is missing,
the entire response is blocked and you receive HTTP 403.

---

### `BUR_BASED_PRE_VALIDATION` _(planned)_

> ⚠️ This mode is not yet available.

For products that return data for a producer's farm or business unit identified by BUR, with all authorization
performed before the provider is called.

**Required parameters:** `bur` — the producer's BUR

**Optional parameters:** `date`, `dateFrom`, `dateTo` — see
[Date Parameters for Historical Queries](#date-parameters-for-historical-queries) above.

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

## Integrating the Consent Flow into Your Application

If you want producers to grant consent directly within your own application — without them having to navigate
to agridata.ch separately — you can integrate the agridata.ch consent flow into your UI.

**When does this apply?** This is relevant if your application has its own login and producers already use it.
For example, a label organization's onboarding portal might want to collect consent as part of its own
registration flow.

**What is `KT_ID_P`?** It is the producer's cantonal person ID (kantonale Personen-ID), which is part of their
Agate identity. agridata.ch uses it to look up which producer is granting or checking consent.

**Flow overview:**

1. The producer authenticates in your application via Agate (their token contains `KT_ID_P`).
2. Your backend queries agridata.ch to check the current consent status for that producer and your data request.
3. If consent is missing, your frontend redirects the producer to the agridata.ch consent page (with a
   `redirect_uri` so they are returned to your app afterwards).
4. After the redirect, your backend re-checks consent status and proceeds to call the data transfer API once
   consent is confirmed.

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
  DataConsumerBackend->>agridataBackend: GET /api/agreement/v2/data-request/{id}/kt-id-p/{ktIdP}/consent-requests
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
