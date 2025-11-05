As a data consumer, you discover data products, request access, collect producer consents, and query the data 
transfer API of agridata.ch. Payloads are returned unchanged in the provider’s schema.

## Prerequisites & Onboarding

> ℹ️ **Info:**  
> If your organization is interested in an onboarding to agridata.ch, please 
> contact us via the [contact form](https://www.agridata.ch/cms/contact). 

- Agate account (required): All participants authenticate via Agate. Register your organization/app and obtain client credentials.
 
- Technical account: Integrate with agridata.ch using a machine-to-machine client.
 
- Contracts & consents: Submit data requests and complete contracting via agridata.ch. Consents are gathered either for known UIDs or via a shared consent link.

## Discover & Request Access

- Discover products: Review product descriptions, addressing model (UID/BUR), parameters, versions, and schemas.
 
- Submit data request: Specify products and purpose. After approval, agridata.ch prepares the contract with the 
provider.
 
- Collect consents:
 
  - Known UIDs: agridata.ch posts consent requests for the listed UIDs.
  
  - Unknown UIDs: Share the agridata.ch consent link with producers; they authenticate via Agate and grant/deny.

## Retrieve Data via agridata.ch

agridata.ch follows a single-endpoint principle: All data products are accessed through the same API endpoint, while the specific product is identified via the `productId` path parameter. For each data product, the data provider defines a custom set of query parameters (required and optional) that must be supplied with every request.

Every request must also include an identity context, i.e., a `uid` and/or `bur` parameter. agridata.ch uses this 
identifier to verify the producer’s consent before forwarding the request to the provider. If no valid consent exists, the request is denied with HTTP 403.

Unified Endpoint (for all data products):

`GET https://api.agridata.ch/api/data-transfer/v1/product/{productId}/data` 

Important:

- agridata.ch performs contract and consent validation and forwards the request to the provider only if both are valid.
    
- The response structure is defined and returned unchanged by the data provider. All required query parameters and 
field definitions are documented in the provider’s product specification.

## Identity & Security in Practice

- Authenticate to agridata.ch: Obtain an Agate access token for your technical account and call the transfer API.
 
- Token exchange behind the scenes: agridata.ch exchanges your token for a provider-audience token and calls the provider on your behalf and in the producer context (UID/BUR).

## Integrating the Consent Flow into the Consumer System

As a data consumer, you can integrate the consent flow directly into your own application to provide a seamless user experience for data producers: they stay in your UI, authenticate via Agate as usual, and are only redirected to agridata.ch for the actual consent step. This makes it transparent who is requesting which data for which purpose, strengthens trust from the producer’s perspective, and keeps the consent decision clearly tied to the workflow in your system (e.g. onboarding, contract signing, or feature activation).

To integrate the flow, your frontend first authenticates the data producer via Agate, obtaining a token that 
contains the producer’s KT_ID_P. The frontend sends this identifier to your backend, which queries agridata.ch to 
check whether a valid consent already exists for the requested data request and UID/BUR. If no consent is available, 
your frontend redirects the producer to the agridata.ch frontend (using the consent link with a redirect_uri), where 
the producer can grant or deny the consent request. After agridata.ch redirects back to your application, your 
backend must call the consent status API again to determine whether the producer granted or denied consent and update your UI accordingly. Once consent is available, your backend can call the data transfer endpoint with the relevant productId and UID/BUR.

```mermaid
sequenceDiagram
autonumber
participant DataProducer as Data Producer
participant DataConsumerFrontend as Data Consumer<br/>Frontend
participant DataConsumerBackend as Data Consumer<br/>Backend
participant agridataFrontend as agridata.ch<br/>Frontend
participant agridataBackend as agridata.ch<br/>Backend
participant DataProvider as Data Provider

DataProducer->>DataConsumerFrontend: Login via Agate<br/>(Token contains <br/>KT_ID_P of producer)

DataConsumerFrontend->>DataConsumerBackend: Consent status?
DataConsumerBackend->>agridataBackend: GET /api/agreement/v1/data-request/XY/kt-id-p/{id}/consent-requests
Note over DataConsumerBackend,agridataBackend: Your backend requests the current consent status for the logged-in producer (KT_ID_P)<br/>and the corresponding data request.<br/>Endpoint: <br/>GET /api/agreement/v1/data-request/XY/kt-id-p/{id}/consent-requests
agridataBackend-->>DataConsumerBackend: List with consent status per UID
Note over DataConsumerBackend,agridataBackend: agridata.ch responds with a list of UIDs and their respective consent states.<br/>This allows you to identify which UIDs belong to the logged-in producer<br/>and whether consent has already been granted or denied for each.
DataConsumerBackend-->>DataConsumerFrontend: Consent status

alt Consent not available
  DataConsumerFrontend->>agridataFrontend: Redirect to agridata.ch
  Note over DataConsumerFrontend,agridataFrontend: Your frontend redirects the user directly to agridata.ch, pointing to the specific data request.<br/>Include the redirect_uri parameter so that agridata.ch knows where to return the user afterwards.<br/>Forward to:<br/>https://agridata.ch/consent-requests/create/{dataRequestId}?uid=...&redirect_uri=...
  agridataFrontend->>agridataBackend: Get or create consent request
  agridataBackend-->>agridataFrontend: Consent Request
  DataProducer-->>agridataFrontend: Grant / Deny consent request
  agridataFrontend->>agridataBackend: Grant / Deny consent request
  agridataFrontend-->>DataConsumerFrontend: Redirect back according to redirect_uri
  Note right of DataConsumerFrontend: After the redirect from agridata.ch,<br/>you should call the agridata.ch API again to<br/>recheck the consent status<br/>and update the user interface accordingly.
else Consent available
  DataConsumerFrontend->>DataConsumerBackend: Get data product
  DataConsumerBackend->>agridataBackend: GET /api/data-transfer/v1/product/{id}/data
  agridataBackend->>DataProvider: Get data product
  DataProvider-->>agridataBackend: Data product
  agridataBackend-->>DataConsumerBackend: Data product
  DataConsumerBackend-->>DataConsumerFrontend: Data product
end
```
