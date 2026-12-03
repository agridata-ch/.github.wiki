← [Back to Testing](./Testing)

This page explains how to test your **TVD (Animal Tracing & ZO) integration** on the agridata.ch
**integration environment**. On this environment everything you need to retrieve data is already in
place, so you can focus on calling the API and processing the responses.

> ℹ️ The integration environment is reachable at `https://api.int.agridata.ch`.

## Test farms with TVD data

The animals and farms you can query during testing are the TVD test farms that
Identitas maintains in the TVD test environment. The Identitas document lists, per test farm:

- the **UID** of the legal unit (e.g. `ZZZ100000006`),
- the **TVD number** and **BUR** of each farm / local unit (e.g. TVD `9000209` / BUR `Z10000205`),
- the available **species** (cattle, sheep, goats, equids), and
- concrete **animal identifiers** — ear tag numbers and equine UELNs — that you can use in your
  requests.

Use this document to pick valid identifiers for your test calls:

https://tvd-bdta.ch/wp-content/uploads/2026/10/20261014_Testdata-TEST1.xlsx

## Your test setup on the integration environment

As part of onboarding on the integration environment, agridata.ch creates **two TVD data requests** for
your organization (see [Testing](./Testing) for the overall setup). Both are **active immediately** and already include **consents from all relevant
test producers** — you do **not** need to sign agreements or collect consents first. You can retrieve
data for every test farm right away.

| Data request                          | Source system            | Products |
|----------------------------------------|--------------------------|----------|
| Testdatenantrag Animal Tracing API     | TVD Animal Tracing       | → [TVD Animal Tracing API](./data-products/TVD-Animal-Tracing-API) |
| Testdatenantrag ZO API                 | TVD breeding org. (ZO)   | → [TVD ZO API](./data-products/TVD-ZO-API) |

> ℹ️ This is specific to the integration environment. In **production** you submit your own data
> requests and collect producer consents yourself — see the
> [Guide for Data Consumers](./Guide-for-Data-Consumers).

### Testing with end-user login (variants A and B)

The test setup above covers technical-account access. If you want to test access via an **end-user Agate
login** — i.e. [variant A (TVD web application) or variant B (third-party application)](./TVD-Integration#access-variants) —
you must provide Identitas with the **end-user Agate login** to be used for testing. Identitas then enables
that login for the test environment so it can retrieve data on your organization's behalf.

## Retrieving data

For testing, the primary endpoint is the agridata.ch data transfer endpoint. The product is
identified by its `productId`:

```
GET https://api.int.agridata.ch/api/data-transfer/v2/product/{productId}/data
```

**Authentication:** Pass your Agate-issued Bearer token (the technical account you received during
onboarding) in the `Authorization` header. The token must carry the `Agridata_Datenbezueger` role.

**productId and query parameters:** Both depend on the product you want. Look up the `productId` and
the required query parameters in the [data catalog](https://agridata.ch/cms/data-catalog).

All parameters (both path and query parameters) that are meant to go to the TVD API must be passed as query 
parameters at agridata.ch. For the general parameter and data-transfer-mode logic, see
[Guide for Data Consumers → Retrieve Data](./Guide-for-Data-Consumers#step-4-retrieve-data).

The most common parameters are:

- `bur` — the producer's farm / business unit (BUR-based products).
- `uid` — the producer's company ID (UID-based products).
- `eartagNumber` — an animal's ear tag (animal detail products for cattle / sheep / goats).
- `ueln` — the Unique Equine Life Number (equid products).
- `dateFrom` / `dateTo` — optional validation window for historical queries.
- `recipientUid` — **your own organization's UID** as the data recipient (required by TVD products).

**Response:** The provider payload is returned unchanged. Every response carries an
`AGRIDATA-REQUEST-ID` header (keep it when contacting support).

## Examples

The examples below use real test identifiers from the Identitas test farms — legal unit (UID) `ZZZ100000006`
with local unit (BUR) `Z10000205`. Replace `<your-uid>` with your own organization's UID.

**1. Farm data by BUR** — Tierhaltungsdaten (`BUR_BASED_POST_VALIDATION`), returns operational data
for one farm:

```
GET https://api.int.agridata.ch/api/data-transfer/v2/product/e08af9d2-99ec-41b3-a77c-d4457415944f/data?bur=Z10000205&recipientUid=<your-uid>
```

**2. Farm manager by BUR** — Bewirtschafterdaten (`BUR_BASED_POST_VALIDATION`), returns the current
farm manager (legal entity and contact data) of one farm:

```
GET https://api.int.agridata.ch/api/data-transfer/v2/product/b17ae68a-42a8-47fe-ba7b-ec7105c5c5c7/data?bur=Z10000205&recipientUid=<your-uid>
```

**3. Equid ownership list by UID** — Equiden Eigentumsliste (`UID_BASED_POST_VALIDATION`), returns all equids
owned by the legal unit `ZZZ100000006`:

```
GET https://api.int.agridata.ch/api/data-transfer/v2/product/298b653c-b326-40d3-a3d1-97e2e9d9ca22/data?uid=ZZZ100000006&recipientUid=<your-uid>
```
