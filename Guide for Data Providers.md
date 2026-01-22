As a data provider, you publish versioned data products behind your own API. agridata.ch acts as a broker and 
authorization layer between data consumers and your services.

- agridata.ch verifies data requests and producer consents before a consumer receives data.
- agridata.ch does not store, wrap, filter, or transform your payloads. Payloads are forwarded as-is.

## Prerequisites & Onboarding

> ℹ️ Info:  
> If your organization is interested in an onboarding to agridata.ch, please 
> contact us via the [contact form](https://www.agridata.ch/cms/contact). 

- Agate account (required): Agate is the identity provider used by agridata.ch participants. Register your 
organisation and service in Agate.
- Technical service account: Expose your API for machine-to-machine access. Configure audience, scopes, and trust 
for agridata.ch.
- Product registration: For each data product, provide name, description, transfer mode (see below), required 
parameters, and schema documentation.

## Product & API design

- Versioned REST API: Provide one stable, documented endpoint per product version (or a clear parameterisation per 
product). Keep older versions available during migration windows.
- Choose transfer mode: A product must define how it is transfered (see transfer modes below).
- Schema transparency: Publish an OpenAPI spec, JSON Schema, or an equivalent field list (types, units, enumerations).

## Identity, authorization & token exchange

- How calls reach you: A consumer calls agridata.ch with an Agate-issued access token. If the data request and 
consents are valid, agridata.ch performs a token exchange and calls your API.
- What you receive: Your API receives a JWT intended for your audience (your API). It indicates that agridata.ch is 
acting on behalf of an authenticated consumer.

## Contract & consent enforcement

agridata.ch enforces access based on two independent conditions:

- Valid data request (contract): A signed agreement between consumer and provider defining products and purpose.
- Valid producer consent: A producer’s permission linked to a specific data request.

If either condition is missing, agridata.ch blocks access.

# Transfer Modes

Each data product must be configured with exactly one transfer mode. The chosen mode is binding for all requests to 
that product.

The mode defines when and on what basis agridata.ch performs authorization, and what a data provider must implement.

## Mode: Direct UID check

Purpose: For products that are requested with a specific producer UID.

Request parameters evaluated by agridata.ch (additional parameters may be included and will be forwarded to the 
provider without validation): 

- `productId` (required)
- `uid` (required, Producer UID)

Behaviour:
1. agridata.ch checks consent before calling your API.
2. Your API receives the request including `uid` and returns the product data for that UID.

```mermaid
sequenceDiagram
autonumber
participant dataConsumer as Data Consumer
participant agridata as agridata.ch
participant dataProvider as Data Provider

dataConsumer ->> agridata: Request data product
Note over dataConsumer,agridata: Parameters: productId, producer uid
agridata ->> agridata: Check if valid data request between<br>consumer and provider exists
agridata ->> agridata: Check if consent of producer<br>uid is available
alt Consent not available
  agridata ->> dataConsumer: Return forbidden
else Consent available
  agridata ->> dataProvider: Request data product
  Note over agridata,dataProvider: Parameters: productId, producer uid
  dataProvider ->> agridata: Return data product
  agridata ->> dataConsumer: Return data product
end
```

## Mode: Direct BUR check

> ℹ️ Info:  This mode is under active development and not yet available for productive use.

Purpose: For products that are requested with a specific producer BUR.

Request parameters evaluated by agridata.ch (additional parameters may be included and will be forwarded to the 
provider without validation): 

- `productId` (required)
- `bur` (required)
- `date` or `dateFrom` (optional; used for historical data)

Behaviour:
1. agridata.ch checks consent before calling your API.
2. Your API receives the request including `bur` (and optionally `date` / `dateFrom`) and returns the product data 
for that BUR.

```mermaid
sequenceDiagram
autonumber
participant dataConsumer as Data Consumer
participant agridata as agridata.ch
participant dataProvider as Data Provider

dataConsumer ->> agridata: Request data product
Note over dataConsumer,agridata: Parameters: productId, producer bur, date/dateFrom, ...
agridata ->> agridata: Check if valid data request between <br> consumer and provider exists
agridata ->> agridata: Check if currently valid consent for <br>producer bur is available where <br> validFrom of the uid-bur relation<br>is <= date/dateFrom of the request
alt Consent not available
  agridata ->> dataConsumer: Return forbidden
else Consent available
  agridata ->> dataProvider: Request data product
  Note over agridata,dataProvider: Parameters: productId, producer bur, date/dateFrom, ...
  dataProvider ->> agridata: Return data product
  agridata ->> dataConsumer: Return data product
end
```

## Mode: Return-path check without consent context

> ℹ️ Info:  This mode is under active development and not yet available for productive use.

Purpose: For products that are requested without a producer UID/BUR and the provider can build the response 
without knowing the current consent state.

Request parameters evaluated by agridata.ch (additional parameters may be included and will be forwarded to the 
provider without validation): 

- `productId` (required)
- `date` or `dateFrom` (optional)

Behaviour:
1. agridata.ch calls your API first.
2. Your response must declare all UID/BURs contained in the payload via a response header.
3. agridata.ch authorizes the response on the way back using the declared response header.
4. If any declared UID/BUR is not permitted, the entire response is blocked.

```mermaid
sequenceDiagram
autonumber
participant dataConsumer as Data Consumer
participant agridata as agridata.ch
participant dataProvider as Data Provider

dataConsumer ->> agridata: Request data product
Note over dataConsumer,agridata: Parameters: productId, date/dateFrom, ...
agridata ->> agridata: Check if valid data request between<br>consumer and provider exists
agridata ->> dataProvider: Request data product
Note over agridata,dataProvider: Parameters: productId, date/dateFrom, ...
dataProvider ->> agridata: Return data product
Note over dataProvider,agridata: Response must contain corresponding <br> bur/uid numbers as HTTP headers
agridata ->> agridata: Check if currently valid consent for <br>producer burs/uids are available where <br> validFrom of the uid-bur relation<br>is <= date/dateFrom of the request
alt Consent not available
  agridata ->> dataConsumer: Return forbidden
else Consent available
  agridata ->> dataConsumer: Return data product for TVD number
end
```

## Mode: Return-path check with consent context

> ℹ️ Info:  This mode is under active development and not yet available for productive use.

Purpose: For products that are requested without a producer UID/BUR and the provider needs the consent state to 
prepare the response.

Request parameters evaluated by agridata.ch (additional parameters may be included and will be forwarded to the 
provider without validation): 

- `productId` (required)

Behaviour:
1. Before calling your API, agridata.ch computes the permitted UID/BUR list for the request.
2. agridata.ch generates a `traceId` representing this “consent context” and stores the permitted UID/BUR list.
3. agridata.ch calls your API and includes the `traceId`.
4. Your API retrieves the permitted UID/BUR list from agridata.ch using the `traceId` (endpoint details are provided 
during onboarding).
5. Your API builds the response based on the permitted UID/BUR list only.
6. Your response must declare all UID/BURs contained in the payload via a response header.
7. agridata.ch verifies that all declared UID/BURs are within the permitted list.

```mermaid
sequenceDiagram
autonumber
participant dataConsumer as Data Consumer
participant agridata as agridata.ch
participant dataProvider as Data Provider

dataConsumer ->> agridata: Request data product
Note over dataConsumer,agridata: Parameters: productId, date/dateFrom, ...
agridata ->> agridata: Check if valid data request between<br>consumer and provider exists
agridata ->> agridata: Load all currently active uid-bur consent combinations <br> for this data consumer and product where the validFrom<br> of the relation is <= the date/fromDate of the request
agridata ->> agridata: Generate traceId and save list of permitted <br> uid/bur numbers with traceId as key
agridata ->> dataProvider: Request data product
Note over agridata,dataProvider: Parameters: traceId, productId, date/dateFrom, ...
dataProvider ->> agridata: Request permitted uid/bur numbers
Note over agridata,dataProvider: Parameters: traceId
agridata ->> agridata: Load list of permitted uid/bur numbers
agridata ->> dataProvider: Return permitted uid/bur numbers
dataProvider ->> dataProvider: Build response based on <br> the permitted uid/bur numbers
dataProvider ->> agridata: Return data product
Note over dataProvider,agridata: Response must contain corresponding <br> uid/bur numbers as HTTP headers
agridata ->> agridata: Load list of permitted uid/bur numbers
agridata ->> agridata: Verify that only permitted <br> uid/bur numbers are in the response
alt Forbidden uid/bur number(s) in response
  agridata ->> dataConsumer: Return “forbidden”
else Only permitted uid/bur numbers in response
  agridata ->> dataConsumer: Return delta
end
```

# Operator changes (Producer UID ↔ BUR relations)

In agricultural contexts, a BUR can be operated by different Producer UIDs over time. 
agridata.ch assumes that a BUR-based request typically returns the current data for that BUR. Therefore, 
authorization is evaluated against the current operator (current Producer UID) of the requested BUR.

To support historical queries, agridata.ch allows the following optional request parameters:

- `date`: point-in-time query in the past
- `dateFrom`: start date of a historical range query in the past

When a historical time reference is provided, agridata.ch applies a conservative rule for security and simplicity: 
a request is only considered eligible if the referenced time period does not span an operator change. In other words,
 agridata.ch verifies that the BUR was operated by the same Producer UID throughout the relevant period. If an 
 operator change occurred within the requested time range, the BUR is treated as not permitted for that request. 
 This prevents accidental disclosure across operator changes.

# Data protection responsibilities

agridata.ch and the data provider jointly ensure that consumers receive only data for which valid producer consent 
exists.

## Modes: Direct UID check / Direct BUR check
- agridata.ch ensures only authorized requests are forwarded to the provider.
- Data provider ensures the response contains only the requested data (for the given UID or BUR).

## Mode: Return-path check without consent context
- Data provider must declare the correct UID/BUR list in the response header.
- agridata.ch verifies authorization based on that list before returning the response.

## Mode: Return-path check with consent context
- agridata.ch provides the provider with the permitted UID/BUR list for a request.
- Data provider must:
  - use only the permitted UID/BURs to build the response,
  - declare all contained UID/BURs in the response header.
- agridata.ch verifies that all declared UID/BURs are permitted before returning the response.

# 6 Technical limitations

For the return-path modes (with or without consent context), the declared UID/BUR list is transported via an HTTP 
response header.

- By default, reliable processing is guaranteed for response headers up to 8 KB in size.
- If your API returns very large UID/BUR lists in one response, you must ensure your infrastructure (app server, 
proxies, gateways) allows larger header sizes.
