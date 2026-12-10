# CAMARA API Design Guide


This document outlines guidelines for API design within the CAMARA project, applicable to all APIs developed under the initiative.

<!-- TOC tocDepth:2..3 chapterDepth:2..3 -->

- [1. Introduction](#1-introduction)
  - [1.1. Conventions](#11-conventions)
  - [1.2. Common Vocabulary and Acronyms](#12-common-vocabulary-and-acronyms)
- [2. Data](#2-data)
  - [2.1. Common Data Types](#21-common-data-types)
  - [2.2. Data Definitions](#22-data-definitions)
  - [2.3. Strictness of Request Body Schemas](#23-strictness-of-request-body-schemas)
- [3. Responses](#3-responses)
  - [3.1. Business-level Outcomes in Successful Responses](#31-business-level-outcomes-in-successful-responses)
  - [3.2. Error Responses](#32-error-responses)
- [4. Pagination, Sorting and Filtering](#4-pagination-sorting-and-filtering)
  - [4.1. Pagination](#41-pagination)
  - [4.2. Sorting](#42-sorting)
  - [4.3. Filtering](#43-filtering)
- [5. OpenAPI Sections](#5-openapi-sections)
  - [5.1. Reserved Words](#51-reserved-words)
  - [5.2. OpenAPI Version](#52-openapi-version)
  - [5.3. Info Object](#53-info-object)
  - [5.4. ExternalDocs Object](#54-externaldocs-object)
  - [5.5. Servers Object](#55-servers-object)
  - [5.6. Tags](#56-tags)
  - [5.7. Paths and Operations](#57-paths-and-operations)
  - [5.8. Components](#58-components)
- [6. Security](#6-security)
  - [6.1. Good Practices for Securing REST APIs](#61-good-practices-for-securing-rest-apis)
  - [6.2. Security Definition](#62-security-definition)
  - [6.3. Expressing Security Requirements](#63-expressing-security-requirements)
  - [6.4. Mandatory Template for `info.description` in CAMARA API](#64-mandatory-template-for-infodescription-in-camara-api)
  - [6.5. POST or GET for Transferring Sensitive or Complex Data](#65-post-or-get-for-transferring-sensitive-or-complex-data)
  - [6.6. Scope Naming](#66-scope-naming)
  - [6.7. Resource Access Restriction](#67-resource-access-restriction)
- [7. Versioning](#7-versioning)
  - [7.1. API Version (OAS `info` Object)](#71-api-version-oas-info-object)
  - [7.2. API Version in URL (OAS `servers` Object)](#72-api-version-in-url-oas-servers-object)
  - [7.3. API Versions Throughout the Release Process](#73-api-versions-throughout-the-release-process)
  - [7.4. Backward and Forward Compatibility](#74-backward-and-forward-compatibility)
- [8. External Documentation](#8-external-documentation)
- [Appendix A (Normative): `info.description` template for when User identification can be from either an access token or explicit identifier](#appendix-a-normative-infodescription-template-for-when-user-identification-can-be-from-either-an-access-token-or-explicit-identifier)
- [Appendix B (Informative): `operationId` and `description` Guidelines for MCP and AI Agent Readiness](#appendix-b-informative-operationid-and-description-guidelines-for-mcp-and-ai-agent-readiness)

<!-- /TOC -->

## 1. Introduction
CAMARA uses the OpenAPI Specification (OAS) to describe its APIs. The following guidelines outline the restrictions and conventions to be followed within the OAS files by all CAMARA APIs.

### 1.1. Conventions
The keywords "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in RFC 2119.

### 1.2. Common Vocabulary and Acronyms

| **Term**       | Description                                                                                                                                                                                                                                                                                                                                         |
|----------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **API**        | Application Programming Interface. It is a rule & specification group (code) that applications follow to communicate between them, used as interface among programs developed with different technologies.                                                                                                                                          |
|**api-name**    | `api-name` is a kebab-case string used to create unique names or values of objects and parameters related to given API. For example, for Device Location Verification API, api-name is `location-verification`.|
| **Body**       | HTTP Message body (If exists) is used to carry the entity data associated with the request or response.                                                                                                    |
| **Camel Case** | It is a kind of define the fields’ compound name or phrases without whitespaces among words. It uses a capital letter at the beginning of each word. There are two different uses:<li>UpperCamelCase: When the first letter of each word is capital.</li><li>lowerCamelCase: Same to that Upper one, but with the first word in lowercase.</li> |
| **Header**     | HTTP Headers allow client and server send additional information joined to the request or response. A request header is divided by name (No case sensitive) followed by a colon and the header value (without line breaks). White spaces on the left hand from the value are ignored.                                                               |
| **HTTP**       | Hypertext Transfer Protocol (HTTP) is a communication protocol that allows the information transfer using files (XHTML, HTML…) in World Wide Web.                                                                                                                                                                                                   |
| **JSON**       | The JavaScript Object Notation (JSON) Data Interchange Format [RFC8259](https://datatracker.ietf.org/doc/html/rfc8259)                                                                                                                                                                                                                              |
| **JWT**        | JSON Web Token (JWT) is an open standard based on JSON [RFC7519](https://datatracker.ietf.org/doc/html/rfc7519)                                                                                                                                                                                                                                 |
| **Kebab-case** | Practice in the words denomination where the hyphen is used to separate words.                                                                                                                                                                                                                                                                      |
| **OAuth2**     | Open Authorization is an open standard that allows simple Authorization flows to be used in websites or applications. [RFC6749](https://datatracker.ietf.org/doc/html/rfc6749)                                                                                                                                                                      |
| **OIDC**       | [OpenId Connect](https://openid.net/specs/openid-connect-core-1_0.html) is standard based on OAuth2 that adds authentication and consent to OAuth2.                                                                                                                                                                                                 |
| **CIBA**       | [Client-Initiated Backchannel Authentication](https://openid.net/specs/openid-client-initiated-backchannel-authentication-core-1_0.html) is a standard based on OIDC that enables API consumers to initiate an authentication.                                                                                                                      |
| **REST**       | Representational State Transfer.                                                                                                                                                                                                                                                                                                                    |
| **TLS**        | Transport Layer Security is a cryptographic protocol that provides secured network communications.                                                                                                                                                                                                                                                  |
| **URI**        | Uniform Resource Identifier.                                                                                                                                                                                                                                                                                                                        |
| **Snake_case** | Practice in the words denomination where the underscore is used to separate words.                                                                                                                                                                                                                                                                  |



## 2. Data

This chapter outlines the common data types and structures used in CAMARA APIs, along with best practices for defining them.

### 2.1. Common Data Types

The aim of this clause is to detail standard data types that will be used over time in all definitions, as long as they satisfy the information that must be covered.

It should be noted
that this point is open to continuous evolution over time through the addition of possible new data structures.
To allow for proper management of this ever-evolving list, an external repository has been defined to that end.
This repository is referenced below.

[Link to Common Data Types documentation repository](../artifacts/common/CAMARA_common.yaml)


### 2.2. Data Definitions

This part captures a detailed description of all the data structures used in the API specification. For each of these data, the specification MUST contain:
- Name of the data object, used to reference it in other sections
- Data type (string, integer, object, etc.)
- If the data type is string, `maxLength` property or `enum` construct MUST be used to constrain values.
  - Note: The `maxLength` requirement applies to all string properties regardless of whether format or pattern is also specified. While pattern may implicitly constrain length, `maxLength` provides a machine-readable upper bound that tools can consume without regex analysis. For properties with a well-defined format (e.g. `uuid`, `date-time`), set `maxLength` to the format's maximum representation length.
- If the data type is string it is RECOMMENDED to use the appropriate modifier property `format` and/or `pattern` whenever possible. The [OpenAPI Initiative Formats Registry](https://spec.openapis.org/registry/format/) contains the list of formats used in OpenAPI specifications.
  - If the format of a string is `date-time`, the following sentence MUST be present in the description: `It must follow [RFC 3339](https://datatracker.ietf.org/doc/html/rfc3339#section-5.6) and must have time zone.`
  - If the format of a string is `duration`, the following sentence MUST be present in the description: `It must follow [RFC 3339](https://datatracker.ietf.org/doc/html/rfc3339#appendix-A) for duration`
    - Note: to avoid known ambiguity issues with duration strings, consider using intervals, which are anchored to a specific start and end date or time. Use of a start date or time string field in combination with the duration string field could help to mitigate ambiguity issues.

- If the data type is object, list of required properties.
- If the data type is array, `maxItems` property MUST be specified.
- If the data type is integer, format (`int32` or `int64`) and range (`minimum` and `maximum` properties) MUST be specified.
  - Numeric schema values (e.g. `minimum`, `maximum`, `default`, `enum` values, examples) MUST be within the 53-bit integer range (-9007199254740991 through 9007199254740991). As noted in the [OpenAPI Format Registry](https://spec.openapis.org/registry/format/int64), values outside this range cause interoperability problems with recipients that parse JSON numbers into double-precision (binary64) representation and may be silently altered. A property whose domain requires values outside the 53-bit range MUST instead be modeled as a `string` with an appropriate `pattern`, as recommended by the registry.
- List of properties within the object data, including:
   - Property name
   - Property description
   - Property type (string, integer, object, etc.)
   - Any other properties required for given type, as indicated above.

The error response structure MUST also be defined following the guidelines in [3.2. Error Responses](#32-error-responses).


#### 2.2.1. Usage of Discriminator

As explained in the OpenAPI documentation [here](https://spec.openapis.org/oas/v3.0.3#discriminator-object) usage of discriminator may
simplify serialization/deserialization process and so reduce resource consumption.

##### Inheritance

The `mappings` section is not mandatory in a discriminator, by default Class Name values are used to populate the property. You can use mappings to restrict usage to a subset of subclasses.
When it's possible, use Object Name as a key in the `mappings` section. This will simplify the work of providers and consumers who use OpenAPI code generators.

``` yaml
    IpAddr:
      type: object
      properties:
        addressType:
            type: string
      required:
         - addressType
      discriminator:
        propertyName: addressType
        mappings:
            - Ipv4Addr: '#/components/schemas/Ipv4Addr'   <-- use Object Name as mapping key to simplify usage
            - Ipv6Addr: '#/components/schemas/Ipv6Addr'

    Ipv4Addr:           <-- Object Name also known as Class Name, used as JsonName by OpenAPI generator
      allOf:            <-- extends IpAddr (no need to define addressType because it's inherited
        - $ref: '#/components/schemas/IpAddr'
        - type: object
          required:
            - address
          properties:
            address:
                type: string
                format: ipv4
        ...

    Ipv6Addr:
      allOf:            <-- extends IpAddr
        - $ref: '#/components/schemas/IpAddr'
        - type: object
          required:
            - address
          properties:
            address:
              type: string
              format: ipv6
        ...
```

##### Polymorphism

To help usage of a CAMARA object from strongly typed languages, prefer to use inheritance than polymorphism. Despite this, if you have to use it apply the following rules:

    - objects containing `oneOf` or `anyOf` section MUST include a discriminator defined by a `propertyName`
    - objects involved in `oneOf` / `anyOf` section MUST include the property designed by `propertyName`

The following sample illustrates this usage.

``` yaml
    IpAddr:
      oneOf:
        - $ref: '#/components/schemas/Ipv6Addr'
        - $ref: '#/components/schemas/Ipv4Addr'
      discriminator:
        propertyName: objectType <-- objectType property MUST be present in the objects referenced in oneOf

    Ipv4Addr: <-- object involved in oneOf MUST include the objectType property
      type: object
      required:
        - objectType
        - address
      properties:
        objectType:
          type: string
        address:
          type: string
          format: ipv4
        ...

    Ipv6Addr: <-- object involved in oneOf MUST include the objectType property
      type: object
      required:
        - objectType
        - address
      properties:
        objectType:
          type: string
        address:
          type: string
          format: ipv6
        ...

```

When IpAddr is used in a payload, the property `objectType` MUST be present to indicate the schema to use:

``` json
{
    "ipAddr": {
        "objectType": "Ipv4Addr",   <-- objectType indicates to use Ipv4Addr to deserialize this IpAddr
        "address": "192.168.1.1",
        ...
    }
}
```


### 2.3. Strictness of Request Body Schemas

CAMARA APIs reject JSON request bodies that contain properties not declared in the API specification. The following rules apply:

- A server MUST reject a request body containing JSON properties not declared in the API specification, at any nesting level. The rejection MUST produce a `400 INVALID_ARGUMENT` response per [3.2. Error Responses](#32-error-responses). The rule is restated to API consumers via the mandatory `info.description` template defined in [Section 3.2.4](#324-request-body-strictness---mandatory-template-for-infodescription-in-camara-api).
- Where a request body schema and all its referenced schemas are free of composition (no `allOf` / `oneOf` / `anyOf`), the specification SHOULD also declare `additionalProperties: false` on the schema so validators can enforce it.
- Under OAS 3.0.3, `additionalProperties: false` does not propagate through `allOf` / `oneOf` / `anyOf`. For composed request body schemas — including any schema referencing composed types from `CAMARA_common.yaml` — the mandatory [Section 3.2.4](#324-request-body-strictness---mandatory-template-for-infodescription-in-camara-api) template is the binding rule.
- The rule applies to CAMARA APIs targeting Commonalities r4.3 and later. APIs targeting earlier Commonalities versions are unaffected.
- The rule applies to JSON request bodies only. Response-side tolerant-reader behaviour is unchanged (see [Section 7.4](#74-backward-and-forward-compatibility)).



## 3. Responses

This chapter covers how CAMARA APIs model responses, including both successful business outcomes and error conditions.

### 3.1. Business-level Outcomes in Successful Responses

#### 3.1.1. Scope and Problem Statement

CAMARA APIs already return negative, partial, or unknown business outcomes under HTTP 2xx and model them in different ways (explicit enums, booleans, nullability, presence/absence rules). This section describes legitimate patterns for such modeling and introduces optional refinements (`contextCode`, `contextMessage`) to improve consistency across APIs.

#### 3.1.2. Core Principles

The following principles apply to modeling business-level outcomes in successful responses:

* HTTP `2xx` status codes indicate that the request was valid and processed; they MAY still represent negative, partial, or unknown business outcomes.
* APIs SHOULD explicitly define and document how business outcomes are represented in successful responses (for example via explicit outcome enums, documented nullability, or documented presence/absence rules), and MUST NOT rely on undocumented inference from missing data.
* APIs MAY add optional context fields to provide additional information about the outcome:
  * `contextCode` — a machine-readable code providing additional context
  * `contextMessage` — a human-readable explanation providing additional context
* These optional context fields are additive and MUST NOT be the only way to interpret the business outcome of a successful response.
* Outcome semantics (success, failure, partial, unknown, not applicable) MUST remain visible via the API's domain-specific response semantics and MUST NOT be moved into `contextCode` or `contextMessage`.
* Well-designed modeling of business-level outcomes in `2xx` responses can reduce the need to define `4xx` responses for otherwise valid requests.

This guidance primarily applies to new APIs and new MAJOR versions; existing APIs may evolve towards it over time (see Section 3.1.5).

#### 3.1.3. Recommended Modeling Pattern

The recommended structural pattern for business-level outcomes consists of:

* A **domain-specific primary outcome field** representing the business result, where needed (for example `status`, `verificationResult`, `availability`). The field name and values are defined by the API based on its domain.
* An **optional `contextCode` field** — a machine-readable code providing additional context about the outcome. Values SHOULD be constrained and documented by the API (OpenAPI enum is recommended). Values may include:
  * CAMARA-wide codes (if defined in future Commonalities releases)
  * API-specific codes following CAMARA conventions (`API_NAME.SPECIFIC_CODE` in SCREAMING_SNAKE_CASE)
  * Provider-specific codes if agreed contractually. Provider-specific codes SHOULD be namespaced to avoid collisions.
* An **optional `contextMessage` field** — a human-readable explanation providing additional context.

**Client interpretation:** `contextCode` and `contextMessage` are supplementary. They MUST NOT be the only way to interpret the business outcome of a successful response. The API specification MUST define how the business outcome is determined from the response payload (for example via explicit outcome enums, documented nullability, or documented presence/absence rules).

Note that:
* The primary outcome field name is API- and domain-specific.
* Not all APIs need to introduce a new primary outcome field; existing fields may already express the outcome clearly.
* The `contextCode` and `contextMessage` names are standardized across APIs that choose to adopt them.

**Legitimate patterns for outcome modeling:**

CAMARA APIs use the following patterns to express business-level outcomes. Both are valid; the choice depends on the API's domain and existing contract:

* **Outcome enum:** Introduce a domain-specific enum field and make further data fields optional or nullable.
* **Nullability/presence rules:** Where compatible, make the data field nullable or optional and document that `null` (or absence) represents unknown/unavailable.

Both patterns MAY use `contextCode`/`contextMessage` to explain why (for example privacy restriction, device not available).

#### 3.1.4. Example

The following examples illustrate both legitimate patterns described in Section 3.1.3. Both use the optional `contextCode`/`contextMessage` fields.

**Outcome enum approach:** The primary outcome field (`result` in this example) is domain-specific and illustrative:

```yaml
components:
  schemas:
    CheckResult:
      type: object
      required:
        - result
      properties:
        result:
          type: string
          description: Domain-specific result of the operation (example).
          enum:
            - POSITIVE_CHECK
            - NEGATIVE_CHECK
            - UNKNOWN
        contextCode:
          type: string
          description: Optional machine-readable code providing additional business context to the result.
          example: COMMON.REGIONAL_PRIVACY_RESTRICTION
        contextMessage:
          type: string
          description: Optional human-readable explanation providing additional business context to the result.
          example: "The requested information could not be disclosed for privacy regulation reasons."
```

An example JSON response body for an HTTP `200` response:

```json
{
  "result": "UNKNOWN",
  "contextCode": "COMMON.REGIONAL_PRIVACY_RESTRICTION",
  "contextMessage": "The requested information could not be disclosed for privacy regulation reasons."
}
```

**Nullability/presence rules approach:** The primary outcome field (`result` in this example) is nullable. When the outcome is unavailable, `result` is `null`:

```yaml
components:
  schemas:
    DataResult:
      type: object
      required:
        - result
      properties:
        result:
          type: object
          nullable: true
          description: The requested data object. Null when the data is unavailable.
          properties:
            value:
              type: string
              description: The data value (domain-specific).
        contextCode:
          type: string
          description: Optional machine-readable code providing additional business context to the result.
          example: COMMON.DEVICE_NOT_AVAILABLE
        contextMessage:
          type: string
          description: Optional human-readable explanation providing additional business context to the result.
          example: "The requested device is currently not available in the network."
```

An example JSON response body for an HTTP `200` response when the data is unavailable:

```json
{
  "result": null,
  "contextCode": "COMMON.DEVICE_NOT_AVAILABLE",
  "contextMessage": "The requested device is currently not available in the network."
}
```

#### 3.1.5. Versioning and Migration Guidance

* New APIs and new MAJOR versions SHOULD follow this guidance.
* Existing stable APIs MAY adopt it in a future MAJOR version where behavior or response semantics would otherwise change.
* Where possible, APIs MAY introduce `contextCode` and `contextMessage` as additive, backward-compatible changes.

#### 3.1.6. Scope of Business-Level Outcome Scenarios

Business-level outcomes in successful responses apply to a specific set of scenarios. This section clarifies which situations fall within scope and which require error responses instead.

**Out of Scope — Use HTTP Error Responses:**

The following scenarios MUST be rejected with appropriate HTTP error codes and MUST NOT be modeled as business-level outcomes in 2xx responses:

* **Request validation failures:** Syntax errors, invalid parameters, missing required fields → `400 INVALID_ARGUMENT` or `400 OUT_OF_RANGE`
* **Authentication failures:** Missing, invalid, or expired credentials → `401 UNAUTHENTICATED`
* **Authorization failures:** Insufficient permissions, forbidden business logic conditions → `403 PERMISSION_DENIED` or `403 {{SPECIFIC_CODE}}`
* **Resource not found:** Non-existent identifiers, missing resources → `404 NOT_FOUND` or `404 IDENTIFIER_NOT_FOUND`
* **State conflicts:** Resource incompatibility, already exists, state mismatch → `409` status
* **Identifier issues:** Missing, unnecessary, or unsupported identifiers in authentication context → `422 MISSING_IDENTIFIER`, `422 UNNECESSARY_IDENTIFIER`
* **Service unavailable for subscriber:** Subscription or segment not supported, not commercially delivered → `422 SERVICE_NOT_APPLICABLE`
* **Service cannot be delivered at all:** Permanent conditions preventing fulfillment, where the request context does not change the outcome → `422 {{SPECIFIC_CODE}}`

**In Scope — May Use HTTP 2xx with Business-Level Outcomes:**

The following scenarios are candidates for HTTP `2xx` responses with business-level outcomes:

* **Service available with degraded precision:** The API can provide a response with lower precision, accuracy, or completeness than the ideal case (e.g., location data with reduced accuracy).
* **Temporary business condition after processing:** The request was processed successfully and its domain outcome can be determined, but the service cannot be provided for the current subject or context at this moment. The response includes valuable information for the API Consumer, and a later retry may produce a different outcome.
* **Empty or out-of-range results:** Resource arrays are empty due to filtering, sorting, or pagination boundaries (e.g., requested page exceeds total pages).
* **Partial data availability:** Only a subset of requested information can be provided due to constraints that may vary over time (e.g., some device properties unavailable, user privacy restrictions).

**Distinction Criteria:**

An outcome scenario qualifies for 2xx modeling if it meets ALL of the following conditions:

* The request is **valid** and has been processed to the point where a domain-level outcome can be determined, even if the requested service cannot be fully delivered for the current subject or context.
* The scenario represents a **temporal or contextual condition** that may change over time, where a retry could yield a different (potentially complete) response.
* The scenario **does not hide a permanent inability** to deliver the service: the API request context does not fundamentally preclude service delivery.
* The scenario is **chargeable** and the API design supports differentiated charging models if required by business alignment. The decision on differentiated charging is outside CAMARA scope and is up to business alignments or other industry forums, but CAMARA API design MUST provide a means to support that alignment.
* The scenario is **agreed within the API initiative** and documented in the API specification so consumers understand the behavior.
* Providing the information poses **no sensitive information, privacy regulation or data minimization risk**.

**Distinction between 2xx Business-Level Outcomes and `503 UNAVAILABLE`:**

The fact that a condition is temporary or that the API Consumer may retry the request later MUST NOT, by itself, determine the HTTP status code.

* A `2xx` response with a business-level outcome MUST be used when the request has been successfully validated and processed to the point where the API can determine the domain outcome, but a business or subject-specific condition prevents complete fulfilment. For example, a device status request may be processed successfully while the device is switched off or disconnected from the network. The response MUST expose the corresponding domain outcome.
* `503 UNAVAILABLE` MUST be used when a temporary technical condition prevents the API from processing the request, or from processing it sufficiently to determine the domain outcome. In this case, the API MUST NOT represent the condition as a business-level outcome. Examples include service maintenance or a temporary failure of an internal dependency.
* A recommendation to retry later MAY apply to both cases, but they are not equivalent: `2xx` indicates that a business outcome has been determined, whereas `503` indicates that the API could not determine that outcome.

**Initial Scenarios:**

The following scenarios are identified as candidates for 2xx business-level outcome modeling:

| Scenario | Applicable Behavior |
|----------|---------------------|
| Business condition where service can be provided with lower precision | 2xx Business-level Outcomes in Successful Responses |
| Business condition where the request has been processed but the service cannot be provided temporarily for the current subject or context | 2xx Business-level Outcomes in Successful Responses |
| Resource Array is empty | 2xx Business-level Outcomes in Successful Responses |
| Pagination Scenario — requested page is out of range (then the returned array is empty) | 2xx Business-level Outcomes in Successful Responses |

**Note:** When in doubt, prefer using appropriate HTTP error codes. The primary goal of this guidance is to improve consistency and predictability across CAMARA APIs while ensuring API consumers can reliably distinguish between request failures and degraded service delivery.

### 3.2. Error Responses

To ensure interoperability, it is crucial to implement error management that strictly adheres to the error codes defined in the HTTP protocol.

An error representation MUST NOT differ from the representation of any resource. A main error message is defined with JSON structure with the following fields:
- A field `status`, which can be identified in the response as a standard code from a list of Hypertext Transfer Protocol (HTTP) response status codes.
- A unique error `code`, which can be identified and traced for more details. It MUST be human-readable; therefore, it MUST NOT be a numeric code. In turn, to achieve a better location of the error, you can reference the value or the field causing it, and include it in the message. The format for this field MUST be `SCREAMING_SNAKE_CASE` (e.g. "INVALID_ARGUMENT").
- A detailed description in `message` - in English language in API specification, it can be changed to other languages in implementation if needed.

All these aforementioned fields are mandatory in Error Responses.
`status` and `code` fields have normative nature, so as their use has to be standardized (see [3.2.1. Standardized use of CAMARA error responses](#321-standardized-use-of-camara-error-responses)). On the other hand, `message` is informative and within this document an example is shown.

The values of the `status` and `code` fields are normative (i.e. they have a set of allowed values), as defined in [CAMARA_common.yaml](../artifacts/common/CAMARA_common.yaml).

An example of JSON error structure is as follows:

```json
{
   "status": 400,
   "code": "INVALID_ARGUMENT",
   "message": "A human-readable description of what the event represents"
}
```

CAMARA APIs document error responses in one of two ways:

- **Reference a common error response.** [CAMARA_common.yaml](../artifacts/common/CAMARA_common.yaml) provides a catalogue of minimal, directly referenceable error responses under `components/responses`; each contains only error codes that every referencing API can return. Subscription and notification specific error responses are provided by [CAMARA_event_common.yaml](../artifacts/common/CAMARA_event_common.yaml). Responses related to subject identification come in two flavours — device (e.g. `DeviceIdentifier422`) and phone number (e.g. `PhoneNumberIdentifier422`) — and APIs reference the flavour matching their subject identifier (see [3.2.2. Error Responses - Device Object/Phone Number](#322-error-responses---device-objectphone-number)).
- **Define the error response locally.** APIs that return API-specific error codes, or a combination of common error codes not covered by the catalogue, define the error response locally: the schema restricts `status` and `code` to exactly the codes the API can return (see the response template in [3.2.2.1. Templates](#3221-templates)), and the `examples` reference the shared error examples provided under `components/examples` of `CAMARA_common.yaml` and `CAMARA_event_common.yaml`, keeping the error documentation consistent across CAMARA APIs. Examples for API-specific error codes are defined inline in the API definition.

In both cases, an API declares only the error codes it can actually return for the given operation. Each common file contains, per HTTP status, an intro comment listing the referenceable response(s) and the example ingredients available for local definitions; the API templates in [artifacts/api-templates](../artifacts/api-templates/) demonstrate both ways.

NOTE: Releases of `CAMARA_common.yaml` up to Commonalities 0.8.0 provided `Generic<status>` error responses bundling all common error codes of an HTTP status. These are deprecated, as they declare error codes that do not apply to every referencing API, and are planned for removal in a future release.

In error handling, different cases must be considered, even at the functional level that it is possible to modify the error message returned to the API consumer. For this error handling, there are two possible alternatives listed below:
- Error handling done with custom policies in the API admin tool.
- Error management performed in a service queried by API.

The essential requirements to consider would be:
- Error handling SHOULD be centralized in a single place.
- Customization of the generated error based on the error content returned by the final core service SHOULD be contemplated.
- Latency SHOULD be minimized in its management.

NOTE: When standardized AuthN/AuthZ flows are used, please refer to [6.2. Security definition](#62-security-definition), the format and content of Error Response for those procedures SHALL follow the guidelines of those standards.

#### 3.2.1. Standardized Use of CAMARA Error Responses

This section aims to provide a common use of the fields `status` and `code` of the `ErrorInfo` object across CAMARA APIs.

- The value of the `status` field is matching the numeric status code of the HTTP response message, e.g. "400".
- The value of the `code` field is matching the numeric error code value, which further details about the HTTP status code.
- The value of the `message` field is a human understandable description.

The `ErrorInfo` object is provided within the HTTP body of the HTTP response message.


In the following, we elaborate on the existing errors. In particular, we identify the different error codes and cluster them into separate tables, depending on their nature:
- i) syntax exceptions
  - The API Consumer has made a request with invalid syntax, and re-sending the same request will always result in the same exception. The API Provider should indicate to the client what modification is required for the request to be resubmitted.

  Examples: `400 - INVALID_ARGUMENT`, `405 - METHOD_NOT_ALLOWED`, etc.
- ii) service exceptions
  - The API Consumer has made a request but the API Provider is currently unable to fulfil it. This can be due to a technical reason (e.g. server or backend failure) or a policy reason (e.g. rate limit reached, monthly allowance exhausted, or a limit held by a resource). The API Provider should indicate to the client if/when the request can be resubmitted and whether any modification is required.

  Examples: `403 - PERMISSION_DENIED`, `422 - SERVICE_NOT_APPLICABLE`, `422 - RESOURCE_LIMIT_VIOLATION`, `429 - QUOTA_EXCEEDED`, `5xx` range, etc.

<font size="3"><span style="color: blue"> Syntax Exceptions </span></font>

| **`status`** |     **`code`**      | **`message` example**                                                 | **Scope/description**                                                                                                           |
|:----------------:|:-----------------------:|---------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------|
|       400        |   `INVALID_ARGUMENT`    | Client specified an invalid argument, request body or query param.  | Generic Syntax Exception                                                                                                        |
|       400        |   `{{SPECIFIC_CODE}}`   | `{{SPECIFIC_CODE_MESSAGE}}`                                         | Specific Syntax Exception regarding a field that is relevant in the context of the API (e.g. format of an amount)               |
|       400        |     `OUT_OF_RANGE`      | Client specified an invalid range.                                  | Specific Syntax Exception used when a given field has a pre-defined range or a invalid filter criteria combination is requested |
|       405        |   `METHOD_NOT_ALLOWED`   | The requested method is not allowed/supported on the target resource.                                         | Invalid HTTP verb used with a given endpoint                                                                                             |
|       406        |     `NOT_ACCEPTABLE`     | The server cannot produce a response matching the content requested by the client through `Accept-*` headers. | API Server does not accept the media type (`Accept-*` header) indicated by API client                                                    |
|       415        | `UNSUPPORTED_MEDIA_TYPE` | The server refuses to accept the request because the payload format is in an unsupported format.              | Payload format of the request is in an unsupported format by the Server. Should not happen                                               |

<font size="3"><span style="color: blue"> Service Exceptions </span></font>

| **`status`** |        **`code`**         | **`message` example**                                                        | **Scope/description**                                                                                                                                                        |
|:----------------:|:-----------------------------:|----------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|       401        |       `UNAUTHENTICATED`       | Request not authenticated due to missing, invalid, or expired credentials. A new authentication is required. | The request cannot be authenticated and a new authentication is required                                                            |
|       403        |   `PERMISSION_DENIED`   | Client does not have sufficient permissions to perform this action. | OAuth2 token access does not have the required scope or when the user fails operational security                                |
|       403        | `INVALID_TOKEN_CONTEXT` | Request body is not consistent with access token.                    | Reflect some inconsistency between information in some field of the API and the related OAuth2 Token. This error SHOULD be used only when the scope of the API allows it to explicitly confirm whether or not the supplied identity matches that bound to the Three-Legged Access Token.                             |
|       403        |      `{{SPECIFIC_CODE}}`      | `{{SPECIFIC_CODE_MESSAGE}}`                                                | Indicate a Business Logic condition that forbids a process not attached to a specific field in the context of the API (e.g QoD session cannot be created for a set of users) |
|       404        |          `NOT_FOUND`          | The specified resource is not found.                                       | Resource is not found                                                                                                                               |
|       404        |     `IDENTIFIER_NOT_FOUND`    | Device identifier not found.                                               | Some identifier cannot be matched to a device                                                                                                                              |
|       404        |      `{{SPECIFIC_CODE}}`      | `{{SPECIFIC_CODE_MESSAGE}}`                                                | Specific situation to highlight the resource/concept not found (e.g. use in device)                                                                                     |
|       409        |        `ABORTED`        | Resource is being modified by another operation. Please wait, and retry if appropriate.      | The resource is undergoing modification by another process                                             |
|       409        |    `ALREADY_EXISTS`     | The resource that a client tried to create already exists.          | Trying to create an existing resource                                                             |
|       409        |       `CONFLICT`        | A specified resource duplicate entry found.                         | Duplication of an existing resource (**This Error Code is DEPRECATED**)                                                        |
|       409        |       `INCOMPATIBLE_STATE`     | The resource is in a state that does not allow the requested operation. | The resource (target or referenced) is in incompatible state for the requested operation. Can be applicable for both:<br><li>Target resource state conflicts (e.g., session not in AVAILABLE state for extension)</li><li>Referenced resource state conflicts (e.g., device already has active session)</li>The message should clarify which resource and required state. |
|       409        |   `{{SPECIFIC_CODE}}`   | `{{SPECIFIC_CODE_MESSAGE}}`                                         | Specific conflict situation that is relevant in the context of the API                                                          |
|       410        |          `GONE`          | Access to the target resource is no longer available.                                                         | Use in notifications flow to allow API Consumer to indicate that its callback is no longer available                                     |
|       412        |  `FAILED_PRECONDITION`   | Request cannot be executed in the current system state.                                                       | Indication by the API Server that the request cannot be processed in current system state                                                |
|       422        |    `UNSUPPORTED_IDENTIFIER`   | The identifier provided is not supported.                                  | None of the provided identifiers is supported by the implementation                                                                                                     |
|       422        |    `UNNECESSARY_IDENTIFIER`   | The device is already identified by the access token.                      | An explicit identifier is provided when a device or phone number has already been identified from the access token                                                            |
|       422        |    `SERVICE_NOT_APPLICABLE`   | The service is not available for the provided identifier.                  | Service not applicable for the provided identifier                                                                                                                          |
|       422        |   `RESOURCE_LIMIT_VIOLATION`   | Fulfilling the request would violate a limit held by the resource.         |  The request cannot be fulfilled because a limit held by the target or referenced resource (e.g. the number of devices agreed for a booking) has been reached, or would be violated if the request were processed. The limit does not change without an explicit action on the resource that will change the state of the resource. It depends on the state of the resource, so it is not a rate or quota limit (see NOTE 4). The message SHOULD clarify which limit was affected. |
|       422        |      `MISSING_IDENTIFIER`     | The device cannot be identified.                                           | An identifier is not included in the request and the device or phone number identification cannot be derived from the access token                                       |
|       422        |      `{{SPECIFIC_CODE}}`      | `{{SPECIFIC_CODE_MESSAGE}}`                                                | Any semantic condition associated to business logic, specifically related to a field or data structure                                                                   |
|       429        |       `QUOTA_EXCEEDED`        | Consumer quota exceeded.                                                     | Request is rejected because the API Consumer has exhausted a quota agreed with the API Provider for its use of the API or service over a defined period (e.g. a monthly allowance). It can be evaluated without knowledge of the state of any specific resource, e.g. by the API gateway, and the request can succeed again once the period renews. It MUST NOT be used for limits held by a resource (see RESOURCE_LIMIT_VIOLATION).        |
|       429        |      `TOO_MANY_REQUESTS`      | Rate limit reached.                                                        | Access to the API has been temporarily blocked due to rate or spike arrest limits being reached                                                                                                                    |
|       500        |        `INTERNAL`        | Unknown server error. Typically a server bug.                                                                 | Problem in Server side. Regular Server Exception                                                                                         |
|       501        |    `NOT_IMPLEMENTED`     | This functionality is not implemented yet.                                                                    | Service not implemented. The use of this code SHOULD be avoided as far as possible to get the objective to reach aligned implementations |
|       502        |      `BAD_GATEWAY`       | An upstream internal service cannot be reached.                                                               | Internal routing problem in the Server side that blocks to manage the service properly                                                   |
|       503        |      `UNAVAILABLE`       | Service Unavailable.                                                                                          | Service is not available. Temporary situation usually related to maintenance process in the server side. It represents a temporary technical condition preventing the API from processing the request, or from processing it sufficiently to determine a business-level outcome.                                |
|       504        |        `TIMEOUT`         | Request timeout exceeded.                                                                                     | API Server Timeout                                                                                                                       |

> _NOTE 1: When no login has been performed or no authentication has been assigned, a non-descriptive generic error will always be returned in all cases, an `UNAUTHENTICATED` 401 “Request not authenticated due to missing, invalid, or expired credentials.” is returned, whatever the reason._

> _NOTE 2: A {{SPECIFIC_CODE}}, unless it may have traversal scope (i.e. re-usable among different APIs), SHALL follow this scheme for a specific API: {{API_NAME}}.{{SPECIFIC_CODE}}_

> _NOTE 3: Meaning of {{API_NAME}}.{{SPECIFIC_CODE}}. The double curly brackets '{{..}}' represent a placeholder to be replaced with the real values for the exception. `API_NAME` is the value of [`api-name`](#551-api-name) in `SCREAMING_SNAKE_CASE` format while `SPECIFIC_CODE` represents the value agreed for a given API error case scenario, in `SCREAMING_SNAKE_CASE` format as well (e.g. CARRIER_BILLING.PAYMENT_DENIED)._

> _NOTE 4: Limit-related errors. 429 applies to limits on the API Consumer's use of the API or service over a period of time (`TOO_MANY_REQUESTS` for request rate or spike arrest; `QUOTA_EXCEEDED` for an agreed allowance such as a monthly quota). These can be evaluated without knowledge of the state of a specific resource, e.g. by the API gateway, and the request can succeed after the period renews. Limits held by a resource that the request operates on (e.g. the number of devices agreed for a booking) MUST NOT use 429. Use `422 RESOURCE_LIMIT_VIOLATION` when the request would violate such a limit, and `409 INCOMPATIBLE_STATE` when the resource is in a lifecycle state that does not allow the operation._

**Mandatory Errors** to be **documented in CAMARA API Spec YAML** are the following:

- For event subscriptions APIs, the ones defined in Event Subscription section of [CAMARA API Event Subscription and Notification Guide](/documentation/CAMARA-API-Event-Subscription-and-Notification-Guide.md)
- For event notifications flow, the ones defined in Event Notification section of [CAMARA API Event Subscription and Notification Guide](/documentation/CAMARA-API-Event-Subscription-and-Notification-Guide.md)
- For the rest of APIs:
  - Error status 401
  - Error status 403

NOTE:
The documentation of non-mandatory error statuses defined in section 3.2.1 depends on the specific considerations and design of the given API.
 - Error statuses 400, 404, 409, 422, 429: These error statuses SHOULD be documented based on the API design and the functionality involved. Subprojects evaluate the relevance and necessity of including these statuses in API specifications.
 - Error statuses 405, 406, 410, 412, 415, and 5xx: These error statuses are not documented by default in the API specification. However, they SHOULD be included if there is a relevant use case that justifies their documentation.
   - Special Consideration for error 501 NOT IMPLEMENTED to indicate optional endpoint:
     - The use of optional endpoints is discouraged in order to have aligned implementations
     - Only for exceptions where an optional endpoint can not be avoided and defining it in separate, atomic API is not possible - error status 501 SHOULD be documented as a valid response

#### 3.2.2. Error Responses - Device Object/Phone Number

This section provides guidelines for error responses related to the `Device` object or `phoneNumber` field.

The Following table compiles the guidelines to be adopted:

| **Case #** | **Description**                                                            | **Error status** |         **Error code**         | **Message example**                                      |
|:----------:|:---------------------------------------------------------------------------|:----------------:|:------------------------------:|:---------------------------------------------------------|
|     0      | The request body does not comply with the schema                           |       400        |        INVALID_ARGUMENT        | Request body does not comply with the schema.            |
|     1      | None of the provided identifiers is supported by the implementation |       422        |     UNSUPPORTED_IDENTIFIER     | The identifier provided is not supported.                                 |
|     2      | Some identifier cannot be matched to a device                              |       404        |      IDENTIFIER_NOT_FOUND      | The identifier is not found.                             |
|     3      | An explicit identifier is provided when a device or phone number has already been identified from the access token |       422        |     UNNECESSARY_IDENTIFIER      | The device is already identified by the access token. |
|     4      | Service not applicable for the provided identifier                         |       422        |     SERVICE_NOT_APPLICABLE     | The service is not available for the provided identifier. |
|     5      | An identifier is not included in the request and the device or phone number identification cannot be derived from the access token |       422       |      MISSING_IDENTIFIER      | The device cannot be identified. |

`CAMARA_common.yaml` provides these cases as directly referenceable error responses: `IdentifierNotFound404` (case 2), and the subject-flavoured `DeviceIdentifier422` / `PhoneNumberIdentifier422` (cases 1, 3, 4, 5 — the phone number flavour omits `UNSUPPORTED_IDENTIFIER`, which does not apply to a single identifier type). The corresponding examples under `components/examples` come in `_DEVICE` and `_PHONE_NUMBER` wording variants for the identifier codes, so that the message wording matches the subject type.

**NOTE:**
The `Device` object defined in [CAMARA_common.yaml](/artifacts/common/CAMARA_common.yaml) allows the API consumer to provide more than one device identifier. This is to allow the API consumer to provide additional information to a given API provider that might be useful for their implementation of the API, or to different API providers who might prefer different identifier types, or might not support all possible device identifiers.

Where an API consumer provides more than one device identifier, it is RECOMMENDED that the API provider include in the response a single device identifier (from those provided) which they are using to fulfil the API. This would apply even if the device identifiers do not all match the same device, as the API provider does not perform any logic to validate/correlate that the indicated device identifiers match the same device.

A `DeviceResponse` object is defined for this purpose, but is not mandatory to be used by any API. Where it is used, the API provider MUST indicate in responses which device identifier has been selected when multiple device identifiers were provided, and MAY also include this information when only a single device identifier has been provided. In all cases, the API provider MUST NOT respond with an identifier that was not originally provided by the API consumer.

An error MUST NOT be returned when the supplied device identifiers do not match to prevent the API consumer correlating identifiers for a given end user that they may not otherwise know. It is the responsibility of the API consumer to ensure that the identifiers they are using are associated with the same device. If they are unable to do that, only a single identifier SHOULD be provided to the API provider.

##### 3.2.2.1. Templates

##### Response template

This template applies to error responses which are defined locally in the API definition (i.e. not referenced from the common files). A response will group all examples for the same operation and status code. Schema is common for all errors: the `allOf` combines the generic `ErrorInfo` schema with a local restriction of `status` and `code` to the values the API can return for this response.

```yaml
description: |
  The examples section includes the list of subcases for this status error code to be implemented. In each example `status` and `code` are normative for the specific error case. `message` MAY be adjusted or localized by the implementation.
headers:
  {{response_headers}}
content:
  application/json:
    schema:
      allOf:
        - $ref: "../common/CAMARA_common.yaml#/components/schemas/ErrorInfo"
        - type: object
          properties:
            status:
              enum:
                - <status>
            code:
              enum:
                - <code1>
                - <code2>
    examples:
      {{case_1}}:
        $ref: "../common/CAMARA_common.yaml#/components/examples/{{case_1}}"
      {{case_2}}:
        $ref: "#/components/examples/{{case_2}}"
```

Examples for common error codes are referenced from `components/examples` of `CAMARA_common.yaml` (or `CAMARA_event_common.yaml` for subscription-specific codes), as shown for `{{case_1}}`. For identifier-related codes, the example variant matching the API's subject type (`_DEVICE` or `_PHONE_NUMBER`) is referenced. Only examples for API-specific error codes are defined locally, as shown for `{{case_2}}`.

##### Examples template

For API-specific error codes, one case will be needed per error case scenario, following this template:

```yaml
components:
  examples:
    {{case_N}}:
      summary: {{Description}}
      description: {{informative description}}
      value:
        status: {{Error status}}
        code: {{Error code}}
        message: {{Message example}}
```

#### 3.2.3. Error Responses - Mandatory Template for `info.description` in CAMARA API

The following template MUST be used as part of the API documentation in the `info.description` property of the CAMARA API specification to provide a common reference for API Consumers, API Developers and API Providers about not documented error responses in case they are supported by a given API implementation.

```md
# Additional CAMARA error responses

The list of error codes in this API specification is not exhaustive. Therefore the API specification MAY not document some non-mandatory error statuses as indicated in `CAMARA API Design Guide`.

Please refer to the `CAMARA_common.yaml` of the Commonalities Release associated to this API version for a complete list of error responses. The applicable Commonalities Release can be identified from the `x-camara-commonalities` field, the changelog and the metadata of the released API version.

As a specific rule, error `501 - NOT_IMPLEMENTED` can be only a possible error response if it is explicitly documented in the API.

```


#### 3.2.4. Request Body Strictness - Mandatory Template for `info.description` in CAMARA API

The following template MUST be used as part of the API documentation in the `info.description` property of the CAMARA API specification to declare that the API rejects undeclared JSON properties in request bodies. See [Section 2.3](#23-strictness-of-request-body-schemas) for the underlying rule.

```md
# Request body strictness

This API rejects requests with JSON request bodies that contain properties not declared in this specification, at any nesting level. Unknown properties result in a `400 INVALID_ARGUMENT` response.

```



## 4. Pagination, Sorting and Filtering

Exposing a resource collection through a single URI can cause applications to fetch large amounts of data when only a subset of the information is required. For example, suppose a client application needs to find all orders with a cost greater than a specific value. You could retrieve all orders from the /orders URI and then filter these orders on the client side. This process is highly inefficient. It wastes network bandwidth and processing power on the server hosting the web API.
To alleviate the above-mentioned issues and concerns, Pagination, Sorting and Filtering MAY optionally be supported by the API provider. The Following subsections apply when such functionality is supported.

### 4.1. Pagination


Services MAY return collections as a partial set due to performance or security constraints. All elements MUST be identified and arranged consistently across all pages — the same query with the same parameters must return the same ordering. Pagination MAY be enabled by default on the server side to mitigate denial-of-service and similar threats.

#### 4.1.1. Query Parameters
Services MUST accept the following query parameters on all list endpoints where pagination is supported:
- `page` (integer, default: 1, minimum: 1) The requested page number. Pages are 1-indexed. Values below 1 MUST be rejected with `400 INVALID_ARGUMENT` error.
- `perPage`  (integer, default: 20, minimum: 1, maximum: 100) Number of resources to return per page. Values outside the allowed range MUST be rejected with `400 INVALID_ARGUMENT` error. Servers MAY enforce a lower maximum for specific endpoints.

#### 4.1.2. Request Headers
No pagination-specific request headers are required. Pagination is controlled entirely via query parameters.

#### 4.1.3. Response Body

In paginated response the `pagination` object MUST always be present; `totalCount` and `totalPages` MAY be omitted only where a full count query is prohibitively expensive — this MUST be documented per endpoint.

The example below defines a paginated response schema named `ResourceList`, which includes an `items` array and a required `pagination` object. The `Pagination` schema is defined in the [CAMARA_common.yaml](/artifacts/common/CAMARA_common.yaml) artifact.

```yaml
ResourceList:
  type: object
  required:
    - items
    - pagination
  properties:
    items:
      type: array
      items:
        $ref: "#/components/schemas/Resource"
    pagination:
      $ref: "../common/CAMARA_common.yaml#/components/schemas/Pagination"
```

#### 4.1.4. Response Headers

Services MAY return the following headers on all paginated `200` responses:

**`X-Total-Count`**
Total number of items in the collection matching the current query, after filters are applied. Mirrors `pagination.totalCount` in the body.

**`X-Total-Pages`**
Total number of pages. Mirrors `pagination.totalPages` in the body.

**`Link`**
Navigation links per [RFC 8288](https://www.rfc-editor.org/rfc/rfc8288). MUST include only the rels applicable to the current position (`first`, `prev`, `next`, `last`). All original filter and sort query parameters MUST be preserved in Link URLs.
```
Link: <https://api.example.com/v1/resources?page=1&perPage=20>; rel="first",
      <https://api.example.com/v1/resources?page=2&perPage=20>; rel="prev",
      <https://api.example.com/v1/resources?page=4&perPage=20>; rel="next",
      <https://api.example.com/v1/resources?page=5&perPage=20>; rel="last"
```


#### 4.1.5 HTTP Status Codes

| Code | When to use |
|---|---|
| `200 OK` | All paginated responses, including empty result sets and out-of-range pages. The response body is always a complete, valid answer to the request. |
| `400 INVALID_ARGUMENT` | Malformed pagination input: `page` or `perPage` violating type or range constraints (`page=-1`, `perPage=abc`, `perPage=999`). |


Both empty result sets and out-of-range page requests MUST return `200` with an empty `items` array. The `pagination` object MUST still be present and accurate so the API Client can self-correct.

```json
// Request: GET /resources?page=50&perPage=20  (totalPages = 5)
// HTTP 200 OK
{
  "items": [],
  "pagination": {
    "page": 50,
    "perPage": 20,
    "totalCount": 87,
    "totalPages": 5,

  }
}
```

NOTE: The client receives all information needed to detect the out-of-range condition (`page > totalPages`) and redirect to the last valid page


### 4.2. Sorting

Sorting the result of a query on a resource collection is based on two main parameters:

- `orderBy`: it contains the names of the attributes on which the sort is performed, with comma separated if there is more than one criteria.
  - When sorting is performed only based in one attribute it is allowed to not use and document this query param up to WG decision, clearly indicating within `order` query param on which attribute the sorting is based.
  - When sorting is perfomed based on several attributes, it is REQUIRED the use of this query param.
- `order`: sorting can be done in ascendent or descentent order.
  - To specify which sort criteria, it is needed to use "asc" or "desc" as query value.
  - Default value is agreed within CAMARA Subproject, as every API may have their own particularities/use cases.
  - When sorting is perfomed based on several attributes, `order` logic is performed based on the first attribute indicated within `orderBy` query param.

NOTE: Services MUST accept and use these parameters when sorting is supported. If a parameter is not supported, the service SHOULD return an error message.

For example, The list of orders is retrieved, sorted by rating, reviews and name with descending criteria.

```http
https://api.mycompany.com/v1/orders?orderBy=rating,reviews,name&order=desc
```

### 4.3. Filtering

Filtering consists of restricting the number of resources queried by specifying some attributes and their expected values. When filtering is supported, it is possible to filter a collection of multiple attributes at the same time and allow multiple values for a filtered attribute.

Next, it is specified how it should be used according to the filtering based on the type of data being searched for: a number or a date and the type of operation.

NOTE: Services MAY not support all attributes for filtering.  In case a query includes an attribute for which filtering is not supported, it MAY be ignored by the service.

#### 4.3.1. Filtering Security Considerations

As filtering may reveal sensitive information, privacy and security constraints have to be considered when defining query parameters, e.g. it SHOULD NOT be possible to filter using personal information (such as name, phone number or IP address).

#### 4.3.2. Filtering Operations

| **Operation**     | 	Numbers                     | 	Dates                                        |
|-------------------|------------------------------|-----------------------------------------------|
| Equal             | `GET .../?amount=807.24`	    | `GET .../?executionDate=2024-02-05T09:38:24Z` |
| Greater or equal	 | `GET .../?amount.gte=807.24` | `GET.../?executionDate.gte=2018-05-30`        |
| Strictly greater  | `GET .../?amount.gt=807.24`  | `GET.../?executionDate.gt=2018-05-30`         |
| smaller or equal	 | `GET .../?amount.lte=807.24` | `GET.../?executionDate.lte=2018-05-30`        |
| Strictly smaller  | `GET .../?amount.lt=807.24`  | `GET.../?executionDate.lt=2018-05-30`         |

And according to the filtering based on string and enums data, being searched for:

| **Operation** |	**Strings/enums** |
| ----- | ----- |
| equal | `GET .../?type=mobile` |
| non equal | `GET .../?type!=mobile` |
| Contains | `GET .../?type=~str` |

For boolean parameters the filter can be set for True or False value:

| **Operation** | 	**Booleans**    |
|---------------|-----------------------|
| True          | `GET .../?boolAttr=true`  |
| False         | `GET .../?boolAttr=false` |

**Additional rules**:
- The operator "`&`" is evaluated as an AND between different attributes.
- A Query Param (attribute) can contain one or n values separated by "`,`".
- For operations on numeric, date or enumerated fields, the parameters with the suffixes `.(gte|gt|lte|lt)$` need to be defined, which SHOULD be used as comparators for “greater—equal to, greater than, smaller—equal to, smaller than” respectively. Only the parameters needed for given field SHOULD be defined e.g., with `.gte` and `.lte` suffixes only.

**Examples**:
- <u>Equals</u>: to search devices with a particular operating system and version or type:
  - `GET /device?os=ios&version=17.0.1`
  - `GET /device?type=apple,android`
    - Search for several values separating them by "`,`".
- <u>Inclusion</u>: if we already have a filter that searches for "equal" and we want to provide it with the possibility of searching for "inclusion", we must include the character "~"
  - `GET /device?version=17.0.1`
    - Search for the exact version "17.0.1"
  - `GET /device?version=~17.0`
    - Look for version strings that include "17.0"
- <u>Greater than / less than</u>: new attributes need to be created with the suffixes `.(gte|gt|lte|lt)$` and included in `get` operation :

```yaml
paths:
  /users:
    get:
      parameters:
        - $ref: "#/components/parameters/StartCreationDate"
        - $ref: "#/components/parameters/AfterCreationDate"
        - $ref: "#/components/parameters/EndCreationDate"
        - $ref: "#/components/parameters/BeforeCreationDate"
    #...
components:
  parameters:
    StartCreationDate:   #<-- component name
      in: query
      name: creationDate.gte    <-- query attribute for "greater - equal to" comparison
      required: false
      schema:
        format: date-time
        type: string
    AfterCreationDate:
      in: query
      name: creationDate.gt
      required: false
      schema:
        format: date-time
        type: string
    EndCreationDate:
      in: query
      name: creationDate.lte
      required: false
      schema:
        format: date-time
        type: string
    BeforeCreationDate:
      in: query
      name: creationDate.lt
      required: false
      schema:
        format: date-time
        type: string
```

Then the parameters can be included in the query:
  - `GET /users?creationDate.gte=2021-01-01T00:00:00`
    - Find users with creationDate starting from 2021
  - `GET /users?creationDate.lt=2022-01-01T00:00:00`
    - Find users with creationDate before 2022
  - `GET /users?creationDate.gte=2020-01-01T00:00:00&creationDate.lte=2021-12-31T23:59:59`
    - Search for users created between 2020 and 2021



## 5. OpenAPI Sections

### 5.1. Reserved Words
To avoid issues with implementation using Open API generators reserved words MUST NOT be used in the following parts of an API specification:
- Path and operation names
- Path or query parameter names
- Request and response body property names
- Security schemes
- Component names
- OperationIds

A reserved word is one whose usage is reserved by any of the following Open API generators:
- [Python Flask](https://openapi-generator.tech/docs/generators/python-flask/#reserved-words)
- [OpenAPI Generator (Java)](https://openapi-generator.tech/docs/generators/java/#reserved-words)
- [OpenAPI Generator (Go)](https://openapi-generator.tech/docs/generators/go/#reserved-words)
- [OpenAPI Generator (Kotlin)](https://openapi-generator.tech/docs/generators/kotlin/#reserved-words)
- [OpenAPI Generator (Swift5)](https://openapi-generator.tech/docs/generators/swift5#reserved-words)


### 5.2. OpenAPI Version
The API functionalities MUST be implemented following the specifications of the [OpenAPI version 3.0.3](https://spec.openapis.org/oas/v3.0.3) using `api-name` as the filename and the `.yaml` or `.json` file extension.

### 5.3. Info Object

The `info` object MUST contain the properties described below.

Example `info` object along with brief explanations for each of the mandatory fields:

```yaml
info:
  # title without "API" in it, e.g. "Number Verification"
  title: Number Verification
  # description explaining the API, part of the API documentation
  # including mandatory text for "Authorization and authentication"
  # including mandatory text for "Additional CAMARA error responses"
  # including mandatory text for "Request body strictness"


  description: |
    This API allows to verify that the provided mobile phone number is the one used in the device. It
    verifies that the user is using a device with the same mobile phone number as it is declared.
    ### Authorization and authentication
    CAMARA guidelines defines a set of authorization flows ...
  # API version - Aligned to SemVer 2.0 according to CAMARA versioning guidelines
  version: 1.0.1
  # Name of the license and a URL to the license description
  license:
    name: Apache 2.0
    url: https://www.apache.org/licenses/LICENSE-2.0.html
  # CAMARA Commonalities version
  x-camara-commonalities: 0.7.0
```

#### 5.3.1. Title
`title` field describes the API shortly. The title SHALL NOT include the term "API" in it.

#### 5.3.2. Description
`description`field: There are no special restrictions specified in CAMARA for the documentation explaining API.
[CommonMark syntax](https://spec.commonmark.org/) MAY be used for rich text representation.
It is NOT RECOMMENDED to link images outside of the Github API repository, since changes to these images may be outside of the control of repository maintainers. Images SHOULD be preferably hosted within the API repository within the `documentation/API_documentation/resources` folder.

```markdown
![API Diagram](https://raw.githubusercontent.com/camaraproject/{apiRepository}/main/documentation/API_documentation/resources/diagram.png)
```

Some sections are REQUIRED, as defined in [Section 3.2.3](#323-error-responses---mandatory-template-for-infodescription-in-camara-api), [Section 3.2.4](#324-request-body-strictness---mandatory-template-for-infodescription-in-camara-api), [Section 6.4](#64-mandatory-template-for-infodescription-in-camara-api)
 or [Appendix A](#appendix-a-normative-infodescription-template-for-when-user-identification-can-be-from-either-an-access-token-or-explicit-identifier).

#### 5.3.3. Version
`version` field: APIs SHALL use the [versioning-format](https://lf-camaraproject.atlassian.net/wiki/x/3yLe) as specified by the release management working group.

#### 5.3.4. Terms of Service
`termsOfService` SHALL NOT be included. API providers may add this content when documenting their APIs.

#### 5.3.5. Contact Information
`contact` information SHALL NOT be included. API providers may add this content when documenting their APIs.

#### 5.3.6. License
The `license` object SHALL include the following fields:
```
license
  name: Apache 2.0
  url: https://www.apache.org/licenses/LICENSE-2.0.html
```

#### 5.3.7. Extension Field
The API SHALL specify the Commonalities release version they are compliant to, by including the `x-camara-commonalities` extension field. The value is the full version string of the Commonalities release used by the API, as stored in `VERSION.yaml` at the corresponding Commonalities release tag (e.g. `0.7.0` for a public release, or `0.7.0-rc.1` for a pre-release).

### 5.4. ExternalDocs Object
The `externalDocs` object SHALL have the following content:

```yaml
externalDocs:
  description: Product documentation at CAMARA
  url: https://github.com/camaraproject/{apiRepository}
  # {apiRepository} MUST be replaced by the CAMARA API Repository name where the API specification is hosted.
```


### 5.5. Servers Object

The `servers` object SHALL have the following content:

```yaml
servers:
  # apiRoot variable and the fixed base path containing <api-name> and <api-version> as defined below
  - url: {apiRoot}/<api-name>/<api-version>
    variables:
      apiRoot:
        default: http://localhost:9091
        description: API root, defined by the service provider, e.g. `api.example.com` or `api.example.com/somepath`
```

If more than one server object instance is listed, the `servers[*].url` property of each instance MUST have the same string for the `api-name` and `api-version`' in respective instance.

#### 5.5.1. api-name

`api-name` is what is specified as the base path, prior to the API version, in the `servers[*].url` property.

For the below example, the api-name would be `location-verification`.

```
 /location-verification/v1
```
`api-name` is a kebab-case string used to create unique names or values of objects and parameters related to given API.


#### 5.5.2. api-version

`api-version` SHALL be same as the `version` field in the `info` object and follow the rules defined in [7.2. API version in URL (OAS servers object)](#72-api-version-in-url-oas-servers-object).

For the below example, the api-version would be `v1`.

```
 /location-verification/v1
```

### 5.6. Tags
Global `tags` object MUST be defined if tags are used for API operations.

### 5.7. Paths and Operations

#### 5.7.1. Paths

Paths contain the exposed resources.
Paths MUST be "human-readable" to facilitate identification of the offered resources.  Using lowercase words and hyphenation (kebab-case) helps to achieve this best practice. For example: `/customer-segments`.

The paths at the business entity level SHOULD be nouns in plural form.
Verb paths SHOULD be used for action resources to differentiate from an actual resource creation. For example: `retrieve-location`.
Resources MUST NOT contain the method name.


##### Resource hierarchy
Hierarchy could be introduced with the concepts of entity and sub-entity:
- **Entity**: it is understood as enough relevant business objects to be identified as a product. An API defines a single entity.
- **Sub-entity**: it is understood as a business object that by itself has no business relevance. It is an object hierarchically related to an entity.

To make the hierarchy, the following aspects MUST be applied:
- Two levels of hierarchy SHOULD NOT be exceeded and SHOULD NOT be more than eight resources (6–8).

- Resources defined through paths establish a hierarchical relationship with each other:
  - `/<entity>`<br>
   `/<entity>/{<entityId>}`<br>
   `/<entity>/{<entityId>}/<subEntity>`<br>
   `/<entity>/{<entityId>}/<subEntity>/{<subEntityId>}`

The attribute MUST be identifying itself, it is not enough with "{id}":
```
    Incorrect: /users/{id}/documents/{documentId}
    Correct: /users/{userId}/documents/{documentId}
```

Reason is that if this resource is "extended" in the future and includes other identifiers, we would not know which of the entities the "{id}" parameter refers to.

It is RECOMMENDED that the identifier have a similar morphology on all endpoints. For example, “`xxxxId`”, where xxx is the name of the entity, it references:
   - ```/users/{userId}```
   - ```/accounts/{accountId}```
   - ```/vehicles/{vehicleId}```
   - ```/users/{userId}/vehicles/{vehicleId}```

#### 5.7.2. Operations
A resource has multiple operations identified by HTTP Verbs: `GET`, `PUT`, `POST`, `PATCH`, `DELETE`.

Summary MUST be defined on each operation.
Functionality methods MUST have a description.

Allowed content type ("application/json", "text/xml") SHOULD be defined.


OperationIds are defined in lowerCamelCase: For example: `helloWorld`.

#### 5.7.3. Tags

`tags` object for each API operation is OPTIONAL - Title Case is the RECOMMENDED style for tag names.


#### 5.7.4. Parameters

Parameter names are defined in lowerCamelCase: For example: `sessionId`.

All parameters MUST have a description.
All properties within the object MUST have a description.

#### 5.7.5. Request Bodies

All `requestBody` attributes MUST have a description. They can follow one of the two structures below:

**Case A:** The request body structure is explicitly detailed. This is typically used when the request body is not reusable across different operations.

```yaml
requestBody:
  description: <description>
  content:
    application/json:
      schema:
        $ref: "#/components/schemas/<schema-name>"
  required: true
```

**Case B:** The request body structure is referenced from a schema in `components.requestBodies`. This is usually the case when the request body is reusable across different operations.

```yaml
requestBody:
  $ref: '#/components/requestBodies/<schema-name>'
```

`GET` and `DELETE` HTTP methods MUST NOT accept a 'requestBody' attribute.


#### 5.7.6. Responses

All response objects MUST have a description. They typically consist of two parts:

- **Success response codes:** Their structure is explicitly detailed.
- **Error response codes:** Their structure is referenced to a schema in `components.responses`.

```yaml
responses:
  "2xx":
    description: <description>
    headers:
      x-correlator:
        $ref: "#/components/headers/x-correlator"
    content:
      application/json:
        schema:
          $ref: "#/components/schemas/<success-reponse-schema-name>"
  "4xx":
    $ref: "#/components/responses/<4xx-schema-name>"
  "5xx":
    $ref: "#/components/responses/<5xx-schema-name>"
```

##### 5.7.6.1 Asynchronous responses

An asynchronous response is not truly an event. An event is something that may occur once or multiple times, and it is the occurrence of that event that carries the main information. In contrast, an asynchronous response represents meta-information delivered in the same format as a synchronous response and happens exactly once.

This is the rationale for not using the [CAMARA CloudEvents-based model for event notification](./CAMARA-API-Event-Subscription-and-Notification-Guide.md#3-event-notification) in such scenarios. Instead, it is recommended to use the same response model as in an analogous synchronous scenario. In this context, when an API request initiates an asynchronous process, the server SHOULD respond with the HTTP status code `202 Accepted`. This code indicates that the request has been accepted for processing, but the processing has not been completed yet. The actual response or final result will be delivered asynchronously to the client via the callback URL (sink).

For this case, it is advisable to use the concepts of `sink` and `sinkCredential`, which represent the callback URL and its associated security configuration, respectively, within the API request design. This ensures alignment with CAMARA specifications. These concepts follow the same design rules as the [CAMARA Instance-based (Implicit) Subscription](./CAMARA-API-Event-Subscription-and-Notification-Guide.md#21-instance-based-implicit-subscription) model.


When a response schema or field is an array, a `description` property MUST be provided in the `items` object.


**Case A:** Response is an array

```yaml
components:
  schemas:
    <success-reponse-schema-name>:
      type: array
      items:
        type: string
        description: <description>
```

### 5.8. Components

Common definitions in the global components section

#### 5.8.1. Schemas

UpperCamelCase SHOULD be used for schema names.
All properties within the object MUST have a description.

#### 5.8.2. Responses
UpperCamelCase SHOULD be used for response names.
All properties within the object MUST have a description.

#### 5.8.3. Parameters
Parameter names are defined in lowerCamelCase: For example: `sessionId`.

All parameters MUST have a description.
All properties within the object MUST have a description.

#### 5.8.4. Request Bodies
UpperCamelCase SHOULD be used for request body names.
All properties within the object MUST have a description.

#### 5.8.5. Headers

Special requirements related to HTTP headers.

##### x-correlator Header

To enable standardized request observability and traceability across end-to-end processes, Service APIs MUST support the x-correlator header for tracking purposes. API consumers are encouraged to use the functionality. The table below captures these headers.

| Name           | Description                                   | Schema          | Location         | Required by API Consumer | Required in OAS Definition | 	Example                              |
|----------------|-----------------------------------------------|----------------------|------------------|--------------------------|----------------------------|----------------------------------------|
| `x-correlator` | 	Service correlator to make E2E observability | `type: string`  `pattern: ^[a-zA-Z0-9-_:;.\/<>{}]{0,256}$`     | Request / Response | No                       | Yes                        | 	b4333c46-49c0-4f62-80d7-f0ef930f1c46 |

When the API Consumer includes a non-empty `x-correlator` header in the request, the API Provider MUST echo this value in the response. If the `x-correlator` header is not included in the request, it is OPTIONAL for the API Provider to include it in the response with any valid value. It is RECOMMENDED to use UUID format for values.

In notification scenarios (i.e., POST request sent towards the listener indicated by `sink` address),
the use of the `x-correlator` is supported for the same aim as well.
When the API request includes the `x-correlator` header,
it is RECOMMENDED for the listener to include it in the response with the same value as was used in the request.
Otherwise, it is OPTIONAL to include the `x-correlator` header in the response with any valid value.

When an API client provides an `x-correlator` value not matching the pattern, error `400 - INVALID_ARGUMENT` MUST be returned.

NOTE: HTTP headers are case-insensitive. The use of the naming `x-correlator` is a guideline to align the format across CAMARA APIs.


##### Pagination Headers
As documented in [4.1.4. Response Headers](#414-response-headers)  `X-Total-Count`, `X-Total-Pages` and `Link` MAY be added to paginated response

```yaml
headers:
  X-Total-Count:
    required: false
    schema:
      $ref: "#/components/schemas/TotalCount"
  X-Total-Pages:
    required: false
    schema:
      $ref: "#/components/schemas/TotalPages"
  Link:
    required: false
    description: |
      Navigation links following RFC 8288.
      Example:
        Link: <https://api.example.com/v1/resources?page=1&perPage=20>; rel="first",
               <https://api.example.com/v1/resources?page=2&perPage=20>; rel="prev",
               <https://api.example.com/v1/resources?page=4&perPage=20>; rel="next",
               <https://api.example.com/v1/resources?page=5&perPage=20>; rel="last"
    schema:
      type: string
```

##### Content-Type Header - clarification

The character set supported MUST only be UTF-8. The [JSON Data Interchange Format (RFC 8259)](https://datatracker.ietf.org/doc/html/rfc8259#section-8.1) states the following

```
JSON text exchanged between systems that are not part of a closed
ecosystem MUST be encoded using UTF-8 [RFC3629].

Previous specifications of JSON have not required the use of UTF-8
when transmitting JSON text.  However, the vast majority of JSON-
based software implementations have chosen to use the UTF-8 encoding,
to the extent that it is the only encoding that achieves
interoperability.
```

Implementers MAY include the UTF-8 character set in the Content-Type header value, for example, "`application/json; charset=utf-8`". However, the preferred format is to specify only the MIME type, such as "`application/json`". Regardless, the interpretation of the MIME type as UTF-8 is mandatory, even when only "`application/json`" is provided.

#### 5.8.6. Security Schemes

[Security schemes](https://spec.openapis.org/oas/v3.0.3#security-scheme-object) express security in OpenAPI.
Security can be expressed for the API as a whole or for each endpoint.

As specified in [Use of openIdConnect for securitySchemes](https://github.com/camaraproject/IdentityAndConsentManagement/blob/r4.2/documentation/CAMARA-API-access-and-user-consent.md#use-of-openidconnect-for-securityschemes), all CAMARA OpenAPI files MUST include the following scheme definition, with an adapted `openIdConnectUrl` in its components section. The schema definition is repeated in this document for illustration purposes, the correct format must be extracted from the link above.

```yaml
components:
  securitySchemes:
    openId:
      type: openIdConnect
      openIdConnectUrl: https://example.com/.well-known/openid-configuration
```

The key of the security scheme is arbitrary in OAS, but convention in CAMARA is to name it `openId`.

## 6. Security

### 6.1. Good Practices for Securing REST APIs

The following points can serve as a checklist to design the security mechanism of the REST APIs.

1. **HTTPS must always be used**.

   TLS ensures the confidentiality and integrity of the transported data and provides a way to authenticate the server.
   - With HTTP/2 or HTTP/3, performance improvements can be achieved due to better optimization and multiplexing of requests.
   - If HTTP 1.1 is used, usage of _TCP persistent connections_ is RECOMMENDED to achieve comparable performance.

2. **Authentication and authorization**

   CAMARA follows the OAuth2 paradigm that separates authentication and authorization from API access.
   This separation of concerns lets the API implementation focus on its own logic once the access token has been validated.

   CAMARA uses the authentication and authorization protocols and flows as described in the released version of the [CAMARA Security and Interoperability Profile](https://github.com/camaraproject/IdentityAndConsentManagement/blob/r4.2/documentation/CAMARA-Security-Interoperability.md).
   
   The access token is created by the API Provider's Authorization Server to be consumed by the API Provider's API endpoint.

   As described in [Appendix A (Normative): `info.description` template for when User identification can be from either an access token or explicit identifier](#appendix-a-normative-infodescription-template-for-when-user-identification-can-be-from-either-an-access-token-or-explicit-identifier), a three-legged access token is associated with Personally Identifiable Information (PII).

   If the access token is self-contained then the three-legged access token contains PII and the confidentiality of that PII must be protected.
   The confidentiality of the PII in a self-contained access token may be protected by, for example, the API Provider's authorization server encrypting the PII for the API Provider's API endpoint.
   
3. **Input parameter validation**

  Validate the request parameters as the first step before they reach the application logic.
Implement strong validation checks and immediately reject the request if validation fails.
In the API response, provide relevant error message.
This includes rejecting unknown JSON properties in request bodies at any nesting level (see [Section 2.3](#23-strictness-of-request-body-schemas) and [Section 3.2.4](#324-request-body-strictness---mandatory-template-for-infodescription-in-camara-api)).

4. **Sensitive information must not be exposed in the URLs**

Usernames, passwords, session tokens, and API keys SHOULD NOT appear in the URL, as this can be captured in web server logs, making them easily exploitable.
See section [6.5. POST or GET for transferring sensitive or complex data](#65-post-or-get-for-transferring-sensitive-or-complex-data).

For further guidance, please refer to the [OWASP API Security Project](https://owasp.org/www-project-api-security/). This resource offers comprehensive insights and best practices for securing APIs against common vulnerabilities and threats.

### 6.2. Security Definition

In general, all APIs MUST be secured to ensure who has access to what and for what purpose.
CAMARA uses OIDC and CIBA for authentication and consent collection and to determine whether the user has,
e.g. opted out of some API access.

The [Camara Security and Interoperability Profile](https://github.com/camaraproject/IdentityAndConsentManagement/blob/r4.2/documentation/CAMARA-Security-Interoperability.md#purpose) defines that a single purpose is encoded in the list of scope values. The purpose values are defined by W3C Data Privacy Vocabulary as indicated in the [Profile](https://github.com/camaraproject/IdentityAndConsentManagement/blob/r4.2/documentation/CAMARA-Security-Interoperability.md#purpose-as-a-scope).

### 6.3. Expressing Security Requirements

Security requirements of an API are expressed in OpenAPI through [Security Requirement Objects](https://spec.openapis.org/oas/v3.0.3#security-requirement-object).

The following is an example of how to use the `openId` security scheme defined above as described in [Use of security property](https://github.com/camaraproject/IdentityAndConsentManagement/blob/r4.2/documentation/CAMARA-API-access-and-user-consent.md#use-of-security-property):

```yaml
paths:
  {path}:
    {method}:
      ...
      security:
        - openId:
            - {scope}
```

The name `openId` MUST be same as defined in the `components.securitySchemes` section - see [5.8.6. Security schemes](#586-security-schemes).


### 6.4. Mandatory Template for `info.description` in CAMARA API

The documentation template available in [CAMARA API Specification - Authorization and authentication common guidelines](https://github.com/camaraproject/IdentityAndConsentManagement/blob/r4.2/documentation/CAMARA-API-access-and-user-consent.md#mandatory-template-for-infodescription-in-camara-api-specs) MUST be used as part of the authorization and authentication API documentation in the `info.description` property of the CAMARA API specification.

### 6.5. POST or GET for Transferring Sensitive or Complex Data

Using the GET operation to pass sensitive data potentially embeds this information in the URL
if contained in query or path parameters.
For example, this information can remain in browser history, could be visible to anyone who can read the URL,
or could be logged by elements along the route such as gateways and load balancers.
This increases the risk that the sensitive data may be acquired by unauthorised third parties.
Using HTTPS does not solve this vulnerability,
as the TLS termination points are not necessarily the same as the API endpoints themselves.

The classification of data tagged as sensitive SHOULD be assessed for each API project, but might include the following examples:
-  phone number (MSISDN) MUST be cautiously handled as it is not solely about the number itself, but also knowing something about what transactions are being processed for that customer
-  localisation information (such as latitude & longitude) associated with a device identifier as it allows the device, and hence customer, location to be known
-  physical device identifiers, such as IP addresses, MAC addresses or IMEI

In such cases, it is RECOMMENDED to use one of the following methods to transfer the sensitive data:
- When using `GET`, transfer the data using headers, which are not routinely logged or cached
- Use `POST` instead of `GET`, with the sensitive data being embedded in the request body which, again, is not routinely logged or cached

When the `POST` method is used:
- the resource in the path MUST be a verb (e.g. `retrieve-location` and not `location`) to differentiate from an actual resource creation
- the request body itself MUST be a JSON object and MUST be `required`, even if all properties are optional

It is also fine to use POST instead of GET:
- to bypass technical limitations, such as URL character limits (if longer than 4k characters) or passing complex objects in the request
- for operations where the response SHOULD NOT be kept cached, such as anti-fraud verifications or data that can change asynchronously (such as status information)

### 6.6. Scope Naming

To correctly define the scopes, when creating them, the following recommendations SHOULD be taken:
- **Appropriate granularity** - scopes SHOULD be granular enough to match the types of resources and permissions you want to grant
- **Use a common nomenclature for all resources** - scopes MUST be descriptive names and that there is no conflict between the different resources
- **Use the kebab-case nomenclature** to define API names, resources, and scope permissions
- **Use ":" a separator** between API name, protected resources, event-types and grant-levels for consistency

#### 6.6.1. APIs Which Do Not Deal with Explicit Subscriptions

Regarding scope naming for APIs, which do not deal with explicit subscriptions, the guidelines are:

* Define a scope per API operation with the structure:
```
    api-name:[resource:]action
```
where

* `api-name` is the API name specified as the base path, prior to the API version, in the `servers[*].url` property. For example, from `/location-verification/v1`, it would be `location-verification`.

* `resource` is OPTIONAL. For APIs with several `paths`, it MAY include the resource in the path. For example, from `/qod/v1/sessions/{sessionId}`, it would be `sessions`.

* `action`: There are two cases:
  - For POST operations with a verb, it will be the verb. For example, from `POST /location-verification/v1/verify`, it would be `verify`.
    - For endpoints designed as POST but with underlying logic retrieving information, a CRUD action `read` MAY be added. However, if it is a path with a single operation, and it is not expected to have more operations on it, the CRUD action is not necessary.
  - For CRUD operations on a resource in paths, it will be one of:
    - `create`: For operations creating the resource, typically `POST`.
    - `read`: For operations accessing to details of the resource, typically `GET`.
    - `update`: For operations modifying the resource, typically `PUT` or `PATCH`.
    - `delete`: For operations removing the resource, typically `DELETE`.
    - `write` : For operations creating or modifying the resource, when differentiation between `create` and `update` is not needed.

* Eventually we MAY need to add a level to the scope, such as `api-name:[resource:]action[:detail]`, to deal with cases when only a set of parameters/information has to be allowed to be returned. Guidelines should be enhanced when those cases happen.


##### Examples

| API                   | path          | method | scope                                             |
|-----------------------|---------------|--------|---------------------------------------------------|
| location-verification | /verify       | POST   | `location-verification:verify`                    |
| qod                   | /sessions     | POST   | `qod:sessions:create`, or<br>`qod:sessions:write` |
| qod                   | /qos-profiles | GET    | `qod:qos-profiles:read`                           |


#### 6.6.2. API-level Scopes (Sometimes Referred to as Wildcard Scopes in CAMARA)

The decision on the API-level scopes was made within the [Identity and Consent Management Working Group](https://github.com/camaraproject/IdentityAndConsentManagement) and is documented in the design guidelines to ensure the completeness of this document.
The scopes will always be those defined in the API specification YAML files. Thus, a scope would only provide access to all endpoints and resources of an API if it is explicitly defined in the API specification YAML file and agreed in the corresponding API Subproject.

### 6.7. Resource Access Restriction

In some CAMARA APIs there are functions to create resource (via POST) and then later query them via id and/or list (with GET) or delete them (via DELETE). For example we have sessions, payments, subscriptions, etc..

For the GET and DELETE operations we MUST restrict the resource(s) targeted depending on the information provided in the request. Basically we consider 2 filters:
* API client (`client_id`)
* access token

| Operation |  3-legged access token is used | 2-legged access token is used |
|-----------|--------------------------------|-------------------------------|
| GET/{id} | - The resource queried MUST have been created for the end user associated with the access token. <br> - The resource queried MUST have been created by the same API client given in the access token. | - The resource queried MUST have been created by the same API client given in the access token. |
| GET/ | - Return all resource(s) created by the API consumer that are associated with both the end user identified by the access token and the same API client given in the access token. | - Return all resource(s) created by the same API client given in the access token. |
| DELETE/{id} | - The resource to be deleted MUST have been created for the end user associated with the access token. <br> - The resource to be deleted MUST have been created by the same API client given in the access token. | - The resource to be deleted MUST have been created by the same API client given in the access token. |

## 7. Versioning

Versioning is a practice by which, when a change occurs in the API, a new version of that API is created.

API versions use a numbering scheme in the format: `x.y.z`

* x, y and z are numbers corresponding to MAJOR, MINOR and PATCH versions.
* MAJOR, MINOR and PATCH refer to the types of changes made to an API through its evolution.
* Depending on the change type, the corresponding number is incremented.
* This is defined in the [Semantic Versioning 2.0.0 (semver.org)](https://semver.org/) standard.

### 7.1. API Version (OAS `info` Object)

The API version is defined in the `version` field (in the `info` object) of the OAS definition file of an API.

```yaml
info:
  title: Number Verification
  description: text describing the API
  version: 2.2.0
  #...
```

In line with Semantic Versioning 2.0.0, the API with MAJOR.MINOR.PATCH version number, increments as follows:

1. The MAJOR version when an incompatible / breaking API change is introduced
2. The MINOR version when functionality is added that is backwards compatible
3. The PATCH version when backward compatible bugs are fixed

For more details on MAJOR, MINOR and PATCH versions, and how to evolve API versions, please see [API versioning](https://lf-camaraproject.atlassian.net/wiki/x/3yLe) in the CAMARA wiki.

It is RECOMMENDED to avoid breaking backward compatibility unless strictly necessary: new versions SHOULD be backwards compatible with previous versions. More information on how to avoid breaking changes can be found below.

### 7.2. API Version in URL (OAS `servers` Object)

The OAS file also defines the API version used in the URL of the API (in the `servers` object).

The API version in the `url` field only includes the "x" (MAJOR version) number of the API version as follows:

```yaml
servers:
    url: {apiRoot}/qod/v2
```

---

IMPORTANT: CAMARA public APIs with x=0 (`v0.y.z`) MUST use both the MAJOR and the MINOR version numbers separated by a dot (".") in the API version in the `url` field: `v0.y`.

---

```yaml
servers:
    url: {apiRoot}/number-verification/v0.3
```

This allows for both test and commercial usage of initial API versions as they are evolving rapidly, e.g. `/qod/v0.10alpha1`, `/qod/v0.10rc1`, or `/qod/v0.10`. However, it SHOULD be acknowledged that any initial API version may change.

### 7.3. API Versions Throughout the Release Process

A given API will go through various intermediate and public versions during its life cycle:
* intermediate versions are created during API version development, indicated by alpha and release-candidate version extensions
* various public versions may be created due to updates to a published API

Overall, during its life cycle, an API can have any of the following versions:

* work-in-progress (`wip`) API versions used during the development of an API before the first pre-release or in between pre-releases. Such API versions cannot be released and are not usable by API consumers.
* alpha (`x.y.z-alpha.m`) API versions (with extensions) for CAMARA internal API rapid development purposes
* release-candidate (`x.y.z-rc.n`) API versions (with extensions) for CAMARA internal API release bug fixing purposes
* public (`x.y.z`) API versions for usage in commercial contexts. These API versions only have API version number x.y.z (semver 2.0), no extension. Public APIs can have one of two maturity states (used in release management):
  * initial - indicating that the API is still not fully stable (x=0)
  * stable - indicate that the API has reached a certain level of maturity (x>0)

The following table gives the values of the API version (Info object) and the API version in the URL as used in the different API version types created during the API release process. For public API versions, this information is also dependent on whether it is an initial (x=0) or a stable public API version (x>0).

| API version type  |  API version  | initial (x=0) API version in URL | stable (x>0) API version in URL | API version can be released |
|-------------------|:-------------:|:--------------------------------:|:-------------------------------:|:---------------------------:|
| work-in-progress  |      wip      |               vwip               |              vwip               |             No              |
| alpha             | x.y.z-alpha.m |            v0.yalpham            |            vxalpham             | Yes (internal pre-release)  |
| release-candidate |   x.y.z-rc.n  |             v0.yrcn              |              vxrcn              | Yes (internal pre-release)  |
| public            |     x.y.z     |               v0.y               |               vx                |             Yes             |

The version in the URL is a shorthand of the API version. However, both v0.y.z-rc.1 and v0.y.z+1-rc.1 would be shortened to v0.yrc1 and, for x>0, both vx.y1.z1.0-rc.2 and vx.y2.z2-rc.2 would be shortened to vxrc2.

To avoid such clashes of the version in the URL, both alpha and release-candidate (rc) version extension numbers need to be numbered consecutively across the whole life cycle of an API, including its PATCH versions.

For example, in the life cycle of a (MAJOR) version 1 of an API, alpha and rc extension numbers will evolve as follows:

| API Version | v1.0.0-alpha.1 | v1.0.0-alpha.2 | v1.0.0-rc.1 | v1.0.0-rc.2 | v1.0.0 | v1.1.0-alpha.3 | v1.1.0-rc.3 | v1.1.0
| :---: | :---: | :---: | :--: | :--: | :--: | :--: | :--: | :--:
| **in URL**  | /v1alpha1 | /v1alpha2 | /v1rc1 | /v1rc2 | /v1 | /v1alpha3 | /v1rc3 | /v1

A precedence example of API versions throughout the full API life cycle is:

* 1.0.0 < 2.0.0 < 2.1.0 < 2.1.1 < 3.0.0 < 3.0.1 (public versions only)
* 0.1.0 < 0.2.0-alpha.1 < 0.2.0-alpha.2 < 0.2.0-rc.1 < 0.2.0 (initial public version)
* 0.2.0 < 0.2.1-alpha.3 < 0.2.1-rc.2 < 0.2.1-rc.3 < 0.2.1 (patch (maintenance) update of initial public version)
* 0.2.1 < 1.0.0-alpha.1 < 1.0.0-rc.1 < 1.0.0 (stable public version)
* 1.0.0 < 1.1.0-alpha.2 < 1.1.0-alpha.3 < 1.1.0-rc.2 < 1.1.0-rc.3 < 1.1.0 (minor update of stable public version)
* 1.1.0 < 1.2.0-alpha.4 < 1.2.0-rc.4 < 1.2.0-rc.5 < 1.2.0 (minor update of stable public version)
* 1.2.0 < 2.0.0-alpha.1 < 2.0.0-alpha.2 < 2.0.0-rc.1 < 2.0.0-rc.2 < 2.0.0 (major update of stable public version)

For more information, please see [API versioning](https://lf-camaraproject.atlassian.net/wiki/x/3yLe) in the Release Management project wiki.

### 7.4. Backward and Forward Compatibility

Avoid breaking backward compatibility, unless strictly necessary, means that new versions SHOULD be compatible with previous versions.

Bearing in mind that APIs are continually evolving and certain operations will no longer be supported, the following considerations must be taken into account:

- Agree to discontinue an API version with consumers.
- Establish the obsolescence of the API in a reasonable period (6 months).
- Monitor the use of deprecated APIs.
- Remove deprecated APIs documentation.
- Never start using already deprecated APIs.

Types of modification:

- Not all API changes have an impact on API consumers. These are referred to as backward compatible changes.
- In case of such changes, the update produces a new API version that increases the MINOR or PATCH version number.
- The update can be deployed transparently as it does not change the endpoint of the API which only contains the MAJOR version number which has not changed, and all previously existing behaviour shall be the same.
- API consumers shall be notified of the new version availability so that they can take it into account.

Backward compatible changes to an API that **DO NOT** affect consumers:

- Adding a new endpoint
- Adding new operations on a resource (`PUT`, `POST`, ...).
- Adding optional input parameters to requests on existing resources. For example, adding a new filter parameter in a GET on a collection of resources.
- Changing an input parameter from mandatory to optional. For example: when creating a resource, a property of said resource that was previously mandatory becomes optional.
- Adding new properties in the representation of a resource returned by the server. For example, adding a new age field to a Person resource, which originally was made up of nationality and name.

Breaking changes to an API that **DO** affect consumers:

- Deleting operations or actions on a resource. For example:  POST requests on a resource are no longer accepted.
- Adding new mandatory input parameters. For example: now, to register a resource, a new `required` field must be sent in the body of the request.

- Modifying or removing an endpoint (breaks existing queries)
- Changing input parameters from optional to mandatory. For example: when creating a Person resource, the age field, which was previously optional, is now mandatory.
- Modifying or removing a mandatory parameter in existing operations (resource verbs). For example, when consulting a resource, a certain field is no longer returned. Another example: a field that was previously a string is now numeric.
- Modifying or adding new responses to existing operations. For example: creating a resource can return a 412 response code.

When adding or tightening schema constraints such as `maxLength`, `maxItems`, `minimum`, or `maximum` on an already published API, the compatibility impact MUST be assessed against the previous public API contract. The change can be treated as backward-compatible when it only makes an already intended or domain-limited constraint machine-readable and does not restrict well-behaving clients; if it newly rejects previously valid requests, narrows the responses that clients could validly receive, or requires new client behavior such as pagination, it is a breaking change. The API change should clearly communicate what changed, why it changed, and why well-behaving clients are not restricted when the change is classified as a clarification.

Compatibility management:

To ensure this compatibility, the following guidelines MUST be applied.

**As API provider**:
- Never change an endpoint name; instead, add a new one and mark the original one for deprecation in a MINOR change and remove it in a later MAJOR change (see semver FAQ entry: https://semver.org/#how-should-i-handle-deprecating-functionality)
- If possible, do the same for attributes
- New fields should always be added as optional.
- Postel's Law: “<em>Be conservative in what you do, be liberal in what you accept from others</em>”. Apply at the value level (e.g. accepting recoverable value formats) and to field deprecation — when you have input fields that need to be removed, mark them as unused so they can be ignored. This principle does not apply to acceptance of undeclared JSON properties in request bodies, which is governed by [Section 2.3](#23-strictness-of-request-body-schemas) and [Section 3.2.4](#324-request-body-strictness---mandatory-template-for-infodescription-in-camara-api).
- Do not change the field’s semantics.
- Do not change the field’s order.
- Do not change the validation rules of the request fields to more restrictive ones. Exception: adopting `additionalProperties: false` on a request body schema, or adding the mandatory [Section 3.2.4](#324-request-body-strictness---mandatory-template-for-infodescription-in-camara-api) template to an existing API, is not considered a breaking change — clients sending undeclared properties were never compliant with the specification. RECOMMEND a minor version bump:
  - Non-stable APIs (version < v1.0): minor bump (e.g. v0.x → v0.x+1).
  - Stable APIs (version ≥ v1.0): minor bump (e.g. v1.x → v1.x+1). The URL major version is unchanged.

  Adding a required request body parameter, or removing an existing one, remains a major-version event independent of this rule.
- If you use collections that can be returned with no content, then answer with an empty collection and not null.
- Layout pagination support from the start.

Make the information available:
- provide access to the new API version definition file (via a link or dedicated endpoint)
- if possible, do the same to get the currently implemented API version definition file

**As API consumer**:
- Tolerant reader: if it does not recognize a field when faced with a response from a service, do not process it, but record it through the log (or resend it if applicable).
- Ignore fields with null values.
- Variable order rule: DO NOT rely on the order in which data appears in responses from the JSON service, unless the service explicitly specifies it.
- Clients MUST NOT transmit personally identifiable information (PII) parameters in the URL. If necessary, use headers.


## 8. External Documentation

- [OpenAPI Version 3.0 Guide](https://swagger.io/docs/specification/v3_0/basic-structure/)


## Appendix A (Normative): `info.description` template for when User identification can be from either an access token or explicit identifier

When an API requires a User (as defined by the [ICM Glossary](https://github.com/camaraproject/IdentityAndConsentManagement/blob/r4.2/documentation/CAMARA-API-access-and-user-consent.md#glossary-of-terms-and-concepts)) to be identified in order to get access to that User's data (as Resource Owner), the User can be identified in one of two ways:
- If the access token is a Three-Legged Access Token, then the User will already have been associated with that token by the API provider, which in turn may be identified from the physical device that calls the `/authorize` endpoint for the OIDC authorisation code flow, or from the `login_hint` parameter of the OIDC CIBA flow (which can be a device IP, phone number or operator token). The `sub` claim of the ID token returned with the access token will confirm that an association with the User has been made, although this will not identify the User directly given that the `sub` will not be a globally unique identifier nor contain PII as per the [CAMARA Security and Interoperability Profile](https://github.com/camaraproject/IdentityAndConsentManagement/blob/r4.2/documentation/CAMARA-Security-Interoperability.md#id-token-sub-claim) requirements.
- If the access token is a Two-Legged Access Token, no User is associated with the token, and hence an explicit identifier MUST be provided. This is typically either a `Device` object named `device`, or a `PhoneNumber` string named `phoneNumber`. Both of these schema are defined in the [CAMARA_common.yaml](/artifacts/common/CAMARA_common.yaml) artifact. In both cases, it is the User that is being identified, although the `device` identifier allows this indirectly by identifying an active physical device.

If an API provider issues Three-Legged Access Tokens for use with the API, the following error may occur:
- **Both a Three-Legged Access Token and an explicit User identifier (device or phone number) are provided by the API consumer.**

  Whilst it might be considered harmless to proceed if both identify the same User, returning an error only when the two do not match would allow the API consumer to confirm the identity of the User associated with the access token, which they might otherwise not know. Although this functionality is supported by some APIs (e.g. Number Verification, KYC Match), for others it may exceed the scope consented to by the User.

  If the API scope DOES NOT allow explicit confirmation as to whether the identifiers match, a `422 UNNECESSARY_IDENTIFIER` error MUST be returned whether the identifiers match or not.

  If the API scope DOES allow explicit confirmation as to whether the identifiers match, a `403 INVALID_TOKEN_CONTEXT` error MUST be returned if the identifiers do not match and the mismatch is not indicated using some other mechanism (e.g. as an explicit field in the API response body).

If an API provider issues Two-Legged Access Tokens for use with the API, the following error may occur:
- **Neither a Three-legged Access Token nor an explicit User identifier (device or phone number) are provided by the API consumer.**

  One or other MUST be provided to identify the User.

  In this case, a `422 MISSING_IDENTIFIER` error code MUST be returned, indicating that the API provider cannot identify the User from the provided information.

The documentation template below is RECOMMENDED to be used as part of the `info.description` API documentation to explain to the API consumer how the pattern works.

This template is applicable to CAMARA APIs which:
- require the User (i.e. Resource Owner) to be identified; and
- may have implementations which accept Two-Legged Access Tokens; and
- do NOT allow the API to confirm whether or not the optional User identifier (`device` or `phoneNumber`) matches that associated with the Three-Legged Access Token

The template SHOULD be customised for each API using it by deleting one of the options where marked by (*)

```md
# Identifying the [ device | phone number ](*) from the access token

This API requires the API consumer to identify a [ device | phone number ](*) as the subject of the API as follows:
- When the API is invoked using a two-legged access token, the subject will be identified from the optional [`device` object | `phoneNumber` field](*), which therefore MUST be provided.
- When a three-legged access token is used however, this optional identifier MUST NOT be provided, as the subject will be uniquely identified from the access token.

This approach simplifies API usage for API consumers using a three-legged access token to invoke the API by relying on the information that is associated with the access token and was identified during the authentication process.

## Error handling:

- If the subject cannot be identified from the access token and the optional [`device` object | `phoneNumber` field](*) is not included in the request, then the server will return an error with the `422 MISSING_IDENTIFIER` error code.

- If the subject can be identified from the access token and the optional [`device` object | `phoneNumber` field](*) is also included in the request, then the server will return an error with the `422 UNNECESSARY_IDENTIFIER` error code. This will be the case even if the same [ device | phone number ](*) is identified by these two methods, as the server is unable to make this comparison.
```

## Appendix B (Informative): `operationId` and `description` Guidelines for MCP and AI Agent Readiness

This appendix is the outcome of the CAMARA MCP Enablement Program – Phase 0. It extends the naming and documentation rules in [5.7.2](#572-operations) and [2.2](#22-data-definitions) with additional, targeted constraints to ensure CAMARA API operations can be reliably selected and invoked by automated consumers, including AI agents and **Model Context Protocol (MCP)** tool-selection pipelines. These consumers rely on the operation object itself — not the top-level `info.description` — to understand what an operation does, when to use it, and how to invoke it correctly.
Note: Although this appendix is informative, it uses RFC 2119 keywords (MUST, SHOULD, MAY) to indicate the intended normative strength of each rule if and when it is promoted into the main body of this document.

### B.1. `operationId` Naming Rules

While [5.7.2](#572-operations) requires `operationId` to use lowerCamelCase when present, it does not mandate its presence. Since `operationId` is frequently used by tooling and automated systems as the primary handle to select and invoke an operation — and an operation without one generally cannot be used by such consumers — the following rules apply, beginning with an explicit presence requirement:

- `operationId` MUST be present on every operation.
- `operationId` MUST be in lowerCamelCase format and MUST NOT exceed 64 characters in length. This ensures compatibility with most code generators and vendor tooling limits. (These requirements are formally expressed by the regular expression: `^[a-z][a-zA-Z0-9]{0,63}$`.)
- `operationId` MUST follow the shape `<verb><Noun>[<Qualifier>]`, for example:
  - `createSession` (verb + noun)
  - `getDeviceLocation` (verb + compound noun)
  - `deleteSessionById` (verb + noun + qualifier)

  The `<Noun>` represents the core resource, entity, or concept being acted upon — and MAY be a compound noun (e.g., `DeviceLocation`, `UserProfile`) formed from multiple domain terms.

  The `<Qualifier>` is optional and SHOULD primarily serve to disambiguate two operations that would otherwise share the same `<verb><Noun>`, or to make the operation's scope explicit (e.g., `retrieveSessionsByDevice`). When the qualifier disambiguates on an identifying parameter, it SHOULD take the form `By<Param>` (e.g., `deleteSessionById`). Otherwise, it SHOULD be a single PascalCase noun or short noun phrase appended directly to `<Noun>`.
  
- `operationId` MUST NOT be prefixed with `post`, `put`, or `patch`. (`get` and `delete` are ordinary English verbs describing the operation's action and are not considered HTTP-method leakage.)
  This avoids duplicating information already present in the OpenAPI `path`/`method` pair and adds no disambiguation value for automated selection.
- `operationId` MUST NOT include a version marker such as `V1`, `_v1`, `v2`, or similar. Versioning belongs in the API path (e.g., `/v1/sessions`) or headers, not in the operation identifier.
- Within a single API document, designers SHOULD use one consistent read verb per retrieval style: `get` for reading resources via `GET`, and `retrieve` for POST-based queries as defined in [6.5. POST or GET for Transferring Sensitive or Complex Data](#65-post-or-get-for-transferring-sensitive-or-complex-data), mirroring the `retrieve-*` verb path. Synonyms such as `read` or `fetch` SHOULD NOT be used in their place.
- `operationId` MUST be unique within the API document, as required by the OpenAPI specification.

#### Proposal: Approved Verb List

Verbs used in `operationId` SHOULD be restricted to the list below. Any verb not present in the list MUST be submitted for formal review through a GitHub issue in the Commonalities repository before it may be used.

**CRUD Core Verbs** (replace vague synonyms):
- `create` — Instantiate a new resource. Replaces: `add`, `new`, `insert`, `post`.
- `get` — Fetch a single resource by identity. Replaces: `fetch`, `read`, `find`.
- `retrieve` — Fetch a single resource using POST-based queries. Replaces: `fetch`, `read`, `find`.
- `list` — Fetch a collection, optionally filtered. Replaces: `getAll`, `fetchAll`, `search` (when browsing).
- `update` — Modify an existing resource, fully or partially. Replaces: `edit`, `modify`, `patch`, `put`.
- `delete` — Remove a resource permanently. Replaces: `remove`, `destroy`, `drop`.

**Action Verbs** (for non-CRUD operations):
- `check` — Evaluate a condition or status and return a result without side effects (e.g., `checkSimSwap`).
- `verify` — Confirm that provided data matches operator records (e.g., `verifyLocation`, `verifyNumber`).
- `send` — Dispatch a message, notification, or payload.
- `submit` — Hand off for processing (e.g., forms, orders, applications).
- `cancel` — Abort an in-progress or future operation.
- `enable` / `disable` — Toggle active state.
- `validate` — Check structural or syntactic correctness without side effects.

This list is intentionally short and based on verbs in actual use across CAMARA APIs; it is expected to grow through the review process described above.

**Discouraged Verbs** (SHOULD NOT be used):
- `process` — too vague; does not convey what the operation does.
- `handle` — internal/implementation language, not semantic.
- `manage` — a catch-all with no meaning to an agent.
- `do`, `run`, `execute`, `perform`, `trigger` — no accompanying noun can make these specific enough.
- `get*Data` patterns (e.g., `getInvoiceData`) — the `Data` suffix adds noise; use `getInvoice` instead.

Note:  The rules in this section apply to path operations only (i.e., operations defined under the OpenAPI `paths` object). Callback `operationId`s — such as the `postNotification` used in CAMARA notification callback definitions, which are implemented by the API consumer and never exposed as tools — are **out of scope** and not subject to these rules.

### B.2. Operation `description` Completeness Rules

Automated consumers (e.g., AI agents, MCP clients) typically evaluate operations using only the operation object — its `description`, `parameters`, `requestBody`, and `responses` — not the global `info.description`. The following rules ensure operations remain self-contained for this purpose.

- Operation `description` MUST be present and non-empty.
- Operation `description` MUST NOT be verbatim identical to `summary`.
- The description MUST contain all information a tool-selecting consumer needs to:
  - Decide whether to invoke the operation (*When to use*),
  - Distinguish it from similar operations (*Differences*),
  - Understand what it does (*Side effects*).

- This information MUST be reachable from the operation object — via its `description`, parameters, and schemas — and MUST NOT rely exclusively on `info.description`.
  - `info.description` may still provide valuable context (e.g., authentication flow, error-handling philosophy, rate limits), but the *operational essentials* must be self-contained.
  - Additional information in the operation `description` that is primarily intended for human readers rather than automated consumers SHOULD, if present, be placed at the end of the description. This makes it easier to ignore or strip such content when processing the operation for tool selection. Descriptions also contribute directly to the token size of generated tool definitions, so designers SHOULD keep them concise and avoid restating information already conveyed by parameter and response schemas.

#### Proposal: Operation `description` Template
To help satisfy this rule, API designers MAY structure the operation description using the following template:
```yaml
description: |
  {{Action}} {{core noun or concept}}.
  {{Use this to... / Call this when... / Use this for...}}
  {{Only mention side effects if they exist.}}
  {{Any non-obvious requirements or context needed.}}
```
Example:
```yaml
description: |
  Returns the current geographical location of a device.
  Use this to get position information.
```
This template is not mandatory. It may be adapted, shortened, or omitted where the operation’s purpose is already unambiguous from its `operationId`, parameter names, and response schema — for example, simple, side-effect-free, parameter-light operations like `getHealth` or `getRoamingStatus`.
In such cases, a brief description such as `"Returns the service health status"` or `"Returns the current roaming status and the country information"` is sufficient.

### B.3. Property `description` Completeness Rules for Enums

Building on the existing requirement in [2.2](#22-data-definitions) that every schema property must have a `description`, this section adds guidance for enums whose values are not self-explanatory to an automated consumer.

Where enum values are not evident from their name alone (e.g., domain- or context-specific codes like `STATUS_OK`, `ERR_AUTH_FAIL`, or `STATE_PENDING`), the enum’s `description` SHOULD explain the meaning of each value using a markdown *bullet list*, with one bullet per value:
```
description: |
  Result of the verification:
  - `TRUE`: the provided data matches
  - `FALSE`: the provided data does not match
  - `UNKNOWN`: the match could not be determined
```

This format is OPTIONAL for self-evident enums (e.g., `true`/`false`, `red`/`green`/`blue`, `open`/`closed`), but is strongly encouraged where ambiguity could lead to misinterpretation by tools or agents.
