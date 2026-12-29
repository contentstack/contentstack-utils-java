# CHANGELOG

A brief description of what changes project contains

## Dec 07, 2026

#### v1.6.4

- Fix: Updated `org.json:json` from 20260522 to 20260719 to resolve Snyk-reported vulnerability SNYK-JAVA-ORGJSON-22389193. No API changes.
- Fix: Updated `org.springframework:spring-web` from 7.0.9 to 7.0.12 to resolve SNYK-JAVA-ORGSPRINGFRAMEWORK-22727208, SNYK-JAVA-ORGSPRINGFRAMEWORK-22727191 and SNYK-JAVA-ORGSPRINGFRAMEWORK-22727152.

## Oct 26, 2026

#### v1.6.3

- Fix: Updated `org.springframework:spring-web` from 7.0.8 to 7.0.9 to resolve Snyk-reported Spring Framework vulnerabilities (resource allocation without limits, XSS, HTTP response splitting, sensitive cookie without Secure attribute). Patch-level bump; no API or dependency changes.

## Aug 26, 2026

#### v1.6.2

- Fix: Upgraded `org.jsoup:jsoup` to 1.23.2 to address a Snyk-reported Allocation of Resources Without Limits or Throttling vulnerability (CVE-2026-75140)

## Aug 17, 2026

#### v1.6.1

- Fix: Upgraded `org.jsoup:jsoup` to 1.23.1 to address a Snyk-reported Cross-site Scripting (XSS) vulnerability

## Jun 29, 2026

#### v1.6.0

- Feature: Dynamic endpoint resolution via `Endpoint.getContentstackEndpoint()` backed by the Contentstack Regions Registry
- Feature: `Utils.getContentstackEndpoint()` proxy for backward-compatible access
- Feature: `regions.json` auto-downloaded at build time via `scripts/download-regions.sh` with runtime fallback

## Jun 10, 2026

#### v1.5.1

- Fix: Upgraded `org.springframework:spring-web` to 7.0.8 to address Snyk-reported vulnerabilities in Spring Framework (including transitive `spring-core`)

## Apr 20, 2026

#### v1.5.0

- Enhancement: Live Preview Editable tags

## Mar 23, 2026

#### v1.4.0

- Enhancement: Added `Utils.getVariantMetadataTags(JSONObject, String)` and `Utils.getVariantMetadataTags(JSONArray, String)` as the canonical API for the `data-csvariants` payload. `Utils.getDataCsvariantsAttribute(...)` is deprecated and delegates to `getVariantMetadataTags(...)` for backward compatibility.

#### v1.3.0

- Enhancement: Variant Utility

## Mar 17, 2025

#### v1.2.15

- Fix: Snyk issues
- Fix: Publish workflows

## Oct 21, 2024

#### v1.2.12

- Fix: Snyk issues
- Added workflow

## May 28, 2024

#### v1.2.11

- Fix: ignore td/th in case of attrs has void:true

## May 14, 2024

#### v1.2.10

-Enhancement: Update Asset url method added for GQL

## May 14, 2024

#### v1.2.9

- Fixed vulnerability issue related to strAttrs and children.

## April 23, 2024

#### v1.2.8

- added surefire plugin to generate test reports
- Fixed Snyk issues

## March 24, 2024

#### v1.2.7

- added support for fragment tag in Json Rte

## Oct 26, 2023

#### v1.2.6

- Fix for line '<br>' tags issue identified in v1.2.5

## Oct 5, 2023

#### v1.2.5

- The issue of adding an extra <br/> tag in breaks has been fixed

## Sep 26, 2023

#### v1.2.4

- Style Attribute support added
- Issue fixes for missing center alignment
- \n support added using br tag to support new lines

## Aug 8, 2023

#### v1.2.3

- Attribute support added

## Jun 7un 26, 2023

#### v1.2.2

- Added Support For Nested Assets
- General Code Improvement

## Jun 26, 2023

#### v1.2.1

- New Line Issues while rendering Json object To HTML

## Updated Jsoup vulnerable dependency

#### v1.2.0

- Updated Jsoup vulnerable dependency
- jsonToHTML function support added

## Fixed compile Issue

#### v1.1.2

- Fixed compile Issue

## Transitive dependencies updated

#### v1.1.1

- Updated transitive dependencies to pom.xml

## JSON RTE Feature Support

#### v1.1.0

- JSON RTE Feature Support

## Introducing Release Of Java Utils SDK

#### v1.0.0

- Initial release for Utils SDK

## Support

- For support, email fake@fake.com or join our Slack channel.
