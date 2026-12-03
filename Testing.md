← [Back to Guide for Data Consumers](./Guide-for-Data-Consumers)

agridata.ch provides an integration environment where you can test your integration before going live.
Everything you need to retrieve data is already in place, so you can focus on calling the API and processing
the responses.

> ℹ️ The integration environment is reachable at `https://api.int.agridata.ch`.

## Your test setup

As part of onboarding environment you receive a technical account for this environment,
in addition to the one for production. agridata.ch also creates one test data request per source system for
your organization. Each of them is active immediately and already includes consents from all relevant test
producers — you do not need to sign agreements or collect consents first.

| Data request                       | Source system      | Test data                                              |
|------------------------------------|--------------------|--------------------------------------------------------|
| Testdatenantrag AGIS               | AGIS               | → [Testing AGIS](./Testing-of-AGIS-Integration)        |
| Testdatenantrag Animal Tracing API | TVD Animal Tracing | → [Testing TVD](./Testing-of-TVD-Integration)          |
| Testdatenantrag ZO API             | TVD ZO API | → [Testing TVD](./Testing-of-TVD-Integration)      |
| – (no test data yet)               | Acontrol   | → [Testing Acontrol](./Testing-of-Acontrol-Integration) |

> ℹ️ This is specific to the integration environment. In production you submit your own data
> requests and collect producer consents yourself — see the
> [Guide for Data Consumers](./Guide-for-Data-Consumers).

## Current limitations

On the integration environment it is currently **not possible** to

- create new data requests, or
- send data requests to producers, or let producers accept or decline them.

You can only work with the test data requests and consents described above. This limitation is known and
planned to be lifted in the future.

## Retrieving test data

You retrieve test data the same way as in production, with the data transfer endpoint and the `productId` of the
product:

```
GET https://api.int.agridata.ch/api/data-transfer/v2/product/{productId}/data
```

Pass your Agate-issued Bearer token (the technical account for the integration environment) in the
`Authorization` header. The token must carry the `Agridata_Datenbezueger` role. `productId` and query parameters
depend on the product — look them up in the [data catalog](https://agridata.ch/cms/data-catalog). For the general
parameter and transfer-mode logic, see
[Guide for Data Consumers → Retrieve Data](./Guide-for-Data-Consumers#step-4-retrieve-data).

The source systems contain different test data, so pick your test identifiers from the page of the system you
are testing:

- **[TVD](./Testing-of-TVD-Integration)** — test farms and animals maintained by Identitas.
- **[AGIS](./Testing-of-AGIS-Integration)** — test producers, farms and structural data from the AGIS test
  environment.
- **[Acontrol](./Testing-of-Acontrol-Integration)** — no test data yet, in preparation.
