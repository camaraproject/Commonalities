<a href="https://github.com/camaraproject/Commonalities/commits/" title="Last Commit"><img src="https://img.shields.io/github/last-commit/camaraproject/Commonalities?style=plastic"></a>
<a href="https://github.com/camaraproject/Commonalities/issues" title="Open Issues"><img src="https://img.shields.io/github/issues/camaraproject/Commonalities?style=plastic"></a>
<a href="https://github.com/camaraproject/Commonalities/pulls" title="Open Pull Requests"><img src="https://img.shields.io/github/issues-pr/camaraproject/Commonalities?style=plastic"></a>
<a href="https://github.com/camaraproject/Commonalities/graphs/contributors" title="Contributors"><img src="https://img.shields.io/github/contributors/camaraproject/Commonalities?style=plastic"></a>
<a href="https://github.com/camaraproject/Commonalities" title="Repo Size"><img src="https://img.shields.io/github/repo-size/camaraproject/Commonalities?style=plastic"></a>
<a href="https://github.com/camaraproject/Commonalities/blob/main/LICENSE" title="License"><img src="https://img.shields.io/badge/License-Apache%202.0-green.svg?style=plastic"></a>
<img src="https://img.shields.io/badge/Working%20Group-red">

# Commonalities
Repository to describe and document common guidelines and artifacts for CAMARA APIs

## Scope
* Guidelines and artifacts for “Commonalities” (see APIBacklog.md)  
* All deliverables are mandatory for all CAMARA Sub Projects 
* Describe, develop, document and test the deliverables
* Started: October 2021

## Documents for CAMARA Sub Projects

The documents that are relevant for CAMARA API Sub Projects are found in the `documentation` directory (at the top-level).

The `artifacts` directory contains:
* templates for creating Github issues
* common data types and error formats for CAMARA APIs in [artifacts/common](artifacts/common):
  * [CAMARA_common.yaml](artifacts/common/CAMARA_common.yaml) — shared schemas, error responses, headers, and parameters
  * [CAMARA_event_common.yaml](artifacts/common/CAMARA_event_common.yaml) — CloudEvents envelope, subscription management, protocol settings, credentials, and subscription-specific error responses
  * [CAMARA_network_quality_common.yaml](artifacts/common/CAMARA_network_quality_common.yaml) — data rate and duration units, network quality indicators (packet delay budget, jitter, packet error loss rate) and network quality thresholds
* API templates demonstrating `$ref` consumption of common schemas in [artifacts/api-templates](artifacts/api-templates):
  * [sample-service.yaml](artifacts/api-templates/sample-service.yaml) — request-response CRUD template
  * [sample-service-subscriptions.yaml](artifacts/api-templates/sample-service-subscriptions.yaml) — explicit subscription management template
  * [sample-implicit-events.yaml](artifacts/api-templates/sample-implicit-events.yaml) — implicit-subscription template (event notifications via OpenAPI callbacks on a resource-creation operation)
* notification callback template in [artifacts/notification-templates](artifacts/notification-templates):
  * [sample-notification.yaml](artifacts/notification-templates/sample-notification.yaml) — receiver-side notification endpoint
* common test scenarios in [artifacts/testing](artifacts/testing) — error handling for device/phoneNumber APIs and subscription APIs

The remaining sub-directories are primarily for internal working of the Commonalities Working Group.

### Links to frequently-accessed documents

A list of some of the frequently accessed documents that are an output of the work done in the Commonalities Working Group is provided below. Note that the links are relative to the branch selected. Refer to the section below for released versions. 

| Document name                                                                                                                             | Purpose                                                                                                                                                            |
|-------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|
 | [CAMARA API Design Guide](/documentation/CAMARA-API-Design-Guide.md)               | This document captures guidelines for the API design in CAMARA project. These guidelines are applicable to every API to be worked out under the CAMARA initiative. | 
 | [CAMARA API Event Subscription and Notification Guide](/documentation/CAMARA-API-Event-Subscription-and-Notification-Guide.md) | This document outlines guidelines applicable to all APIs that provide capabilities for event subscription and notification management. |
| [Glossary.md](documentation/Glossary.md)                                         | A glossary of the common terms and their API parameter/field names for use in the APIs                                                                             |
| [API-Testing-Guidelines.md](documentation/API-Testing-Guidelines.md)             | Guidelines for the API testing in CAMARA project                                                                                                   |
| [API-cheatsheet.md](documentation/API-cheatsheet.md)                             | CAMARA syntax cheatsheet    |

NOTE: Guidelines for Release Management of API versions, e.g. the API-Readiness-Checklist, are located within [ReleaseManagement](https://github.com/camaraproject/ReleaseManagement). The versioning of APIs is defined within the [CAMARA API Design Guide](/documentation/CAMARA-API-Design-Guide.md#7-versioning). 

## Status and released versions
* The alpha release of version 0.10.0 of the guidelines and assets for the 2027 CAMARA APIs meta-release is available under the [r4.5 tag](https://github.com/camaraproject/Commonalities/tree/r4.5)
* Version 0.9.0 of guidelines and assets for 2026 meta-release of CAMARA APIs is available with the [r4.4 tag](https://github.com/camaraproject/Commonalities/releases/tag/r4.4)
* Previous releases and pre-releases are available in https://github.com/camaraproject/Commonalities/releases

For changes see [CHANGELOG.md](https://github.com/camaraproject/Commonalities/blob/main/CHANGELOG.md).

## Meetings
* Meetings are held virtually on the LF Platform: [Meeting Registration / Join](https://zoom-lfx.platform.linuxfoundation.org/meeting/91016460698?password=d031b0e3-8d49-49ae-958f-af3213b1e547)
* Schedule: bi-weekly, Monday, 15:00 UTC  (4 PM CET / 5 PM CEST). The date of the next meeting can be found in the previous [meeting minutes](https://lf-camaraproject.atlassian.net/wiki/x/2AD7Aw).


## Contributorship and mailing list
* To subscribe / unsubscribe to the mailing list of this Sub Project and thus be / resign as Contributor please visit <https://lists.camaraproject.org/g/wg-commonalities>.
* A message to all Contributors of this Sub Project can be sent using <wg-commonalities@lists.camaraproject.org>.
