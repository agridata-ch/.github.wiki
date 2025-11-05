As a data provider, you publish versioned data products behind your own API. agridata.ch never stores or transforms 
payloads. It brokers contracts, producer consents, and authorization. Requests are forwarded to your API only when 
all conditions are met. You retain full data sovereignty.

## Prerequisites & Onboarding

> ℹ️ **Info:**  
> If your organization is interested in an onboarding to agridata.ch, please 
> contact us via the [contact form](https://www.agridata.ch/cms/contact). 

- Agate account (required): Agate is the identity provider used by all agridata.ch participants. Register your 
organization and service in Agate.
    
- Technical account: Expose your API for machine-to-machine access. Configure audience, scopes, and trust for 
agridata.ch.
    
- Product registration: For each data product, provide name, description, addressing model (UID or BUR), 
parameters, and schema documentation (e.g., eCH). Register product metadata with agridata.ch.

## Product & API Design

- Versioned REST API: One stable, documented endpoint per product version (or a clear parameterization per 
 product). Keep older versions accessible during migration windows.
    
- Addressing model: Each product must define whether it is queried per UID and/or per BUR.
    
- Schema transparency: Publish a JSON Schema or equivalent field list (types, units, enumerations).
    
## Identity, Authorization & Token Exchange

- How calls reach you: A consumer calls agridata.ch with an Agate-issued access token. If contracts and 
consents are valid, agridata.ch uses a Token Exchange to obtain a provider-audience token and then calls your API.
    
- What you see: Your API receives a JWT whose aud is your API and whose claims indicate that agridata.ch is 
acting on behalf of a specific consumer and for a specific producer context (UID/BUR). 

## Contract & Consent Enforcement

- agridata.ch blocks calls that lack a valid contract or producer consent. You can rely on this gate.
