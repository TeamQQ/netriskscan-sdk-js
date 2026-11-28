# NetRiskScan SDK for JavaScript

**Official JavaScript & TypeScript SDK for IP risk and network intelligence.**

<!-- prettier-ignore -->
[![npm version](https://img.shields.io/npm/v/@netriskscan/sdk.svg)](https://www.npmjs.com/package/@netriskscan/sdk) [![CI](https://github.com/TeamQQ/netriskscan-sdk-js/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/TeamQQ/netriskscan-sdk-js/actions/workflows/ci.yml) [![MIT license](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/TeamQQ/netriskscan-sdk-js/blob/main/LICENSE) [![TypeScript declarations included](https://img.shields.io/badge/TypeScript-types%20included-3178C6.svg)](#typescript)

![NetRiskScan JavaScript and TypeScript SDK for the IP Risk and Network Intelligence API, with an IPv4 and IPv6 network diagram and a checkIp example.](https://raw.githubusercontent.com/TeamQQ/netriskscan-sdk-js/main/assets/netriskscan-sdk-js-cover.png)

<!-- prettier-ignore -->
**Bring production-grade IP intelligence into your application.** Look up any IPv4 or IPv6 address and use typed IP reputation, proxy, VPN, Tor and network ownership signals in signup, login, checkout and abuse-review workflows. Zero runtime dependencies. Runs on Node.js 20+, Bun, Deno and Cloudflare Workers.

<!-- prettier-ignore -->
[Website](https://www.netriskscan.com/) · [Developer API](https://www.netriskscan.com/developer/docs) · [npm](https://www.npmjs.com/package/@netriskscan/sdk) · [GitHub](https://github.com/TeamQQ/netriskscan-sdk-js)

## Install

```bash
npm install @netriskscan/sdk
```

## Quick Start

Set `NETRISKSCAN_API_KEY` in your server environment. Run this example in a TypeScript ESM project
with Node.js 20 or later.

```ts
import { NetRiskScanClient } from "@netriskscan/sdk";

const apiKey = process.env.NETRISKSCAN_API_KEY;
if (!apiKey) throw new Error("Set NETRISKSCAN_API_KEY before starting the application.");

const client = new NetRiskScanClient({ apiKey });
const result = await client.checkIp("8.8.8.8");

console.log({
  index: result.risk.index,
  band: result.risk.band,
  proxy: result.flags.proxy,
  vpn: result.flags.vpn,
  tor: result.flags.tor,
  asn: result.network.asn,
});
```

**Ready for production?** Connect your application to the NetRiskScan Developer API.

<!-- prettier-ignore -->
[**Get an API key**](https://www.netriskscan.com/developer/register) · [Read the API docs](https://www.netriskscan.com/developer/docs) · [Compare plans](https://www.netriskscan.com/pricing.html) · [Open the developer console](https://www.netriskscan.com/developer/dashboard)

<!-- prettier-ignore -->
[Features](#features) · [Production integration](#production-integration) · [Authentication](#authentication--usage) · [Billing](#billing--query-units) · [Response reference](#ip-risk-response) · [Error handling](#error-handling) · [FAQ](#faq)

## What is NetRiskScan SDK?

`@netriskscan/sdk` is the official, typed client for the NetRiskScan Developer API. Send an IPv4 or
IPv6 address from your server. NetRiskScan analyzes the network and computes its risk assessment on
the server. The SDK handles HTTP transport, typed responses, cancellation, retries and quota
metadata. Your application decides how to use the returned signals.

- **SaaS, marketplaces and e-commerce** can evaluate the network during registration, detect unusual
  login context or route a checkout to additional review.
- **Payments, fintech and fraud prevention** teams can use network indicators alongside account,
  device and transaction evidence.
- **API providers and security products** can identify verified search crawlers, inspect scanner
  signals and enrich abuse investigations.
- **Infrastructure and operations** teams can check hosting IP reputation and identify an address's
  ASN, organization and network type before deploying services.

Treat each result as one input to your business policy. Keep decisions about authentication,
payments and fraud review in your own application.

![Request and response flow from an IPv4 or IPv6 address through the official SDK to server-side NetRiskScan analysis, returning typed risk, network, GeoIP and crawler signals to application logic.](https://raw.githubusercontent.com/TeamQQ/netriskscan-sdk-js/main/assets/sdk-architecture.svg)

## Features

| Capability                       | What you can do with it                                                                                                       |
| -------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| IP Risk Index                    | Assess network conditions with the server's 0–100 index, band and assessment grade. Higher values indicate a cleaner network. |
| Proxy detection                  | Identify observed proxy traffic and inspect residential, ISP, mobile or datacenter proxy classifications.                     |
| VPN and Tor detection            | Evaluate independent VPN and Tor indicators, including Tor exit-node intelligence.                                            |
| Datacenter and scanner detection | Distinguish hosting infrastructure and review reported scanner or abuse signals.                                              |
| ASN intelligence                 | Identify the autonomous system, network operator and connection type.                                                         |
| GeoIP intelligence               | Use an approximate network-level country, region, city and time zone, when available.                                         |
| Search crawler identity          | Recognize verified search-engine infrastructure such as Googlebot or Bingbot when reported.                                   |
| Risk reasons                     | Explain the assessment with structured reason codes, categories and severities.                                               |
| Usage monitoring                 | Track billing-period usage, request limits, remaining quota and request IDs.                                                  |

## Production Integration

Create one client in your backend, serverless function or Cloudflare Worker and reuse it across
requests. Load the key from a server-side environment variable or Worker secret and pass it
explicitly to the constructor. Keep keys out of public frontend code, React or Vue bundles, and
GitHub commits.

The following backend helper sets a per-attempt timeout, accepts the caller's cancellation signal,
and surfaces retry timing and quota information to your service.

```ts
import { NetRiskScanClient, NetRiskScanRateLimitError, getResponseMeta } from "@netriskscan/sdk";

const apiKey = process.env.NETRISKSCAN_API_KEY;
if (!apiKey) throw new Error("Set NETRISKSCAN_API_KEY before starting the application.");

const client = new NetRiskScanClient({ apiKey, timeoutMs: 3_000, retries: 1 });

export async function lookUpIp(ip: string, signal?: AbortSignal) {
  try {
    const result = await client.checkIp(ip, { signal });
    const meta = getResponseMeta(result);

    return {
      result,
      requestId: meta?.requestId ?? result.requestId,
      requestsRemaining: meta?.rateLimit.remaining,
      unitsRemaining: meta?.quota.remaining,
    };
  } catch (error) {
    if (error instanceof NetRiskScanRateLimitError) {
      console.warn("NetRiskScan limit reached", {
        code: error.code,
        requestId: error.requestId,
        retryAfterSeconds: error.retryAfter,
      });
    }
    throw error;
  }
}
```

- Use [bounded concurrency](#batch-processing) for lists and size it against your plan's limit.
  Apply a shared limit in your service when several callers can start lookups simultaneously.
- Read [response metadata](#rate-limits) on successful lookups and use [account usage](#usage--quota)
  for monitoring.
- Use [typed errors](#error-handling) to distinguish invalid input, rejected credentials, rate
  limits, timeouts and transport failures. Pass an [abort signal](#abort-requests) to bound the
  entire retry sequence to your service's deadline.

## Authentication & Usage

1. [Create a developer account](https://www.netriskscan.com/developer/register) and open the
   [developer console](https://www.netriskscan.com/developer/dashboard).
2. In **API Keys**, create a key with the scopes your application needs.

   | Scope          | SDK methods                                                    |
   | -------------- | -------------------------------------------------------------- |
   | `ip-risk:read` | `checkIp()` and the individual lookups issued by `checkMany()` |
   | `usage:read`   | `getUsage()`                                                   |

3. Copy the full `nrs_live_…` key when it appears. The console shows it in full once. Store it in a
   server-side secret store. NetRiskScan keeps a hash and cannot recover the original key.
4. Pass the value as `apiKey`. The SDK sends `Authorization: Bearer <key>` over HTTPS. A rejected
   key or missing scope produces `NetRiskScanAuthenticationError` (HTTP `401` or `403`).

Use a scoped API key for production so calls use your developer account's quota. Review current
prices, request limits and plan allowances on the [plans page](https://www.netriskscan.com/pricing.html).
View actual account usage in the [Usage dashboard](https://www.netriskscan.com/developer/usage)
or through [`getUsage()`](#usage--quota).

### Anonymous Quick Trial

Omit `apiKey` to try `checkIp()` without an account. The Developer API allows up to **30 lookups per
day per source IP**. The lookup's `usage` object reports `mode`, `dailyLimit`, `used`, `remaining` and
`resetAt`.

```ts
import { NetRiskScanClient } from "@netriskscan/sdk";

const client = new NetRiskScanClient();
const result = await client.checkIp("8.8.8.8");

console.log(result.usage?.remaining, result.usage?.resetAt);
```

Read the daily counter from `result.usage` or the rate-limit headers via `getResponseMeta()`.
Anonymous `getUsage()` throws `NetRiskScanValidationError` before sending a request. A daily-limit
`429` surfaces as `NetRiskScanRateLimitError` with a pointer to the developer console. Omit the key
for anonymous access. A blank key throws `NetRiskScanConfigurationError`.

## Billing & Query Units

| Operation                       | Query units                                                                                  |
| ------------------------------- | -------------------------------------------------------------------------------------------- |
| `checkIp(ip)`                   | One unit per lookup, including API-side cache hits.                                          |
| `checkMany(ips)`                | One unit per individually requested IP. The SDK calls the single-IP endpoint for each entry. |
| `getUsage()`                    | Zero query units.                                                                            |
| IP rejected by local validation | Zero query units because the SDK sends no request.                                           |

The SDK sends each lookup to the API and keeps no result cache. Authenticated lookups draw from
the account's quota, and anonymous lookups draw from the daily source-IP allowance. Live counters
are available through [response headers](#rate-limits) and [account usage](#usage--quota).

## IP Risk Response

`checkIp(ip, { signal })` returns a `Promise<IpRiskResult>`. Pass a single IPv4 or IPv6 address as
a string. The exported `isValidIp()` performs the same local syntax check the client uses before
sending a lookup.

```ts
import { isValidIp } from "@netriskscan/sdk";

console.log(isValidIp("8.8.8.8"), isValidIp("2001:4860:4860::8888"));
```

Illustrative API response for a verified crawler address. Live values depend on the address and
the evidence available at lookup time.

```json
{
  "requestId": "req_example",
  "risk": {
    "index": 95,
    "band": "excellent",
    "assessmentGrade": "complete",
    "reasons": [
      { "code": "VERIFIED_SEARCH_CRAWLER", "category": "identity", "severity": "info" },
      { "code": "PUBLIC_INFRASTRUCTURE", "category": "network", "severity": "info" }
    ]
  },
  "network": {
    "type": "public_infrastructure",
    "profile": "search_crawler",
    "service": "Googlebot",
    "connectionType": "direct",
    "asn": "AS15169",
    "organization": "Google LLC"
  },
  "location": {
    "countryCode": "US",
    "country": "United States",
    "regionCode": "CA",
    "region": "California",
    "city": "Mountain View",
    "timeZone": "America/Los_Angeles"
  },
  "flags": {
    "proxy": false,
    "proxyType": null,
    "vpn": false,
    "tor": false,
    "datacenter": false,
    "scanner": null,
    "abuse": false,
    "searchCrawler": true,
    "searchCrawlerName": "Googlebot"
  }
}
```

**A higher `risk.index` indicates a cleaner network environment.** Use the API's `risk.band`
directly for classification. Known bands are `excellent`, `good`, `fair`, `poor`, `high_risk` and
`unknown`. Assessment grades are `complete`, `partial`, `limited` and `insufficient`.

Loopback, private and reserved addresses can return HTTP `200` with `risk.index: null`,
`risk.band: null` and `risk.assessmentGrade: "insufficient"`. Treat that as an unscored result.
Invalid IP syntax raises a local validation error.

### Detection Flags

`proxy`, `vpn`, `tor`, `datacenter`, `scanner`, `abuse` and `searchCrawler` each have three states.

| Value   | Meaning                                          |
| ------- | ------------------------------------------------ |
| `true`  | Detected.                                        |
| `false` | Evaluated with a negative result.                |
| `null`  | Unknown. The evidence is insufficient to answer. |

Preserve `null` as unknown in storage, UI and decision rules. For a display label, handle it
explicitly.

```ts
const label = (flag: boolean | null) => (flag === null ? "Unknown" : flag ? "Yes" : "No");
```

Proxy, VPN and Tor flags are independent server observations. `proxyType` and `searchCrawlerName`
are nullable strings that provide detail about the corresponding detection.

### Proxy Type

When `flags.proxy` is `true`, the API may report `flags.proxyType` as `residential_proxy`,
`isp_proxy`, `mobile_proxy`, `datacenter_proxy` or `unknown_proxy`. Allow `null` and future strings.
The SDK passes both fields through independently.

### Search Crawler Identity

`flags.searchCrawler` records verified search-engine infrastructure. `flags.searchCrawlerName` is
`string | null`, so new crawler names can travel through the same SDK version. `flags.scanner`
records observed scanning or bot behavior. A verified crawler can also scan, and an ordinary
scanner can have no verified identity. The API also reports `network.profile` and
`network.service` independently. The latter is display text. Both keys are optional and can be
omitted when the server has no record.

### Datacenter and Network Intelligence

Use `flags.datacenter` for hosting infrastructure and read `network.asn`, `network.organization`
and `network.connectionType` for attribution. Evaluate `network.type` and `flags.datacenter`
independently. For example, a public DNS resolver may be classified as `public_infrastructure`
with `flags.datacenter` set to `false`.

### GeoIP Location

`location` reports an approximate network-level GeoIP estimate. VPN and proxy lookups describe the
exit network's location. Device GPS and live physical location are outside the scope of an IP lookup.

| Value       | Meaning                                                                            |
| ----------- | ---------------------------------------------------------------------------------- |
| `undefined` | The API omitted the `location` field, for example on an older server.              |
| `null`      | The API could find no estimate for this address.                                   |
| Object      | An estimate is available. Individual fields such as region and city may be `null`. |

### Risk Reasons

`risk.reasons` may contain server-generated `RiskReason` records with a `code`, `category` and
`severity`. An omitted field is `undefined`. An empty array indicates that the server reported no
reasons. Use reasons to explain the result, support audits and inform business rules. Keep
`risk.index` as the server's score.

A reason such as `VPN_DETECTED` describes observed infrastructure. Reasons including
`VERIFIED_SEARCH_CRAWLER` or `PUBLIC_INFRASTRUCTURE` can be informational (`severity: "info"`).
The supporting evidence and your application context determine how to use each reason.

### Open Vocabularies

`risk.band`, `risk.assessmentGrade`, `network.type`, `network.connectionType`, `network.profile`,
`flags.proxyType` and the three risk reason fields are open TypeScript unions. Known values
autocomplete. Preserve strings introduced by a newer API and include a default branch when
matching known values. Crawler names are plain strings when present.

### IP Intelligence Schema 1.6.0

The SDK source on `main` exposes the following additive fields. The API schema and npm package
have independent version numbers. Check the declarations shipped with your installed package.

| Field                                             | Meaning                                                                                                                                                                          |
| ------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `network.domain`                                  | Verified registrable domain of the network operator, such as `google.com`. It describes the operator and excludes customer or hosted domains, PTR hostnames and inferred values. |
| `network.range`                                   | Canonical IPv4 or IPv6 CIDR prefix containing the queried address, supplied by the API. The SDK passes it through without computing or checking containment.                     |
| `location.continentCode` and `location.continent` | Code and English name using the API's UN geographic classification.                                                                                                              |
| `location.postalCode`                             | Postal code string, preserving leading zeros such as `"00501"`.                                                                                                                  |
| `location.latitude` and `location.longitude`      | Approximate network coordinates, published as a pair by the API. Ranges are −90 to 90 and −180 to 180 respectively. Anycast addresses may have unknown coordinates.              |

All seven fields are optional and nullable. `undefined` indicates omission and `null` indicates an
unknown value. Keep zero coordinates by testing their type. The SDK preserves partial objects and
additional response fields as supplied.

```ts
console.log(result.network.domain, result.network.range);

const latitude = result.location?.latitude;
const longitude = result.location?.longitude;
if (typeof latitude === "number" && typeof longitude === "number") {
  console.log(latitude, longitude);
}
```

## Batch Processing

`checkMany()` is a client-side concurrency helper. The Developer API exposes the single-address
route, and the helper calls it once per address before any applicable retry. Each lookup uses one
query unit, including repeated addresses. Concurrency defaults to `5` and must be an integer of at
least `1`. Set it at or below your plan's concurrency ceiling.

```ts
const results = await client.checkMany(["8.8.8.8", "1.1.1.1"], { concurrency: 2 });

for (const entry of results) {
  if (entry.ok) console.log(entry.ip, entry.data.risk.band);
  else console.error(entry.ip, entry.error);
}
```

The returned `BatchResult<IpRiskResult>[]` preserves input order. Errors are recorded per address,
so successful lookups stay available when another entry fails. Pass `signal` to cancel in-flight work.

## Usage & Quota

`getUsage({ signal })` reads your plan code, billing period, unit counters and requests-per-minute
limit. It needs the `usage:read` scope and consumes zero query units.

```ts
const usage = await client.getUsage();

console.log(usage.plan, usage.period.start, usage.period.end);
console.log(usage.units.used, usage.units.limit, usage.units.remaining);
console.log(usage.rateLimit.requestsPerMinute);
```

## Error Handling

The SDK exports `NetRiskScanError` and seven subclasses. API errors carry `status`, `code` and
`requestId` when available. Include the request ID when contacting support.

| Class                            | When it is raised                                                            |
| -------------------------------- | ---------------------------------------------------------------------------- |
| `NetRiskScanConfigurationError`  | Invalid client options or unavailable `fetch`.                               |
| `NetRiskScanValidationError`     | Invalid IP, invalid batch concurrency or anonymous `getUsage()`.             |
| `NetRiskScanAuthenticationError` | HTTP `401` or `403`, including missing scopes.                               |
| `NetRiskScanRateLimitError`      | HTTP `429`. Exposes `retryAfter` in seconds, plus `rateLimit` and `quota`.   |
| `NetRiskScanApiError`            | Other non-2xx HTTP responses.                                                |
| `NetRiskScanTimeoutError`        | The SDK's per-attempt deadline expired. Exposes `timeoutMs`.                 |
| `NetRiskScanNetworkError`        | A transport failure, malformed JSON or unexpected successful response shape. |

Thrown cancellation reasons are described in [Abort Requests](#abort-requests). See the
[error-handling example](https://github.com/TeamQQ/netriskscan-sdk-js/blob/main/examples/error-handling.ts)
for routing failures by class and code.

### Error Codes

| HTTP status | Code                      | Meaning                                                                        |
| ----------- | ------------------------- | ------------------------------------------------------------------------------ |
| 400         | `invalid_ip`              | Invalid IPv4 or IPv6 syntax. The SDK also uses this code for local validation. |
| 400         | `invalid_request`         | Unsupported query parameter or request body too large.                         |
| 400         | `unsupported_parameter`   | Unsupported parameters such as cache-refresh options.                          |
| 401         | `invalid_api_key`         | Missing, malformed or unknown key.                                             |
| 403         | `api_key_disabled`        | Disabled, revoked or expired key, or unavailable account or plan.              |
| 403         | `scope_not_allowed`       | The endpoint's required scope is missing.                                      |
| 404         | `not_found`               | Unknown route.                                                                 |
| 404         | `feature_not_available`   | Unavailable capability.                                                        |
| 429         | `rate_limit_exceeded`     | Per-minute request ceiling reached.                                            |
| 429         | `quota_exceeded`          | Billing-period quota exhausted.                                                |
| 503         | `temporarily_unavailable` | Transient server or upstream failure.                                          |

API error codes form an open vocabulary. Allow for new values.

## Rate Limits

`getResponseMeta()` reads parsed response headers from the original object returned by
`checkIp()` or `getUsage()`. The extra data is non-enumerable, so it stays out of serialization
and is unavailable on a JSON round trip.

```ts
import { getResponseMeta } from "@netriskscan/sdk";

const result = await client.checkIp("8.8.8.8");
const meta = getResponseMeta(result);

console.log(meta?.requestId, meta?.status, meta?.rateLimit, meta?.quota);
```

- `rateLimit` reads `X-RateLimit-Limit`, `X-RateLimit-Remaining` and `X-RateLimit-Reset`
  (Unix seconds).
- `quota` reads `X-Quota-Limit`, `X-Quota-Used` and `X-Quota-Remaining`.
- `requestId` reads `X-Request-Id`. Missing headers produce `undefined`. `status` is the HTTP
  response status.

Use `remaining` to pace traffic. A `429` can signal the request window, account quota or anonymous
allowance. Read the error code and counters to decide when to continue.

### Automatic Retries

The SDK retries idempotent `GET` and `HEAD` requests on `429`, `502`, `503`, `504` or transport
failures. Both SDK endpoints use `GET`. The default `retries: 2` permits two additional attempts.
Other status codes, validation and authentication failures, caller cancellation and SDK timeouts
end the call immediately.

Backoff starts at roughly 250 ms and doubles with jitter. For retryable HTTP responses, a
`Retry-After` value in seconds takes precedence. If the HTTP backoff exceeds `maxRetryDelayMs`
(default 10,000 ms), the SDK throws the HTTP error immediately. For `429`, inspect
`NetRiskScanRateLimitError.retryAfter` to schedule any longer wait. Transport retries use local
exponential backoff.

## Timeouts

Set `timeoutMs` on `NetRiskScanClient`. It defaults to 10,000 ms **per attempt**, covering response
headers and body. An SDK timeout raises `NetRiskScanTimeoutError` and ends the retry sequence.
Use a caller signal for a deadline spanning all attempts and retry waits.

## Abort Requests

Pass `signal` to `checkIp()`, `getUsage()` or `checkMany()`. The SDK combines it with the attempt
timeout and respects it during retry waits.

```ts
const controller = new AbortController();
const timer = setTimeout(() => controller.abort(), 2_000);

try {
  const result = await client.checkIp("1.1.1.1", { signal: controller.signal });
  console.log(result.risk.band);
} finally {
  clearTimeout(timer);
}
```

Caller cancellation propagates the abort reason, typically an `AbortError`. Inspect
`signal.aborted` when distinguishing cancellation from an SDK timeout or transport failure.
A shared signal cancels all current lookups in that `checkMany()` call. The helper reports those
failures in its per-address results.

## TypeScript

Declarations ship with the ESM package and support strict TypeScript. Common public types include
`IpRiskResult`, `IpRisk`, `IpFlags`, `IpNetwork`, `IpLocation`, `DetectionFlag`, `ProxyType`,
`RiskReason`, `UsageResult`, `ResponseMeta`, `BatchResult`, `NetRiskScanClientOptions`,
`RequestOptions` and `CheckManyOptions`. `VERSION` is exported alongside `NetRiskScanClient`,
`getResponseMeta()` and `isValidIp()`. See the [full exports](https://github.com/TeamQQ/netriskscan-sdk-js/blob/main/src/index.ts).

Constructor options include `apiKey`, `timeoutMs`, `retries`, `maxRetryDelayMs`, `baseUrl`,
`userAgent` and `fetch`. The default base URL is `https://api.netriskscan.com` and the default user
agent is `@netriskscan/sdk/<version>`. Pass a custom `FetchLike` implementation for tests or
instrumentation. It defaults to `globalThis.fetch`. The SDK itself reads no environment variables.

## Supported Runtimes

| Runtime            | Integration                                                               |
| ------------------ | ------------------------------------------------------------------------- |
| Node.js 20+        | Primary target. CI covers Node.js 20 and 22.                              |
| Bun                | Use the ESM package and Bun's standard `fetch`.                           |
| Deno               | Use `npm:@netriskscan/sdk` with network permission for the Developer API. |
| Cloudflare Workers | Use the same package and pass a Worker secret as `apiKey`.                |

The SDK uses standard `fetch` and `AbortSignal`, with no `node:*` imports, filesystem access or
runtime dependencies. The production Developer API is intended for server-side integrations.
Cross-origin browser requests are blocked by the API's CORS policy.

## Security

Keep the API key in a backend, serverless function, Cloudflare Worker or Next.js server route.
Never commit a key to GitHub or ship it in a browser bundle. Expose only the result fields your
frontend needs. Revoke and replace an exposed key in the developer console.

The SDK places credentials in the authorization header and emits no console logs. Keep keys out
of your own logs, telemetry and custom transports. Use the official HTTPS API or a trusted
endpoint when configuring `baseUrl`. See the [security policy](https://github.com/TeamQQ/netriskscan-sdk-js/blob/main/SECURITY.md).

## API Documentation

The client uses the public Developer API at `https://api.netriskscan.com`. Both routes use `GET`
and accept inputs through the path, headers or request options. The API rejects query parameters
on `/v1/*`.

| Route                  | Authentication                                         |
| ---------------------- | ------------------------------------------------------ |
| `GET /v1/ip-risk/{ip}` | Anonymous allowance or bearer key with `ip-risk:read`. |
| `GET /v1/usage`        | Bearer key with `usage:read`.                          |

See the [Developer API reference](https://www.netriskscan.com/developer/docs) for the HTTP contract
and the [scoring methodology](https://www.netriskscan.com/#methodology) for how the index is produced.

## Examples

| Example                                                                                                | Shows                                                                    |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------ |
| [basic.ts](https://github.com/TeamQQ/netriskscan-sdk-js/blob/main/examples/basic.ts)                   | IP lookup, three-state flags, location, risk reasons and quota metadata. |
| [usage.ts](https://github.com/TeamQQ/netriskscan-sdk-js/blob/main/examples/usage.ts)                   | Account plan, usage, billing period and rate-limit ceiling.              |
| [abort.ts](https://github.com/TeamQQ/netriskscan-sdk-js/blob/main/examples/abort.ts)                   | Cancellation, timeouts and a shared batch signal.                        |
| [error-handling.ts](https://github.com/TeamQQ/netriskscan-sdk-js/blob/main/examples/error-handling.ts) | Handling typed SDK errors and preserving the request ID.                 |

From the repository checkout, set `NETRISKSCAN_API_KEY` in your environment and run an example.

```bash
npx tsx examples/basic.ts 8.8.8.8
```

## NetRiskScan Ecosystem

| Product                                                                       | Use it for                                                                |
| ----------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| [Developer API](https://www.netriskscan.com/developer/docs)                   | Direct HTTP access to IP risk and network intelligence.                   |
| [JavaScript and TypeScript SDK](https://github.com/TeamQQ/netriskscan-sdk-js) | Typed integration for JavaScript services. `npm install @netriskscan/sdk` |
| [NetRiskScan CLI](https://github.com/TeamQQ/netriskscan-cli)                  | Terminal checks and automation. `npx netriskscan-cli check 8.8.8.8`       |
| [Python SDK](https://github.com/TeamQQ/netriskscan-sdk-python)                | Python integrations. `pip install netriskscan`                            |
| [.NET SDK](https://github.com/TeamQQ/netriskscan-sdk-dotnet)                  | C# and .NET integrations. `dotnet add package NetRiskScan`                |
| [NetRiskScan Website](https://www.netriskscan.com/)                           | Interactive IP risk checks and product resources.                         |

## FAQ

### How do I check IP reputation in JavaScript or TypeScript?

Install `@netriskscan/sdk` and call `client.checkIp(ip)` in your backend. Read `result.risk.index`,
`result.risk.band` and `result.flags`. The built-in declarations type the results in TypeScript.

### How do I detect proxy, VPN or Tor traffic in Node.js?

Read `flags.proxy`, `flags.vpn` and `flags.tor`. Use `flags.proxyType` for the reported proxy
classification and preserve `null` as unknown. The Developer API supplies the detection signals,
including Tor exit-node intelligence when available.

### How do I identify datacenter IPs and look up the ASN?

Read `flags.datacenter`, `network.asn` and `network.organization` from the same
[IP lookup response](#ip-risk-response).

### Can I use the SDK on Cloudflare Workers, Bun or Deno?

Yes. All three provide the standard `fetch` the SDK uses. Store the key server-side and pass it
explicitly to the client. See [Supported Runtimes](#supported-runtimes).

### Can I make several lookups in one SDK call?

Call [`checkMany()`](#batch-processing) to run concurrent single-IP lookups and receive one result
per input address. The same query-unit rules apply to every lookup.

## Contributing

See [CONTRIBUTING.md](https://github.com/TeamQQ/netriskscan-sdk-js/blob/main/CONTRIBUTING.md).
The SDK tests use mocked HTTP and fake keys.

```bash
npm ci
npm run lint
npm run typecheck
npm test
npm run build
```

## License

[MIT](https://github.com/TeamQQ/netriskscan-sdk-js/blob/main/LICENSE) © NetRiskScan
