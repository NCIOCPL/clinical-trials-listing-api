# Clinical Trial Search Listing Page API

Provides a mechanism for looking up the full set criteria for searching the clinical trials API to find trials matching a given “family” of cancer types or interventions and labels for displaying the results.

## .NET prerequisites

Install the .NET 10 SDK version specified in `global.json` (or a newer .NET 10 SDK allowed by its roll-forward policy).
IIS servers must have the .NET 10 Hosting Bundle installed before deploying this API.

## Acceptance (integration) Tests
Acceptance tests are run using [Karate](https://intuit.github.io/karate/), which is an API testing tool that supports Gherkin tests.

### Prerequities
1. Install Java (at least 17)

### Running Tests
See [Integration Tests Readme](./integration-tests/README.md)
