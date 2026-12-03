A **data product** is the central unit of data exchange on agridata.ch. It represents a specific dataset that
a data provider makes available through their API, and defines exactly how agridata.ch retrieves that data on
a consumer's behalf.

As a consumer, you never call the provider's API directly. You call the agridata.ch transfer endpoint using
the product's `productId`. agridata.ch validates authorization, constructs the provider call from the product's
path and body templates, and returns the provider's response unchanged.

---

## How Query Parameters Work

Every data product on agridata.ch is configured with a **path template** and, optionally, a
**request body template**. These templates contain `{{placeholder}}` variables.

When you call:

```
GET https://api.agridata.ch/api/data-transfer/v2/product/{productId}/data?param1=value1&param2=value2
```

agridata.ch substitutes your query parameters into the matching `{{placeholders}}` in the path and body
templates before forwarding the request to the provider.

Any query parameters you send that are not used as placeholder substitutions are passed through unchanged
as additional query parameters to the provider. This allows you to pass optional provider-specific parameters
without agridata.ch needing to know about them in advance.

The required query parameters for each product are those that appear as `{{placeholders}}` in its templates.

Each product is configured with a transfer mode that determines when and how consent is verified. See [Data Transfer Modes](./Guide-for-Data-Consumers#data-transfer-modes) for details.

---

## Public-law data products

Some data products are public-law (öffentlich-rechtlich): the data may be transferred without the
producer's consent, so no separate consent step is required. You still need an active data request that includes 
the product — the legal basis is recorded there, not on a per-producer consent.

Because there is no consent, agridata.ch attaches an automatically created *legally permitted* consent
entry to your data request on the first retrieval, so the affected data producers are informed which data
was accessed under which data request. For this to work, you must always pass the `dataRequestId` query
parameter on calls to a public-law product, identifying the data request the retrieval belongs to:

```
GET https://api.agridata.ch/api/data-transfer/v2/product/{productId}/data?dataRequestId={dataRequestId}&…
```

If `dataRequestId` is missing, or does not reference one of your active data requests for the product, the
request is rejected. Public-law products are marked as such in the data catalog.

---

## Available Data Products

The data products — including product IDs, required query parameters, transfer modes and public-law
markers — are described in the [data catalog](https://agridata.ch/cms/data-catalog). Pick the system you need:

| System | Data catalog |
|---|---|
| AGIS | [AGIS products](https://agridata.ch/cms/data-catalog?system=5335d715-e95c-4777-a424-ab73f2ff5618) |
| TVD (Animal Tracing API) | [TVD products](https://agridata.ch/cms/data-catalog?system=4ccbfa06-a547-4a76-9dfc-61c22a4ea8ce) |
| ZO-API | [ZO-API products](https://agridata.ch/cms/data-catalog?system=e93f1023-850d-4188-bf40-50e5eedaaa57) |
| Acontrol | [Acontrol products](https://agridata.ch/cms/data-catalog?system=810af188-8800-48f8-9b12-0276bb4b4e0e) |
