agridata.ch is the foundation for the Swiss agricultural and food sector’s data space. It provides a secure, 
efficient, and trustworthy data transfer service that enables interoperability and supports the once-only principle (data is collected once at the source and reused across participants).

**Key idea:** agridata.ch does not store or process user payload data. Instead, it facilitates consents from data producers and mediates access to the existing APIs of data providers. Data sovereignty remains with producers and providers at all times.

> **Audience:** This document targets technical and semi-technical readers at data providers and data consumers.

---

# Core Principles

- **Trusted data transfer only**  
  agridata.ch acts as a data transfer service between all actors in Switzerland’s agri-food sector.

- **No storage or transformation**
  The platform does not read, manipulate, or persist business data. It only brokers consent and access.

- **Contracts and consents are enforced**  
  Data access is permitted only if:
    - A valid contract exists between data provider and data consumer.
    - Explicit consents from affected data producers (e.g. farmers) are present.
    - Auditability and traceability are ensured.

- **Interoperability & once-only**  
  Providers expose standardized, versioned APIs. Consumers reuse data rather than re-collecting it.
