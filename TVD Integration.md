This page covers the aspects that are **specific to TVD/Identitas data products** and go beyond the general
[Guide for Data Consumers](./Guide-for-Data-Consumers). The general integration path — a **technical account**
(machine-to-machine) — is described there and is the recommended approach for most consumers.

To test your integration, see [Testing → TVD](./Testing-of-TVD-Integration).

## Access Variants

This section describes the typical situations for accessing **TVD/Identitas** data products through
agridata.ch, and what the **data consumer** and the **application operator** have to do in each. (See
[Roles](./Guide-for-Data-Consumers#roles-data-consumer-and-application-operator) for the distinction between the
two.)

In every situation the same checks apply: agridata.ch only releases data if a valid **data request** exists and
the affected **producers have granted consent**. What differs is how your users or systems authenticate.

### Overview

There are five typical situations:

- **A — Login to the TVD web application:** your employees log in to the TVD application directly.
- **B — Login to a third-party application:** your employees log in to another application that fetches the data
  on your behalf, using their own (end-user) identity.
- **C — Direct API access (M2M):** you access the API directly with a technical account.
- **D — Application operator on behalf of an organization:** a third party runs the application for you, using a
  technical account you provide.
- **E — Manual data delivery (Excel/PDF):** you receive data deliveries from Identitas (e.g. by email).

Cases **C** and **D** use the standard technical-account integration and are documented in the
[Guide for Data Consumers](./Guide-for-Data-Consumers) — see
[Retrieve Data](./Guide-for-Data-Consumers#step-4-retrieve-data) and
[Roles](./Guide-for-Data-Consumers#roles-data-consumer-and-application-operator). The TVD-specific cases
**A**, **B**, and **E** are described below.

### Case A — Login to the TVD web application

Your employees log in to the TVD web application. Identitas has already integrated with agridata.ch: TVD calls its 
own API directly, but for every data access it checks the contract and consent status at agridata.ch 
before serving data.

**What needs to be done:**

- **Data consumer:** complete [onboarding at agridata.ch](./Guide-for-Data-Consumers#step-1-onboarding); a company
  admin authorizes the relevant employees in the TVD application.
- **Application operator:** not applicable — TVD is the application here, and Identitas has implemented the
  integration.

### Case B — Login to a third-party application (end-user login)

Your employees log in to a third-party application via Agate, and that application fetches TVD data on their
behalf. The application calls the agridata.ch API, propagating the **identity of the logged-in user** (OAuth 2.0 
**authorization code** flow).

TVD knows which consumer organization the Agate user belongs to and reports it to agridata.ch. agridata.ch then
checks that a valid data request and the required consents are in place and returns the Identitas data product.

**What needs to be done:**

- **Data consumer:** complete [onboarding at agridata.ch](./Guide-for-Data-Consumers#step-1-onboarding); a company
  admin authorizes the relevant employees in the TVD application.
- **Application operator:** extend the Agate client with the **`agridata-backend`** audience so the user's token
  is accepted by agridata.ch, and integrate the agridata.ch API.

> ℹ️ This end-user login path is specific to TVD/Identitas data products. For other integrations, use the standard
> technical-account approach described in the [Guide for Data Consumers](./Guide-for-Data-Consumers).

### Case E — Manual data delivery (Excel/PDF)

You request data deliveries from Identitas (e.g. by email) and receive them as Excel, PDF or similar. Before every 
delivery Identitas checks at agridata.ch whether a valid contract and the required consents are in place.

**What needs to be done:**

- **Data consumer:** complete [onboarding at agridata.ch](./Guide-for-Data-Consumers#step-1-onboarding).
- **Application operator:** not applicable — there is no separate application.
