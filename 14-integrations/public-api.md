---
title: "How to Get Started with the 101 API"
description: "The 101 public API connects your own service, corporate system, or automation to 101 over HTTPS, within the permissions of the authorized user."
keywords: "101, construction ERP, renovation business software, Integrations and API, How to get started with the 101 API"
section: "Integrations and API"
source: https://101-app.com/help/app/connections/public-api
updated: 2026-12-15
lang: en
---

# How to Get Started with the 101 API

[Contents](../README.md) › [Integrations and API](README.md)

> The 101 public API connects your own service, corporate system, or automation to 101 over HTTPS, within the permissions of the authorized user.

**The 101 public API is available on the PRO+ plan.**

Through the public API (a programming interface) you can connect your own service, corporate system, or automation to the [101 ERP system](../01-foundation/first-steps/overview.md). The integration calls methods over HTTPS, receives structured responses, and performs actions within the permissions of the authorized user.

## In the web version

**The primary source of truth is the live OpenAPI schema.** The list of methods, parameters, and response models may evolve. Before implementing, check the current contract in the [101 Swagger UI](https://app.101-group.ru/api/docs/) or in the [OpenAPI schema](https://app.101-group.ru/api/docs/schema.json).

## What the 101 public API is

An API is a programming interface for exchanging data directly with the 101 server. Your backend forms an HTTP request and passes authorization and data, and 101 checks the contract, user, company, permissions, and business rules.

The production address:

`https://app.101-group.ru`

Method paths begin with `/api/`. For example, a safe request for the list of the user's companies:

`GET https://app.101-group.ru/api/company/v2/`

## When to choose the API

- You need to synchronize 101 with an external CRM (sales management system), another ERP system, BI (analytics system), or an internal service.
- You need to read data regularly on a schedule without a dialog with AI.
- You need to build your own interface on top of permitted 101 data.
- You need to automate a proven business process on a server.
- You need a method that exists in OpenAPI but is not offered as a separate 101 MCP tool.

If it is more convenient for an employee to work with 101 in plain language in ChatGPT or Codex, consider 101 MCP. MCP provides a selected set of tools; whether a separate confirmation is needed depends on the tool. The API gives a low-level HTTP contract, so the confirmation interface, retries, logging, and error handling are designed by the integration developer.

## What the API covers

In the public schema, methods are grouped into the following areas:

- authorization and user profile;
- companies, members, and permissions;
- projects and counterparties;
- events and financial entities;
- bills and expense categories;
- tasks and comments;
- Wiki and access management for materials;
- CRM scenarios;
- price lists and reports;
- generation of the documents provided for by the contract.

This is an overview of domains, not a promise of a specific operation. Whether a method exists, its required fields, allowed values, and response must be checked in the current schema.

## What you will need

- a 101 account with access to the company you need;
- a suitable role and permissions for the specific entities;
- a server application that can store secrets securely;
- HTTPS and controlled logging without tokens or personal data;
- a developer who can work with REST, JSON, and OpenAPI.

If you have access to the section, the documentation inside your account opens at [101-app.com/api-docs](https://101-app.com/api-docs) after you sign in to 101. The public Swagger UI is available separately: [app.101-group.ru/api/docs/](https://app.101-group.ru/api/docs/).

## How to read the documentation

1. Open Swagger UI.
2. Select the section and method you need.
3. Check the HTTP method and the full path, including the trailing slash.
4. Study the description, path and query parameters, request body, and required fields.
5. Check the schemas of successful responses and errors.
6. Make sure the method is not marked as deprecated.
7. For testing, start with a safe GET that changes nothing.

Check the method path and its parameters against the current OpenAPI schema before using a code example. If several versions of a method are available, choose the current one for a new integration.

## Authorization step by step

### 1. Get a JWT pair

The sign-in method:

`POST /api/auth/sign-in/`

It accepts `login` (email or phone) and `password`. An example request with safe placeholders:

```
curl -X POST 'https://app.101-group.ru/api/auth/sign-in/' \
  -H 'Content-Type: application/json' \
  --data '{
    "login": "YOUR_LOGIN",
    "password": "YOUR_PASSWORD"
  }'
```

A successful response contains:

- `token`, the access token for requests;
- `refresh_token`, the token used for renewal;
- `access_token_expires_at` and `refresh_token_expires_at`, expiration timestamps;
- user identifiers, which should not be shown in the user interface unless necessary.

Do not put a real login, password, or token into Help, a repository, frontend code, a screenshot, a chat, or an analytics system. The sign-in request must be made on a trusted server.

### 2. Pass the access token

The public 101 documentation interface forms this header:

`Authorization: JWT <token>`

An example of a first read-only request:

```
curl 'https://app.101-group.ru/api/company/v2/' \
  -H 'Accept: application/json' \
  -H 'Authorization: JWT YOUR_TOKEN'
```

The method returns the companies of which the current user is a member. Do not save the full response in public logs: it may contain internal company information.

### 3. Refresh the token pair

The current refresh method:

`POST /api/auth/refresh-token/`

It accepts the `refreshToken` field and returns a new `token` + `refreshToken` pair with the `accessTokenExpiresAt` and `refreshTokenExpiresAt` fields.

```
curl -X POST 'https://app.101-group.ru/api/auth/refresh-token/' \
  -H 'Content-Type: application/json' \
  --data '{"refreshToken":"YOUR_REFRESH_TOKEN"}'
```

Replace the old pair with the new one immediately. Do not count on the old refresh token remaining valid after rotation.

## Minimal safe scenario

1. Get a JWT pair on the backend.
2. Run `GET /api/company/v2/`.
3. Show the user the list of available companies without changing data.
4. Ask the user to explicitly choose a company if there are several.
5. Only after the choice, load projects or other entities of that company.
6. Add handling for 401, 403, and token refresh.
7. Before write operations, implement a separate screen for checking the exact parameters.

This order reduces the risk of performing an action in the wrong company. You must not silently choose the first company in the response.

## Main integration scenarios

### Linking with a CRM

The integration can map permitted CRM entities to 101 counterparties or projects and show the data to an employee within their familiar process. The mapping scheme, source of truth, and conflict resolution rules need to be defined before development.

### Reporting and analytics

The backend can retrieve permitted data on a schedule and pass it to BI. Store the date of the last successful synchronization, use the filters and pagination available in OpenAPI, and do not export all data unless necessary.

### Task automation

You can build a process that reads tasks, checks deadlines, and notifies those responsible. For changing a status or adding a comment, decide in advance who authorizes the action and how the target task and new value are checked. For a manual run, show them to the user before execution.

### Documents

If the schema contains a suitable document generation method, check the company, project, period, and document type before the request. Store and share the resulting file with regard to its sensitivity and the lifetime of the link.

## Write operations and confirmations

A direct API request is executed according to the method contract. The screen for checking parameters and confirming is designed by the integration developer. For money, invitations, deletion, and bulk changes, use the following template:

1. get the current state of the entity;
2. calculate the change without writing;
3. show the user the company, entity, old value, and new value;
4. get explicit confirmation;
5. execute exactly one request with the confirmed parameters;
6. reread the entity and save the audit result without secrets.

Do not use automatic retries for a non-idempotent POST until it is proven that a retry will not create a duplicate.

## Security

- Store passwords and tokens only on the backend or in a protected secret store.
- Transmit data only over HTTPS.
- Do not add JWTs to URLs, query strings, or logs.
- Mask the Authorization header and sensitive fields in traces.
- Separate production, test environments, and their secrets.
- Grant the service the minimum necessary permissions.
- Restrict outgoing requests to the exact 101 domain.
- Check dependency libraries and update them regularly.
- If compromised, immediately revoke sessions and change the password.

## How to handle errors

| Code | What it means | Client action |
| --- | --- | --- |
| 400 | The request failed validation or violates a business rule | Do not retry blindly; show a clear error and fix the parameters |
| 401 | Authorization is missing, expired, or invalid | Safely refresh the token or ask for a new sign-in |
| 403 | The user is authorized but lacks the required permission | Do not bypass the restriction; check the role and company |
| 404 | The entity is not found or unavailable in the current context | Check the path and the selected company, do not disclose other people's data |
| 429 | Too many requests, if a limit applies to the method | Respect Retry-After and use backoff |
| 5xx | Temporary server error | Log the request id without secrets and retry only safe operations |

Check the actual codes of a specific method in OpenAPI. Do not promise the user that one table covers all business errors.

The schema address ends in `schema.json`, but the server may return OpenAPI in YAML format. When loading it, rely on the type and content of the response, not only on the address extension.

## Pagination, filters, and data volume

Page parameters, result size, sorting, and filters may differ between methods. Use only the fields listed in the current schema. Do not invent a common `limit` or `page` parameter for the whole API.

- process the next page while the contract reports that there is one;
- fix a stable sort order if the method supports it;
- limit the period and company;
- cache only where data delay is acceptable;
- do not store responses longer than the scenario requires.

## Limitations

- Public documentation does not mean public data: methods are protected by authorization and permissions.
- The API returns only what is allowed for the current user and by business rules.
- Not every internal capability of the 101 interface necessarily has a public method.
- OpenAPI may be updated; client generation and contract checks must be repeated.
- Test and dev servers in the schema do not mean that a partner automatically has access to those environments.
- The exact limits of a specific method cannot be considered the same for the whole API without an explicit contract.

## Pre-launch checklist

- The production domain and the current path from OpenAPI are used.
- Secrets are on the backend and excluded from logs.
- Token expiration and rotation are handled.
- The company is chosen explicitly, not by its position in a list.
- Pagination and duplicate protection are implemented.
- Risky writes have a preview and explicit user confirmation.
- The integration distinguishes 400, 401, 403, 404, and temporary errors.
- A verification read is performed after a write.
- There is a way to disable the integration and delete stored secrets.

## Related materials

- [How to connect an AI assistant to 101 via MCP](mcp.md)
- [How to connect 101 to Bitrix24](bitrix24.md)
- [How to connect 101 to amoCRM](amocrm.md)

## Official links

- [101 public API Swagger UI](https://app.101-group.ru/api/docs/)
- [Live 101 OpenAPI schema](https://app.101-group.ru/api/docs/schema.json)
- [API documentation in your 101 account (after sign-in)](https://101-app.com/api-docs)
- ["API and integrations" section in 101 Help](README.md)
- [101 support and contacts](https://101-app.com/contacts)

## Related guides

- Previous: [Claude (Anthropic), Grok (xAI) и другие нейросети](mcp.md)
- Next: [How to link a Yandex Disk folder to a project and work with files](yandex-disk.md)
- Chapter: [14. Integrations and API](README.md)
- Workflow: [Automate with AI and integrations: assistant, MCP, ChatGPT, API, CRM and 1C](../workflows/09-ai-and-integrations.md)
- Workflow: [An AI agent for every department: how to make AI know your company from the inside](../workflows/10-ai-agent-across-departments.md)
- [All workflows, from lead to profit](../workflows/README.md) · [Interface index: buttons and sections](../appendix/interface/README.md)

---
Translated from the Russian article in the [101 help center](https://101-app.com/help/app/connections/public-api). Updated 2026-12-15. Interface labels are given in English with the original Russian label in parentheses.

<!-- 101-footer -->
---
[101 — ERP for construction and renovation companies](https://101-app.com) · [Get 101](../GET-101.md)
