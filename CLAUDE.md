# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

`payplug/unified-plugin-core` is a PHP library providing core foundations shared across Payplug
e-commerce plugins (e.g. PrestaShop). Beyond the scaffolding — composer manifest, PSR-4 directory
skeleton, static analysis, code style, git hooks, test harness, CI, and a Dockerized dev
environment — the library now provides: a domain exception hierarchy under `src/Exceptions/`;
six utility classes under `src/Utilities/Helpers/` (`AmountHelper`, dependency-free, converts a
major-unit amount to and from minor units of its currency, zero-decimal currencies included;
`PhoneHelper`,
backed by `giggsey/libphonenumber-for-php`, the library's first real runtime dependency — see
"Constraints to preserve" for what that changed; `PkceHelper`, dependency-free; `ExecCodeMapper`,
dependency-free, maps a Payplug execCode to a `PaymentOutcome`; `WebhookNotificationHelper`,
dependency-free, verifies and parses an asynchronous payment notification; and `Assert`,
dependency-free, shared empty/negative/positive field checks reused by `CommonFieldsDtoValidator`/
`OperationData`/`TokenOutput`); durable,
direction-agnostic value types under `src/DataValues/` (`PaymentOutcome`, payment-result constants;
`AuthorizationType`, authorization-only creation types; `DomainAssociationEnvironment`, the Payplug
platform an Apple Pay domain-association file comes from; `OperationData`, the validating
persistence value object `IPaymentRepository` will work with);
six internally-produced value objects under `src/Output/` (`TokenOutput`, validating OAuth2 token
value object; `AuthorizationRequestOutput`, unvalidated PKCE redirect output; `PaymentOutput`,
unvalidated payment-creation output, also carrying the alias identifier created or reused by
that call; `CaptureOutput`/`CancellationOutput`, the capture/cancellation outputs; `DomainAssociationRefreshResult`,
the outcome of an Apple Pay domain-association refresh); the 9 core interfaces under
`src/Contracts/`
(`ILogger`, `IConfigurationRepository`, `IPaymentRepository`, `IOrderStateMutator`, `ILock`,
`ITokenCache`, `IOAuthHttpClient`, `IUnifiedApiHttpClient`, `IDomainAssociationStorage`) that
define the boundary between UPC
and each consuming CMS plugin, plus `PaymentRequestPayload` (moved here from `Dto/`, see that
bullet below for why it's still a plain descriptive name rather than following the `I`-prefix
convention the other 9 use); `src/Auth/` (`OAuth2Client`, `TokenManager`) implementing the
OAuth2/PKCE and client-credentials flows against the identity provider; `src/Services/`
(`AbstractUnifiedApiService`, `UnifiedApiPaymentService`) using
that JWT to call the Unified API to fetch a payment (PRE-3576) and, as of PRE-3587, to
create/confirm one from a hosted-fields token, producing a `PaymentOutput` — as of PRE-3590,
that same call also creates or pays with a card alias, via either of two caller-built input DTOs
(`HostedFieldDto` or `PaymentDto`) sharing one `PaymentRequestPayload` interface — and, as of
PRE-3590's follow-up rework, the payment-creation method `createPayment()` (renamed from its
original name) lives directly on `UnifiedApiPaymentService` itself rather than on a separate
sibling service, which no longer exists. `UnifiedApiPaymentService` also exposes `createRefund()`
(PRE-3589) for a full or partial refund of a payment; and, as of the authorization/capture/
cancellation lifecycle ticket, `capturePayment()` and `cancelPayment()` for capturing (immediately
or in a later, deferred call, one or several times, full or partial) or cancelling (full by
default, partial when an amount is given) a payment or authorization, producing a `CaptureOutput`/
`CancellationOutput` respectively — an authorization itself is not a new call at all, just
`createPayment()` with `CommonFieldsDto::$capture` set to `false`, optionally alongside the new
`partialAuthorization` flag and/or `AuthorizationType`. `src/Services/` also holds
`DomainAssociationService` (PRE-3655), the one unauthenticated service: it fetches, validates and
stores the Apple Pay domain-association file of the production or QA Payplug platform, which each
plugin serves on its `.well-known` route;
and two more
categories: `src/Dto/` (`HostedFieldDto`, `hfToken`-driven hosted-fields payment, optionally also
creating an alias via `recurringMode`; `PaymentDto`, paying with an already-created alias instead,
no `hfToken` at all; `BillingDto`/
`ShippingDto`, the payment's optional `billing`/`shipping` blocks, each composing an `AddressDto`
for their shared nested `address` sub-object and a `ContactDto` for their shared name/phone
fields, wired in via `CommonFieldsDto::$billing`/`$shipping`);
`src/Traits/` (`BuildsCommonPayloadBody`, shared by `HostedFieldDto`/`PaymentDto`;
`OmitsNullPropertiesFromArray`, shared by `AddressDto`/`ContactDto`/`ShippingScheduleDto`)
and
`src/Validators/`
(`HostedFieldDtoValidator`, `PaymentDtoValidator`, and `CommonFieldsDtoValidator`, which check
`HostedFieldDto`, `PaymentDto`, and `CommonFieldsDto` respectively before use; and
`DomainAssociationValidator`, which checks an Apple Pay domain-association file).

## Commands

All commands run inside a `unified-plugin-core-dev` Docker image (PHP 7.4-cli + Composer, matching
the CI quality baseline) via a bind mount, so no local PHP/Composer install is required — just a
running Docker daemon. The image builds automatically the first time any target runs.

- `make install` — `composer install` inside the container (also runs
  `vendor/bin/captainhook install --force` via Composer's `post-install-cmd`)
- `make test` — run the unit PHPUnit suite (`vendor/bin/phpunit --testsuite=unit`)
- `make test-integration` — run the integration PHPUnit suite (`vendor/bin/phpunit
  --testsuite=integration`); first real test landed in PRE-3576
  (`tests/Integration/UnifiedApiPaymentServiceTest.php`, requires VPN access) — copy
  `.env.example` to `.env` and fill in the `UPC_IT_*` values (identity-provider + Unified API
  credentials/URLs); the target passes `--env-file .env` to `docker run` when the file exists, and
  the test itself calls `markTestSkipped()` when any required var is unset
- `make coverage` — run the PHPUnit suite with code coverage (PCOV, installed in the Docker image),
  writing a Clover XML report to `build/logs/clover.xml` (`build/` is gitignored); this is what CI's
  `coverage` job feeds to SonarCloud
- `make stan` — PHPStan level 8 analysis (`phpstan.neon`)
- `make cs-lint` — PHP-CS-Fixer dry-run diff, no changes written
- `make cs-fix` — PHP-CS-Fixer, applies fixes
- `make quality` — `cs-lint` + `stan` + `test` in sequence (mirrors the CI `quality` job)
- `make shell` — interactive `bash` in the dev container; use this to run a single test or any
  other one-off command, e.g. `vendor/bin/phpunit tests/ScaffoldingTest.php` or
  `vendor/bin/phpunit --filter testMethodName`
- `make build` — rebuild the Docker image explicitly (rarely needed; other targets depend on it)
- `make verify-71` — the only target that actually exercises the PHP 7.1 runtime floor.
  Composer itself refuses to run below PHP 7.2.5, and this repo's own `composer.json`
  `require.php` (`>=7.4`) is a build-tooling floor, not a runtime one — so there is no
  meaningful "install under PHP 7.1" for this project. Instead: installs a `--no-dev`
  vendor tree (what actually ships to merchants — dev tooling never bundles into the
  plugin ZIP) into a separate `vendor-nodev/` via `COMPOSER_VENDOR_DIR`, without
  touching the main dev `vendor/`, then boots it under a real `php:7.1-cli` container
  (`Dockerfile.php71-check`, no Composer needed there) and runs `php -l` on `src/`/
  `tests/` plus `scripts/verify-php71-smoke.php` (a plain, 7.1-syntax script — it can't
  use PHPUnit, which itself needs PHP ≥7.3). Run this after touching `composer.json` or
  any dependency version.

## Architecture

- PSR-4 autoload root: `PayplugUnifiedCore\` → `src/`; dev-only autoload root:
  `PayplugUnifiedCore\Tests\` → `tests/`.
- `src/` is organized into top-level categories: `Auth/`, `Contracts/`, `DataValues/`, `Dto/`,
  `Exceptions/`, `Output/`, `Services/`, `Traits/`, `Utilities/Helpers/`, `Validators/`. New code should
  generally land under an existing matching category — a new top-level category is for when
  there's a real, growing need for one (as `Dto/`/`Validators/` were split out from
  `Models/`/`Utilities/Helpers/`, and `Models/` itself later replaced entirely by `DataValues/` and
  `Output/`, once distinguishing "durable value with its own lifecycle" from "caller-built input"
  from "internally-produced output" stopped being a distinction worth blurring), not for a single
  one-off class. `Models/` no longer exists as a category — every class that lived there moved to
  `DataValues/` or `Output/` (see those bullets below for which, and why).
- `Exceptions/` holds the domain exception hierarchy: `PayplugException` (base, extends
  `\Exception` directly) and twenty-seven subtypes — `RefundAmountException`, `PaymentNotFoundException`,
  `InvalidPhoneNumberException`, `CardOperationException`, `ApiException`,
  `InvalidOperationDataException`, `InvalidTokenException`, `InvalidNotificationException`,
  `InvalidHostedFieldException`, `InvalidCommonFieldsException`, `InvalidPaymentException`
  (PRE-3590, thrown by `PaymentDtoValidator` — `PaymentDto` has its own validation rules distinct
  from `HostedFieldDto`'s, so it gets its own exception type rather than reusing
  `InvalidHostedFieldException`), `OperationNotFoundException`, `InvalidRefundRequestException`
  (PRE-3589, thrown by `createRefund()` when `orderId`/`description` is
  empty, checked locally before any HTTP call since `ApiException` only carries the HTTP status,
  not which field the API's own response said was missing; `submerchantExternalId` was checked the
  same way until 2026-09-04, when it became optional — see the `createRefund()` section below),
  and, added for the authorization/capture/cancellation lifecycle ticket: `InvalidCaptureRequestException`/
  `CaptureAmountException` and `InvalidCancellationRequestException`/`CancellationAmountException`
  (the same local-validation pair `InvalidRefundRequestException`/`RefundAmountException`
  established for `createRefund()`, one pair per operation, thrown by `capturePayment()`/
  `cancelPayment()` before any HTTP call for an empty `orderId`/`description` or a
  zero-or-negative `amount`), and nine business-outcome subtypes normalized from the Unified API's
  own response by a shared private classifier,
  `UnifiedApiPaymentService::assertOperationSuccess()` (see the `Services/` section below for the
  exact classification order): `AuthorizationExpiredException`, `PaymentAlreadyCapturedException`,
  `PaymentAlreadyCancelledException`, `AmountExceedsAvailableException`, `OperationConflictException`
  (HTTP 409, or an execCode signalling a duplicate/replayed request on an otherwise-2xx response —
  a concurrent or repeated capture/cancellation on the same payment),
  `PartialCancellationNotAllowedException` (a partial `cancelPayment()` call rejected because the
  account's contract doesn't have partial cancellation enabled),
  `PaymentNotVoidableException`/`PaymentNotCapturableException` (a `cancelPayment()`/
  `capturePayment()` call rejected because the payment is no longer in a state that operation can
  apply to — kept separate from `PaymentAlreadyCapturedException`/`PaymentAlreadyCancelledException`
  since the Unified API's own rejection message for this case does not distinguish which of those
  two states caused it), and `MultipleCaptureNotAllowedException` (every `capturePayment()` call
  after the first against the same authorization rejected as a duplicate, regardless of `amount`/
  `orderId`/`description` — the account/processor does not support capturing that authorization
  more than once; kept distinct from `OperationConflictException` since it reflects that
  capability limit rather than a literal replay of an identical request). An issuer refusal reuses
  the pre-existing `CardOperationException` — its first real usage — rather than adding a
  dedicated type, since that exception already existed in the hierarchy for exactly this purpose and
  nothing about
  it is capture/cancellation-specific. `InvalidCurrencyException` (PRE-3724) is thrown by
  `AmountHelper::toCents()`/`fromCents()` for an empty or malformed currency code (see
  `Utilities/Helpers/` below) — the closest precedent is `InvalidPhoneNumberException`, a helper
  rejecting a malformed input. Each subtype in this hierarchy remains
  a plain marker class extending `PayplugException` directly, with no custom constructor or
  properties, so CMS plugins can catch specific error types instead of a generic exception. Any
  future addition to this hierarchy should follow the same pattern: one class per file, no PHP
  7.1-incompatible syntax, and a matching test in `tests/Exceptions/` verifying the `instanceof`
  chain and the inherited message/code/previous constructor contract. Because PHPStan level 8
  includes the `phpstan-phpunit` extension, an
  `assertInstanceOf()` check against a statically-provable `extends` relationship needs an inline
  `// @phpstan-ignore-next-line staticMethod.alreadyNarrowedType` comment directly above it (see
  any file in `tests/Exceptions/` for the exact pattern) — the assertion is kept as a regression
  guard, not removed.
- `DataValues/` (formerly folded into `Models/`, split into its own category once the vocabulary
  needed distinguishing from `Dto/`/`Output/` below) holds durable, direction-agnostic value
  types — not the input to one specific call or the output of another, but data with a life of its
  own. `PaymentOutcome` is a non-instantiable constants container (`final class` + private
  `@codeCoverageIgnore`d constructor, same pattern as the `Utilities/Helpers/` classes below)
  holding 6 string constants (`PAID`, `AUTHORIZED`, `CAPTURE_REQUIRED`, `THREE_DS_PENDING`,
  `REFUNDED`, `FAILED`) — a PHP 7.1 stand-in for a PHP 8.1 `enum` — plus `isValid(string $value):
  bool`. `AuthorizationType` (added for the authorization/capture/cancellation lifecycle ticket,
  same pattern) holds the Unified API's `operation.authorizationType` values for an
  authorization-only creation (`CommonFieldsDto::$capture === false`): `PRE_AUTHORIZATION`
  (`'pre_authorization'`) and `FINAL_AUTHORIZATION` (`'final_authorization'`) — the API accepts
  either casing, so `isValid()` compares case-insensitively even though the constants themselves
  use lower snake_case as the canonical form. `DomainAssociationEnvironment` (PRE-3655, same
  pattern) holds the Payplug platforms an Apple Pay domain-association file can come from:
  `PRODUCTION` (`'production'`, `secure.payplug.com`) and `QA` (`'qa'`, Payplug's QA platform,
  `secure-qa.payplug.com`). Each value selects a source URL on `DomainAssociationService` and an
  expected pspId on `DomainAssociationValidator`, both frozen in UPC; the plugin passes the platform
  it already talks to, the same one as its `baseUrl`. Unlike `AuthorizationType`, `isValid()` is an
  exact, case-sensitive match: the value selects a frozen URL/pspId pair rather than echoing an API
  field, so only the constants themselves are accepted. Added after the first PR review round,
  when a QA file (with its own pspId) turned out to exist next to the production one; the first
  version accepted the production file only. `OperationData` is the persistence value object
  `IPaymentRepository` (PRE-3467, not yet
  implemented) will work with: public properties (`operationId`, `execCode`, `outcome`, `amount`,
  `orderId`, each with a `/** @var */` docblock — PHP 7.1 predates typed properties) set through a
  validating constructor. Per this library's "never trust external I/O" rule, `OperationData`'s
  constructor is the validation boundary — it rejects an empty `operationId`/`execCode`/`orderId`,
  a negative `amount`, or an `outcome` that isn't a `PaymentOutcome` constant, throwing the new
  `InvalidOperationDataException` (6th subtype in the `Exceptions/` hierarchy above). `execCode`
  is typed `string`, not `int`: Payplug's execution-codes documentation describes it as a numeric
  string (e.g. `"4001"`, `"6003"`) from an open-ended, growing catalog, so only non-emptiness is
  validated, not a specific digit pattern. `amount` is an `int` in minor units of the payment's
  currency, matching `AmountHelper::toCents()`'s output convention. **Placement note** (an explicit overlap call, not
  an oversight): `WebhookNotificationHelper::parse()` produces an `OperationData` from a parsed
  webhook payload, which reads as `Output/`-shaped — but that's not its whole story. It's also
  exactly what `IPaymentRepository::save()`/`getByOrderId()`/`getByOperationId()` persist and
  re-fetch: durable state with a life beyond any single call, not a one-off call result. That's
  `DataValues/`'s defining trait, so that's where it stays. Matching tests in `tests/DataValues/`.
- `Output/` holds value objects produced entirely internally by some UPC method rather than built
  by the caller — the opposite direction from `Dto/` below, which the caller builds. Whether the
  constructor itself validates varies by class, unlike a hard category rule: `TokenOutput`
  (PRE-3563, named `Token` before this ticket's `DataValues/`/`Output/` split) is the validating
  value object for a freshly-minted OAuth2 token response (`accessToken`, `expiresIn`, `tokenType`,
  and since PRE-3631 a nullable `idToken`, each with a `/** @var */` docblock), constructed only
  from data that has already crossed UPC's external boundary (an OAuth2 token-endpoint response) —
  its constructor rejects an empty `accessToken`/`tokenType` or a non-positive `expiresIn`,
  throwing the new `InvalidTokenException` (7th subtype in the `Exceptions/` hierarchy).
  `idToken` is the deliberate exception to that validation: it is the OpenID Connect ID token,
  which only an authorization-code exchange requested with the `openid` scope returns, and it is
  the *only* place a logged-in person's identity (their email, via the `email` claim) surfaces —
  an access token authorizes an account without naming a user. Because the client_credentials
  grant authenticates a machine and never carries one, `idToken` is a 4th constructor argument
  defaulting to `null` and is asserted on by nothing; requiring it would reject a perfectly usable
  client-credentials response, and the 4th-argument-with-default shape keeps every pre-PRE-3631
  caller source-compatible. Added for the Sylius plugin's PRE-3631, which displays the connected
  PayPlug account's email on its gateway-configuration admin screen; consumers decode the claim
  themselves, UPC does not parse the JWT. `AuthorizationRequestOutput` (PRE-3563, named
  `AuthorizationRequest` before the split) is the output of `OAuth2Client::buildAuthorizationUrl()`
  (`url`, `state`, `codeVerifier`) — unlike `TokenOutput`, its constructor holds no validation at
  all, since it's produced entirely internally by `OAuth2Client` and never itself reflects an
  external response. `PaymentOutput` (PRE-3587, named `HostedPaymentResult` before the
  `DataValues`/`Output` split, renamed again as part of PRE-3590's service-merge rework) is the
  output of `UnifiedApiPaymentService::createPayment()` (`status`, `body`, `redirectUrl`,
  `redirectHtml`, `aliasId`) — same unvalidated-constructor reasoning as `AuthorizationRequestOutput`,
  since it's produced entirely internally from a Unified API response the service has already
  checked for a 2xx status. `redirectUrl`/`redirectHtml` are the two derived 3DS-pending fields,
  both null on a direct success. Per the Unified API's own 3DS doc
  (advanced-payment-scenarios-and-features/3d-secure-implementation/using-payplugs-3ds-module),
  a pending challenge is signalled by `execCode=0001` alongside a `redirect` object shaped one of
  two ways: `redirect.html` (Base64-encoded, "recommended for web" — decoded here into
  `redirectHtml`, the raw HTML the CMS plugin must inject into its own page; it contains a
  self-submitting form that sends the end user to the bank's challenge page) or `redirect.url` +
  `redirect.postParams` (only when the request set `card.threeDSecure.displayMode=raw` — this
  library only extracts the bare `redirect.url` into `redirectUrl`; `postParams` isn't extracted,
  since nothing requests raw mode yet). `aliasId` (PRE-3590) is a third, independent derived field,
  computed from the response body's `paymentMethod.storedId`, falling back to `paymentMethod.id`
  (PRE-3717, see `createPayment()` in `Services/` below) (nullable): the alias identifier the
  operation just created (`hfToken` + `paymentMethod.saveFutureUsage`) or reused (`aliasId`-based
  payment), `null` when the operation didn't involve an alias at all — and, under the current
  contract, also for an `aliasId`-based payment, whose response no longer echoes the alias back
  (observed on staging 2026-10-06), so a caller must rely on the alias it sent rather than on this. None of the three fields maps
  to a `PaymentOutcome` constant — that mapping, for the asynchronous webhook/3DS-return
  confirmation that comes later, is PRE-3588's job, not this ticket's. `maxCaptureDate` and
  `remainingCapturableAmount` (added for the authorization/capture/cancellation lifecycle ticket)
  are two more trailing, defaulted constructor parameters (same source-compatibility reasoning as
  `TokenOutput::$idToken`), only meaningful for an authorization-only creation
  (`CommonFieldsDto::$capture === false`) — `createPayment()` leaves both `null` for a direct
  payment. `maxCaptureDate` is read straight off the response's own top-level field.
  `remainingCapturableAmount` at creation time is the freshly authorized amount itself (nothing has
  been captured yet) rather than a subtraction, unlike the derived field of the same name on
  `CaptureOutput` below — read from the response's own `amount` field ahead of `requestedAmount`,
  since a `partialAuthorization` response (see `Dto/` below) makes the two differ: `amount` is
  what the issuer actually approved, `requestedAmount` only what was asked for.

  `CaptureOutput` and `CancellationOutput` (both added for the authorization/capture/cancellation
  lifecycle ticket) are the outputs of `UnifiedApiPaymentService::capturePayment()`/
  `cancelPayment()` respectively — same unvalidated-constructor reasoning as `PaymentOutput`.
  `CaptureOutput` holds `status`/`body` plus `capturedAmount`/`requestedAmount`/`maxCaptureDate`
  read directly off the response's own `amount`/`requestedAmount`/`maxCaptureDate` fields, and its
  own derived `remainingCapturableAmount` (`requestedAmount - capturedAmount`, floored at `0`, only
  when both are present) — computed on the reading that `amount` on a capture response is the
  cumulative amount captured so far on the payment (matching `requestedAmount` staying the fixed,
  originally authorized amount across every capture call), which is what keeps this field correct
  across several successive partial captures against the same authorization.
  `CancellationOutput` holds `status`/`body` plus `cancelledAmount`/`requestedAmount` and its own
  derived `remainingCancellableAmount`, read and computed the same way. Matching tests in
  `tests/Output/`.

  Two caveats on these two derived fields, documented directly on each class rather than resolved
  (flagged post-review, PRE-3670; neither confirmed against a real success response — only the
  rejection path is covered by integration tests so far): (1) `CaptureOutput::$remainingCapturableAmount`'s
  own reasoning above ("`requestedAmount` staying the fixed, originally authorized amount") is
  itself unverified under a **partial authorization** specifically — if the capture response's
  `requestedAmount` instead reflects the amount originally *requested* at creation rather than the
  amount actually *authorized* (the two differ exactly when the issuer approved less than asked —
  see `PaymentOutput::$remainingCapturableAmount` above, which does account for this at creation
  time by preferring `amount` over `requestedAmount`), this field would overstate what remains
  capturable after any capture against a partially-authorized payment. (2)
  `CancellationOutput::$remainingCancellableAmount` doesn't subtract any amount already captured
  against the authorization: `requestedAmount - cancelledAmount` is only correct when nothing was
  captured first — e.g. 1000 authorized, 600 captured, a 400 cancellation of the remainder reports
  `1000 - 400 = 600` remaining cancellable, when the true remaining balance is `0`. Given
  `cancelPayment()`'s own documented requirement that `$amount` be the *exact* remaining balance
  once any capture has occurred, neither field should be reused to build a follow-up
  `capturePayment()`/`cancelPayment()` call without independently confirming the real remaining
  balance.

  `DomainAssociationRefreshResult` (PRE-3655) is the output of
  `DomainAssociationService::refresh()` (see `Services/` below): `status`, one of the string constants `STATUS_UPDATED` (`'updated'`),
  `STATUS_UNCHANGED` (`'unchanged'`) and `STATUS_FAILED` (`'failed'`) — strings rather than ints so
  an adapter can log or display them directly — and `error`, an English sentence, `null` unless the
  refresh failed; plus `isFailed(): bool`. `error` may embed a raw exception message from the CMS
  HTTP client or storage, so it must be escaped when displayed (stated on the property and in the
  class docblock example; see `DomainAssociationService` below). Unvalidated like its siblings, but
  unlike them its constructor is private: the named constructors `updated()`, `unchanged()` and
  `failed(string $error)` are the only way to build one, and they set `error !== null` exactly when
  the status is `STATUS_FAILED`, without any validation code. That is how it is built, not a
  guarantee: both properties stay public and writable, like in the other `Output/` classes. Named
  `RefreshResult` in the first version of PRE-3655, renamed before release so it cannot be mistaken
  for a token-refresh result (`TokenManager::refreshToken()`). There is no error code next to the
  sentence. Matching test in `tests/Output/`.
- `Dto/` is a category of its own — split out from `Models/` once more than one DTO was expected,
  rather than growing `Models/` indefinitely (see the top-level-categories bullet above). Holds
  ten classes, all assembled by the CMS plugin itself as input to a
  payment-creation call, with the same unvalidated-constructor reasoning as
  `AuthorizationRequestOutput`/`PaymentOutput` in `Output/` (validation is a separate step —
  `HostedFieldDtoValidator`/`PaymentDtoValidator`/`CommonFieldsDtoValidator`, see `Validators/`
  below — rather than folded into construction). Both `HostedFieldDto` and `PaymentDto` implement
  the `PaymentRequestPayload` interface (see `Contracts/` below — moved there from this category)
  and `use` the `BuildsCommonPayloadBody` trait (see `Traits/` below). `BrowserDto` (`ip`, `referrer`,
  `userAgent`, all required constructor parameters) and `CustomerDto` (`id`, `email`, both
  required) hold end-user context reusable by any future payment-method DTO, not just
  hosted-fields — real Unified API payloads for raw-card and Apple Pay payments both carry the
  identical `browser`/`customer` shape. Requiring all their fields as constructor parameters
  (rather than a loose array) is what actually enforces the Unified API schema's "all sub-fields
  present together or none" rule now: a partial `BrowserDto`/`CustomerDto` can't be constructed, so
  `HostedFieldDtoValidator` no longer needs to check for that shape at runtime. Both expose
  `toArray(): array` for `HostedFieldDto`/`PaymentDto`'s `createPayloadBody()` to call.
  `BrowserDto::toArray()` (PRE-3713) is not a straight property dump: the Unified API caps
  `browser.ip` at 15 characters (an IPv4's maximum length) and rejects an IPv6 address, so any
  `ip` containing a `:` is serialized as `0.0.0.0` instead — even a short one like `::1`, so the
  rule is "IPv6 never reaches the API" rather than a length check. The colon test is deliberately
  broader than `filter_var(..., FILTER_FLAG_IPV6)`, which rejects a zone-suffixed address such as
  `fe80::1%eth0` and would let it through untouched. Nothing else about the IP is validated, and
  the public `$ip` property keeps the caller's original value — only the serialized payload
  changes, so the fallback covers both `HostedFieldDto` and `PaymentDto` without any signature
  change.
  `AddressDto` (`line`, `city`, `country`, `state`, `zipCode`, all optional constructor parameters
  defaulting to `null`) models the `address` sub-object nested identically under a payment's
  optional `billing`/`shipping` blocks, per the Unified API's aliasing doc
  (advanced-payment-features/save-a-card/using-payplug-aliasing) — unlike `BrowserDto`/
  `CustomerDto`, the schema has no "all sub-fields together or none" rule for this one (every field
  is individually optional), so it takes the opposite shape: all-nullable constructor parameters,
  and `toArray(): array` (via the `OmitsNullPropertiesFromArray` trait, see `Traits/` below) omits
  whichever fields are still `null` instead of always emitting the
  full set. `ContactDto` (`firstName`, `lastName`, `phone`, `mobilePhone`, same all-nullable
  pattern) factors out the one sibling-field group `BillingDto`/`ShippingDto` share identically —
  split out once `ShippingDto`'s own constructor grew to 10 parameters and tripped SonarCloud's
  `php:S107` ("too many parameters") check. Distinct from `CustomerDto` (`id`/`email`, both
  required together, identifying the payer for the top-level `customer` risk/3DS context sent
  alongside every payment): `ContactDto` is billing/shipping contact detail nested only inside
  those two optional blocks — a future payment method needing "who is paying" should compose
  `CustomerDto`, not this one. `ShippingScheduleDto` (`addressType`, `timeFrame`, `addressDate`,
  same all-nullable pattern) factors `ShippingDto`'s own remaining "delivery scheduling" trio out
  of its constructor too — a durable domain grouping (these three describe when/how a shipment is
  delivered), not just a second parameter-count workaround, and what gives `ShippingDto`'s
  constructor real headroom below `php:S107`'s limit rather than landing exactly on it the way the
  `ContactDto` extraction alone would have. `billing`/`shipping` are modeled as their own DTOs,
  matching the API's actual architecture rather than
  treating `address` as the top-level shape: `BillingDto` composes an `AddressDto` (its `$address`
  property), a `ContactDto` (its `$contact` property), plus its own remaining sibling field
  (`title`) — a 3-parameter constructor, never near `php:S107`'s limit itself (it composes
  `ContactDto` deliberately, for consistency with `ShippingDto`, not because of its own
  complexity); `ShippingDto` is its sibling, composing the same `AddressDto`/`ContactDto` pair plus
  a `ShippingScheduleDto` (its `$schedule` property) and its own remaining sibling fields (`email`,
  `companyName` — no `title`) — a 5-parameter constructor. All four (`AddressDto`, `ContactDto`,
  `ShippingScheduleDto`, and by extension `BillingDto`/`ShippingDto`) follow the same
  all-nullable-parameters-and-omit-when-null pattern, and `BillingDto`/`ShippingDto` each flatten
  their composed `ContactDto`/`ShippingScheduleDto::toArray()` results directly into their own
  `toArray()` (via `array_merge()`, after the `"address"` key) rather than nesting them under a
  `"contact"`/`"schedule"` key — matching the Unified API's own flat shape (`billing.firstName`,
  not `billing.contact.firstName`) — so a `BillingDto`/`ShippingDto` instance's `toArray()` is
  already the exact `"billing"`/`"shipping"` body value, with no further wrapping needed by any
  caller. Matching tests in `tests/Dto/`.
  `CommonFieldsDto` holds the payment-creation fields common to every payment method —
  `accountId`/`amount`/`currency`/`orderId` as required constructor parameters, plus
  `submerchantExternalId` as an optional nullable fifth one (added by PRE-3587 for
  marketplace/sub-merchant routing; made optional on 2026-09-04, once it was established that the
  field belongs to the UDV/MID configuration for the payment's *currency* — the EUR configurations
  require one, the other-currency ones have none — rather than to any payment method. It stays a
  constructor parameter rather than moving to a public property like the other optional fields
  purely to keep existing positional 5-argument callers, notably the PrestaShop plugin's EUR flows,
  working unchanged. `BuildsCommonPayloadBody` omits the key entirely when it is null **or an
  empty string** — a CMS reading an unset value out of its own settings storage yields `''` far
  more often than a real `null`, and `''` is rejected by the API just as a foreign submerchant is,
  so the two are treated identically rather than only `null` being honored),
  `description`/`capture` (default `true`)/`descriptor`/`notificationUrl`/`extraData`/`billing`/
  `shipping`/`successUrl`/`cancelUrl`/`partialAuthorization`/`authorizationType` as public
  properties set by direct assignment after construction (`successUrl`/`cancelUrl` added to carry
  the 3DS/SCA challenge's redirect-return URLs; `billing`/`shipping`, typed
  `?BillingDto`/`?ShippingDto`, added to carry those two blocks — see `BuildsCommonPayloadBody`
  below; `partialAuthorization` and `authorizationType`, both added for the authorization/capture/
  cancellation lifecycle ticket and only meaningful alongside `capture === false`:
  `partialAuthorization` (`bool|null`) lets the card issuer approve less than `$amount` instead of
  declining outright; `authorizationType` (`string|null`) holds one of `AuthorizationType`'s
  constants) — reusable the same way `BrowserDto`/`CustomerDto` are.
  `description` stays nullable and settable after construction like the other optional fields
  (kept that way rather than promoted to a required constructor parameter, to avoid a breaking
  change for existing callers) — but unlike them it's never conditionally omitted from the body:
  a real staging request that left it unset came back `400 Bad Request` — `"The parameter
  \"description\" is missing."` — despite the Unified API's own docs describing it as optional, so
  `BuildsCommonPayloadBody` (see `Traits/` below) sends the key (even `null`) unconditionally
  instead.
  `HostedFieldDto` implements `PaymentRequestPayload` (see `Contracts/` below), `use`s
  `BuildsCommonPayloadBody` (see `Traits/` below), and
  composes all three (`CommonFieldsDto $common`, `?BrowserDto $browser = null`, `?CustomerDto
  $customer = null`) plus its own payment-method-specific fields (`string $hfToken`, `?string
  $recurringMode = null`, `?array $paymentMethod = null`) — a 6-parameter constructor. `hfToken` is
  required (non-nullable): a hosted-fields payment cannot exist without one, and (PRE-3590, revised)
  it never coexists with an alias identifier on this object at all — see `PaymentDto` below for that
  flow, kept on a separate DTO instead of a nullable/mutually exclusive pair of fields on this one,
  so the constraint holds by construction rather than by a runtime check (an earlier version of
  this ticket tried `hfToken`/`aliasId` as two nullable fields on this same class with a validator
  enforcing "exactly one"; reverted after review in favor of the two-DTO split). `recurringMode` is
  the one field this DTO kept for the alias-adjacent case: set alongside
  `paymentMethod.saveFutureUsage: true` to create an alias from this hosted-fields payment for
  future reuse; omitted otherwise. `paymentMethod` stays a plain array rather than its own DTO: for
  hosted-fields it's only ever `details` (fullName/selectedBrand/validityDate) plus
  `saveFutureUsage` — a real `PaymentMethodDto` would need to know what a raw-card flow needs too —
  a shape that isn't known yet, so it isn't guessed at; it must not set `id` directly
  (`HostedFieldDtoValidator`, see `Validators/` below, rejects that — `id` is `PaymentDto`'s
  concern). `createPayloadBody(): array` delegates the shared skeleton to
  `BuildsCommonPayloadBody::buildPayloadBody()`, passing its own `hfToken` (always present),
  `paymentMethod` (always present, see below) and `recurringMode` (only when non-null) as the
  payment-method-specific fields. As of PRE-3717 the token is sent **twice**: as
  `paymentMethod.hfToken` (first key of `paymentMethod`, merged ahead of the caller's own
  `paymentMethod` array; a caller-set `paymentMethod['hfToken']` is rejected by
  `HostedFieldDtoValidator`, see `Validators/` below) and as the top-level
  `hfToken`. The Unified API changed its contract (observed on staging 2026-10-05, confirmed
  intentional by the API team 2026-10-06, never announced to the plugin teams): it now reads the
  token from `paymentMethod.hfToken` and answers `400 INVALID_REQUEST` ("The parameter
  \"paymentMethod.card.code or ... paymentMethod.hfToken or COMPANY_ID or paymentMethod.storedId
  ...\" is missing.") to a request carrying it only at the top level. The top-level copy is kept for
  platforms still on the previous contract — staging accepts both together — and should be dropped
  once the API team confirms the previous contract is retired everywhere. Consequence:
  `paymentMethod` is never omitted from the body anymore, even when the caller passes `null`/`[]`
  (it then carries only `hfToken`). Matching tests in `tests/Dto/`.

  `PaymentDto` (PRE-3590, revised) is `HostedFieldDto`'s sibling for paying with an
  already-created alias — no `hfToken`, no card data at all. Implements `PaymentRequestPayload`
  and, like `HostedFieldDto`, `use`s `BuildsCommonPayloadBody` and composes the same
  `CommonFieldsDto`/`BrowserDto`/`CustomerDto` trio (a frictionless 3DS attempt on a saved alias
  still benefits from browser/customer context, and the common payment-creation fields are
  identical regardless of payment method). Constructor:
  `(CommonFieldsDto $common, string $aliasId, string $recurringMode, ?BrowserDto $browser = null,
  ?CustomerDto $customer = null, ?array $paymentMethod = null)` — `aliasId` and `recurringMode` are
  both required (the Unified API always needs both for this flow, unlike `HostedFieldDto`'s
  optional `recurringMode`). `paymentMethod` here is `array{details?: array{fullName?: string,
  selectedBrand?: string, validityDate?: string}}|null` — no `saveFutureUsage` in the shape, since
  creating an alias while paying with one makes no sense; it must not set `id` directly either
  (`PaymentDtoValidator` rejects that). `createPayloadBody()` always merges `aliasId` into both
  `paymentMethod['id']` and `paymentMethod['storedId']` (PRE-3717: the changed Unified API contract
  reads the alias from `paymentMethod.storedId` and rejects a request carrying it only as
  `paymentMethod.id`; `id` is kept for platforms still on the previous contract — staging accepts
  both together — same transition reasoning and removal condition as `HostedFieldDto`'s top-level
  `hfToken` above; a caller-set `storedId` is rejected by `PaymentDtoValidator`, like `id`) and
  passes both `paymentMethod` and
  `recurringMode` (unconditionally — both
  are guaranteed non-null by the constructor, unlike `HostedFieldDto`'s conditional inclusion) to
  the same `BuildsCommonPayloadBody::buildPayloadBody()`, otherwise identical in shape to
  `HostedFieldDto`'s method. Matching tests in `tests/Dto/`.
- `Contracts/` holds the 9 interfaces that define the boundary between UPC and each consuming CMS
  plugin (first real consumer: UHF/Sylius) — designed around what a CMS needs to provide, not
  around the not-yet-built Unified API's shape, so they survive that later transition intact. All
  9 are pure interfaces (no logic, nothing for PHPUnit to exercise — PHPStan level 8 verifies
  signatures statically instead), PHP 7.1-compatible, each with a class-level docblock sketching
  one Sylius and one WooCommerce implementation (illustrative only, not shipped code) instead of
  the single-call-site `<code>` example used by `Utilities/Helpers/`. `ILogger` (`debug`/`info`/
  `error`, each `(string $message, array $context = []): void`) is a structured logging sink
  decoupled from any CMS's native logger. `IConfigurationRepository` (`get(string $key): ?string`,
  `set(string $key, string $value): void`, `getClientId()`, `getClientSecret()`,
  `getPublicKeyId()`, `getPublicKeyValue()`, all `: string`) sources OAuth2 credentials and Hosted
  Fields public key material from each CMS's own settings storage. `IPaymentRepository`
  (`getByOrderId`/`getByOperationId(string): OperationData`, both `@throws
  PaymentNotFoundException` — the first user of that exception subtype, joined by
  `Services/UnifiedApiPaymentService` mapping a Unified API 404 onto it — plus
  `save(OperationData): void`, `markTreated(string): void`, `isTreated(string): bool`) persists
  `OperationData` and tracks webhook idempotency. `IOrderStateMutator`
  (`apply(string $orderId, string $outcome): void`) applies a `PaymentOutcome` to the CMS-native
  order — takes the order by ID rather than by CMS-native object, since Sylius's `OrderInterface`
  and WooCommerce's `WC_Order` share no common type to hint against, so each implementation loads
  its own native order internally. `ILock` (`acquire(string $key, int $ttlSeconds): bool`,
  `release(string $key): void`) is a per-operation mutex preventing a retried webhook from being
  processed concurrently with itself; `acquire()` returns `false` on contention rather than
  throwing, since a webhook retry hitting an already-held lock is routine, not exceptional.
  `ITokenCache` (`get(string $key): ?string`, `set(string $key, string $value, int $ttlSeconds):
  void`, `delete(string $key): void`) caches the OAuth2 JWT UPC will use against the future
  Unified API — the TTL/renewal timing is the caller's concern, this contract just stores a value
  for whatever TTL it's given. `IOAuthHttpClient` (`post(string $url, array $formParams, array
  $headers = []): array{status: int, body: string}`) is a narrow HTTP contract for OAuth2 token
  exchange only (PRE-3563). `IUnifiedApiHttpClient` (PRE-3576, extended PRE-3587) is a separate
  contract for calling the Unified API — `get(string $url, array $headers = []): array{status: int,
  body: string}` for reading resources (payment retrieval, via `Services/UnifiedApiPaymentService`)
  and `postJson(string $url, array $body, array $headers = []): array{status: int, body: string}`
  for creating them (hosted-fields/alias payment creation, via
  `Services/UnifiedApiPaymentService::createPayment()`) — kept distinct from `IOAuthHttpClient` rather than
  extending it, since token exchange (POST+form-encoded) and Unified API calls (GET/POST+bearer
  token+JSON) are different enough shapes that sharing one contract would blur both. `postJson` is
  named distinctly from `IOAuthHttpClient::post()` (not reusing "post") specifically so a class
  implementing both contracts — as `tests/Integration/Support/CurlHttpClient` does — never has to
  guess which body encoding a single shared method name should apply. `IDomainAssociationStorage`
  (PRE-3655; `readContent(): ?string`, `writeContent(string $content): void`, `readStatus(): array`,
  `writeStatus(array $status): void`; `writeStatus()` receives the full shape `array{lastAttemptAt:
  ?int, lastSuccessAt: ?int, lastError: ?string}`, while `readStatus()` declares every key optional,
  `array{lastAttemptAt?: ?int, lastSuccessAt?: ?int, lastError?: ?string}`, so an adapter returning
  `[]` or a partial record passes PHPStan without an ignore) stores the Apple Pay domain-association file and a status record for the
  plugin's diagnostics screen, in the CMS's own settings storage (options, a key/value table) —
  never as a real file under the web root, which would bypass the plugin's route. Its docblock
  lists the implementer's obligations: `readContent()` returns exactly what `writeContent()`
  received (no trim, re-encoding, BOM, newline normalisation or slashing; a column type that holds
  the full content), `readStatus()` may return an empty or partial array when nothing is stored,
  and any method may throw, since `DomainAssociationService` contains it; it also states that
  `lastError` may contain a raw exception message and must be escaped when displayed.
  `IConfigurationRepository` and `ITokenCache` were not reused: the first holds OAuth credentials,
  the second has TTL semantics the file does not have. `PaymentRequestPayload`
  (PRE-3590, moved here from `Dto/`) is a one-method interface — `createPayloadBody(): array` —
  implemented by both `HostedFieldDto` and `PaymentDto` (see `Dto/` above); it exists purely so
  `UnifiedApiPaymentService::createPayment()` (see `Services/` below) can accept either without a
  native PHP union type, which this repo's PHP 7.1 floor doesn't support. Housed here despite not
  following the other 9 interfaces' `I`-prefix convention: unlike those 9, which are the UPC↔CMS
  boundary specifically, this one is internal plumbing between two DTOs and one service — kept a
  plain descriptive name on purpose so it doesn't read as a tenth UPC↔CMS contract.
- `Utilities/Helpers/` holds small static utility classes — no CMS calls, no network calls; most
  are also dependency-free, but that's not a hard rule (see `PhoneHelper` below). The first one,
  `AmountHelper`, centralizes conversion between a major-unit float amount and the integer number
  of minor units of its currency
  (`toCents(float $amount, string $currency, int $mode = PHP_ROUND_HALF_UP): int`,
  `fromCents(int $cents, string $currency): float`)
  that was previously duplicated with divergent rounding behavior across the sibling CMS plugins
  (notably `ps_round` on the PrestaShop side). Pattern for this category: `final class` with a
  private, `@codeCoverageIgnore`d constructor (blocks instantiation without inflating the coverage
  denominator with an intentionally-empty body — PHP's constructor-visibility check throws before
  the body would ever execute, so a test calling it can never actually cover it) and public static
  methods only, each with a docblock `<code>` example showing a realistic plugin call site; a
  matching test in `tests/Utilities/Helpers/`. `toCents()`'s `$mode` parameter exists specifically
  because PrestaShop is the only sibling CMS that lets merchants configure their own rounding
  algorithm (`PS_ROUND_MODE`, consumed by `Tools::ps_round()`); WooCommerce/Magento 2/Sylius all
  hardcode PHP's default rounding and will simply never pass `$mode`. The mode only changes the
  outcome for genuinely ambiguous inputs landing exactly on a half-minor-unit boundary (e.g.
  `19.995` EUR, `1000.5` JPY) — an amount already decided to the currency's own number of decimals
  rounds identically under every mode — so callers should pass
  their own resolved rounding preference in rather than pre-rounding themselves. Because
  PHPStan's core stubs constrain `round()`'s `$mode` parameter to the literal type `1|2|3|4` (the
  `PHP_ROUND_HALF_*` constants), `toCents()`'s own `$mode` parameter needs a matching
  `@param 1|2|3|4 $mode` docblock annotation — a plain `@param int $mode` fails `make stan`; watch
  for an IDE/formatter silently "simplifying" it back.

  **Same result on every PHP version.** Up to PHP 8.3, `round()` corrected binary representation
  error on its own (`round(1.005 * 100)` gave 101); PHP 8.4 removed that, and the same call gives
  100. `toCents()` therefore pre-rounds the product to 15 significant digits (private `preRound()`,
  same `$mode`, only for magnitudes in `[1, 1e14[`, mirroring PHP <= 8.3) before the final
  `round()`. Do not "simplify" it back to a single `round()`: the lock-based jobs run PHP 7.4, so the
  regression would show only in CI's `tests-php8` job (PHP 8.5 leg). Locally, run the unit suite
  under PHP 8.4+ (e.g. in the `composer:2` image).

  **Currency handling (PRE-3724).** `$currency` is a required ISO 4217 alpha-3 code, compared
  case-insensitively after `strtoupper(trim())`. The conversion factor is 1 for a zero-decimal
  currency — the amount is sent to the Unified API as is (`toCents(1000.0, 'JPY') === 1000`,
  `fromCents(1000, 'JPY') === 1000.0`) — and 100 otherwise. The zero-decimal list lives in one
  `private const ZERO_DECIMAL_CURRENCIES` on `AmountHelper`: the ISO 4217 exponent-0 codes
  `BIF`, `CLP`, `DJF`, `GNF`, `ISK`, `JPY`, `KMF`, `KRW`, `PYG`, `RWF`, `UGX`, `VND`, `VUV`, `XAF`,
  `XOF`, `XPF` (`UYI` left out: an index unit, not a payment currency). Hard-coded rather than read
  from `ext-intl`, so the helper stays dependency-free. **Still to be confirmed with the Unified API
  team**: which of these currencies the API accepts and whether it expects each amount as is —
  notably `ISK`/`UGX`, which some PSPs treat as 2-decimal despite ISO, and the inverse case
  `HUF`/`TWD`; adjust the constant to their answer. Private on purpose, so the list can change
  without a BC concern. Validation, applied by both methods before any arithmetic: an empty code
  after trimming throws `InvalidCurrencyException` (`"currency must not be empty."`, via
  `Assert::notEmpty()`); anything other than exactly 3 ASCII letters (ISO numeric codes such as
  `978` included) throws `InvalidCurrencyException` (`"currency must be a 3-letter ISO 4217 code,
  got '<value>'."`); a well-formed code not in the list (`EUR`, `USD`, `XXX`, ...) uses the
  2-decimal factor without throwing — UPC holds no full ISO list, the API is the authority on
  accepted currencies. 3-decimal currencies (`BHD`, `IQD`, `JOD`, `KWD`, `LYD`, `OMR`, `TND`, in a private
  `THREE_DECIMAL_CURRENCIES` constant) are not supported and throw `InvalidCurrencyException`
  (`"currency '<CODE>' is a 3-decimal currency and is not supported."`) from both methods, rather than
  silently converting with the 2-decimal factor, which would be off by a factor of 10. Supporting them
  later means moving a code out of that constant and giving it a factor of 1000.
  `$currency` sits before `$mode` so the optional `$mode` stays last: `toCents(19.99, 'EUR')`,
  `toCents($total, $isoCode, (int) $psRoundMode)`. The method names keep "Cents" for continuity;
  their docblocks speak of minor units.

  **Breaking change shipped in a minor release (1.2.0).** Making `$currency` required changes both
  public signatures: `toCents()`'s second parameter is now `string $currency` instead of
  `int $mode`, and `fromCents()` gains a required second parameter. This is deliberate, and it ships
  in **1.2.0**, not a new major: every consuming plugin must add the order/payment currency to every
  `toCents()`/`fromCents()` call (amount read paths such as webhooks included) in the same change
  that moves it to the new signature. Note that `^1.1` already resolves to 1.2.0, so **every**
  plugin on `^1.x` is exposed to this on its next `composer update`: adopt the new signature, or cap
  the constraint (`~1.1.3`), before any update. In practice UPC is bundled into each plugin's ZIP
  and only updated alongside a plugin change, not through an automatic update. An
  unmigrated call fails loudly rather than silently mis-converting: under `strict_types`, an int
  `$mode` in the second slot is a `TypeError`; without it, the int is coerced to a numeric string
  that fails the format check and throws `InvalidCurrencyException`. A plugin that already
  special-cases zero-decimal currencies itself must drop that logic, or the amount is converted
  twice.

  **Amount-unit convention.** Every `int` amount in UPC — `CommonFieldsDto::$amount`,
  `OperationData::$amount`, the `$amount` parameter of `createRefund()`/`capturePayment()`/
  `cancelPayment()`, and the amounts on `PaymentOutput`/`CaptureOutput`/`CancellationOutput` — is
  in minor units of the payment's currency (cents for EUR, yen for JPY). UPC never rescales an
  amount at the API boundary: the CMS converts through `AmountHelper` with the order's currency,
  and the Unified API receives that integer unchanged.
- `PhoneHelper` (same `final class` + private-constructor pattern as `AmountHelper`) centralizes
  phone number normalization — `toE164(string $phone, string $countryCode, bool
  $requireRegionMatch = true): string` and `isMobile(string $phone, string $countryCode, bool
  $requireRegionMatch = true): bool` — previously duplicated between plugins (PS
  `PhoneHelper.php`, WC's `PayplugAddressData` parsing), backed by `giggsey/libphonenumber-for-php`.
  `$countryCode` is a 2-letter ISO 3166-1 alpha-2 region code (the UK's is `GB`, not `UK`). Both
  methods share a private `parse()` helper; any unparseable/invalid input throws
  `InvalidPhoneNumberException` from both. `$requireRegionMatch` (PRE-3751): `true` (default)
  requires the number to be valid AND to belong to `$countryCode`; `false` accepts any valid
  number, `$countryCode` is only the default region for national formats, and the E.164 / line
  type come from the number's own country (an unsupported `$countryCode` still throws). Plugins
  keep `true` for payment methods that need the phone to match the address country. Overseas
  territory equivalence with FR (a metropolitan 06/07 on a GP/MQ/RE address) is not handled in
  UPC; consuming plugins do it themselves. This is the library's first helper with a real runtime
  dependency — see "Constraints to preserve" below for the PHP 7.1 floor implications that came
  with it, and `make verify-71` for how that floor is actually verified.
- `PkceHelper` (PRE-3563, same `final class` + private-constructor pattern as `AmountHelper`/
  `PhoneHelper`) generates the PKCE material for the authorization-code flow —
  `generateCodeVerifier(): string` (RFC 7636 §4.1, cryptographically random via `random_bytes`),
  `deriveCodeChallenge(string $codeVerifier): string` (S256 only — the `plain` method isn't
  supported), and `generateState(): string` (CSRF guard). Matching test in
  `tests/Utilities/Helpers/`, including a golden-value assertion against RFC 7636 Appendix B's own
  worked example.
- `ExecCodeMapper` (PRE-3588, same `final class` + private-constructor pattern as the helpers
  above) maps a Payplug `execCode` to `PaymentOutcome::PAID` (only for `"0000"`),
  `PaymentOutcome::THREE_DS_PENDING` (only for `"0001"`, added PRE-3614), or
  `PaymentOutcome::FAILED` (everything else) via `toPaymentOutcome(string $execCode): string`. Per
  PayPlug's own execcode catalog, `"0001"` ("Authentification 3DSecure requise") is categorized
  "Acceptation", not an error — the operation is still awaiting the customer's 3DS challenge, not
  yet a final outcome. PRE-3614 added this mapping after production was observed (2026-08-21)
  firing a webhook carrying `"0001"` *before* the real, final notification for the same operation,
  which under the old two-way mapping got misread as terminal `FAILED` and, via
  `IPaymentRepository::isTreated()`, permanently blocked the correct final notification from ever
  applying (see `WebhookNotificationHelper` below for the consuming side of that fix). Two sibling
  non-terminal "Acceptation" codes are deliberately left unmapped, since neither has ever been
  observed in a real notification — `"0002"` (`WAITING_PROVIDER`) and `"0003"` (`WAITING_STATUS`)
  would each need the exact same treatment as `"0001"` if ever observed. `"0004"`
  (`PARTIALLY_ACCEPTED_TRANSACTION`, a marketplace/split-payment outcome) is excluded too, as out
  of scope for any flow this mapper currently serves. Deliberately minimal otherwise: the
  platform's execCode catalog is a cross-processor internal error taxonomy far more detailed than
  any merchant-facing outcome needs, and finer-grained outcomes (`AUTHORIZED`/`CAPTURE_REQUIRED`)
  aren't derivable from `execCode` alone with the webhook fields currently documented. Shared
  between the synchronous payment-creation flow (PRE-3587) and the asynchronous webhook
  confirmation flow (`WebhookNotificationHelper`, below), so this mapping decision lives in exactly
  one place. Matching test in `tests/Utilities/Helpers/`.
- `WebhookNotificationHelper` (PRE-3588, same pattern) parses and validates an asynchronous
  "Payment Operation" notification (webhook/3DS confirmation), independently of the CMS that
  receives the HTTP request. `verifySignature(array $headers, string $expectedAuthorizationHeader): void`
  does a case-insensitive lookup of an `Authorization` key in `$headers` and a constant-time
  (`hash_equals()`) comparison against `$expectedAuthorizationHeader` — the platform's webhook
  receiver has no HMAC/signature-over-body scheme, only a shared secret configured at
  webhook-creation time and echoed back in that header (Basic or Bearer, merchant's choice); it
  throws `InvalidNotificationException` if a secret **is** configured and the header is absent or
  doesn't match it. When `$expectedAuthorizationHeader` is empty, `verifySignature()` instead
  accepts the notification unverified rather than throwing (PRE-3614) — no merchant/account
  currently has any way to configure a webhook secret at all, so the original throw-on-empty
  behavior rejected every notification unconditionally, and no webhook could ever be processed.
  **This is a deliberate, known, temporary tradeoff, not a resolved design**: it fails open on
  signature verification for every merchant today, pending a product decision (PM/engineering
  manager sign-off, both on leave as of PRE-3614) on how — or whether — webhook secret
  configuration will be exposed at all. Revisit this once that decision lands; don't treat the
  empty-header branch as settled behavior.
  `parse(array $headers, string $rawBody, string $expectedAuthorizationHeader): OperationData`
  calls `verifySignature()`, decodes `$rawBody` as JSON, validates presence of `id`/`execCode`/
  `orderId`/`amount`, maps the outcome via `ExecCodeMapper`, and returns `new OperationData(...)`
  — reusing the existing value object rather than introducing a new one, since its shape matches
  exactly. `InvalidOperationDataException` from that constructor is wrapped into
  `InvalidNotificationException` (same pattern as `OAuth2Client::requestToken()` wrapping
  `InvalidTokenException` into `ApiException`). `parse()` **can** return an `OperationData` with
  outcome `PaymentOutcome::THREE_DS_PENDING` (PRE-3614) — contrary to this class's original
  assumption that a fired asynchronous notification always carries a final code, PayPlug's notifier
  was observed live in production (2026-08-21) firing a notification carrying execCode `"0001"`
  before the real, final one for the same operation. A caller must treat a `THREE_DS_PENDING`
  result as "no new information yet" and must not let it consume any idempotency/dedupe tracking
  (`IPaymentRepository::isTreated()`/`markTreated()`) meant for the operation's eventual final
  notification, or the later, final one will be permanently blocked from ever applying — exactly
  the production incident PRE-3614 fixes. A CMS controller resolves a previously
  `THREE_DS_PENDING` `OperationData` (set by PRE-3587's synchronous flow, or by this same situation
  recurring) to its final state by calling `parse()` again on a later webhook and persisting the
  `OperationData` it returns via `IPaymentRepository`/`IOrderStateMutator` — this is the "interface
  exploitable par un contrôleur CMS" PRE-3588 exists to provide; no new `Contract` was needed since
  this logic isn't implemented differently per CMS. Matching test in `tests/Utilities/Helpers/`.
- `Assert` (same `final class` + private-constructor pattern as the helpers above) holds the
  "field must not be empty" / "must not be negative" / "must be positive" checks that
  `CommonFieldsDtoValidator`, `OperationData`'s constructor, and `TokenOutput`'s constructor had
  each independently hand-rolled with only the field name, comparison, and exception class
  differing — `notEmpty(string $value, string $fieldName, string $exceptionClass): void`,
  `notNegative(int $value, string $fieldName, string $exceptionClass): void`,
  `positive(int $value, string $fieldName, string $exceptionClass): void`. `$exceptionClass` is a
  `class-string<PayplugException>` supplied by the caller (`new $exceptionClass($message)`) rather
  than Assert throwing one exception type of its own, since each of the three existing call sites
  needs its own already-established exception type
  (`InvalidCommonFieldsException`/`InvalidOperationDataException`/`InvalidTokenException`) and
  none of them could be re-parented onto a shared one without changing every consumer's catch
  behavior. It also holds the `paymentMethod` key guards shared by `HostedFieldDtoValidator`/
  `PaymentDtoValidator`: `paymentMethodKeyNotSet(?array $paymentMethod, string $key, string $hint,
  string $exceptionClass): void` throws `"paymentMethod must not set '<key>' directly; use <hint>
  instead."` when the key is present (`array_key_exists()`, so even an explicit `null` value counts),
  and `paymentMethodIdNotSet(?array $paymentMethod, string $hint, string $exceptionClass): void`
  is that same check for `'id'` (PRE-3717 generalized it, so `'hfToken'`/`'storedId'` — keys the
  DTOs now fill in themselves — reuse the same rule and message shape). Matching test in
  `tests/Utilities/Helpers/`.
- `Validators/` is a category of its own — split out from `Utilities/Helpers/` once more than one
  validator was expected, rather than growing that category indefinitely (see the
  top-level-categories bullet above). Holds four classes (same `final class` + private-constructor
  pattern as the `Utilities/Helpers/` classes above). `CommonFieldsDtoValidator::validate(
  CommonFieldsDto $dto): void` checks `accountId`/`orderId`/`currency` non-empty and `amount` not
  negative, throwing the new `InvalidCommonFieldsException` (10th subtype in the `Exceptions/`
  hierarchy) on the first problem found — reusable by any payment-method DTO that composes a
  `CommonFieldsDto`, which by PRE-3590 is both `HostedFieldDto` and `PaymentDto`. Added for the
  authorization/capture/cancellation lifecycle ticket: an additional check rejecting a non-null
  `authorizationType` that isn't one of `AuthorizationType`'s constants (case-insensitively), same
  `PaymentOutcome::isValid()`-against-`OperationData` precedent. A second addition (fixed
  post-review, PRE-3670): both `authorizationType` and `partialAuthorization` are documented as
  "only meaningful alongside `capture === false`", but nothing enforced that — a caller could set
  either on a direct payment (`capture === true`) for `BuildsCommonPayloadBody` to send anyway, for
  the API to either ignore or reject with an opaque 400. `validate()` now rejects a non-null
  `authorizationType`/`partialAuthorization` whenever `$dto->capture` is `true`, fail-fast, same as
  every other cross-field rule this validator owns.
  `HostedFieldDtoValidator::validate(HostedFieldDto $dto): void` delegates to it (catching
  `InvalidCommonFieldsException` and wrapping it into `InvalidHostedFieldException`, so
  `createPayment()`'s existing `@throws InvalidHostedFieldException` contract for
  `HostedFieldDto` callers doesn't change). The wrap reuses the original message verbatim (e.g.
  `"accountId must not be empty."`) rather than a generic one, so a caller catching
  `InvalidHostedFieldException` sees the same level of specificity regardless of which check
  failed; the original exception is still attached as the previous exception either way. The old
  `browser`/`customer` "missing a required sub-field" checks are gone entirely: now that
  `HostedFieldDto::$browser`/`$customer` are typed `BrowserDto`/`CustomerDto` objects rather than
  loose arrays, a partial one can't be constructed in the first place — the DTO's own constructor
  enforces the Unified API schema's "all sub-fields present together" rule instead of a runtime
  check. (PRE-3590, revised) `hfToken` is `HostedFieldDto`'s only mandatory field now, so this
  validator is back to two checks after the common-fields delegation: `Assert::notEmpty(hfToken,
  ...)`, then a defense-in-depth rejection of a caller-supplied `paymentMethod['id']`
  (`"paymentMethod must not set 'id' directly; use PaymentDto instead."` — that key belongs to
  `PaymentDto`'s flow, never this one) — and, since PRE-3717, of a caller-supplied
  `paymentMethod['hfToken']` (`"paymentMethod must not set 'hfToken' directly; use the hfToken
  constructor argument instead."`), since `createPayloadBody()` now fills that key in itself, and
  of a caller-supplied `paymentMethod['storedId']` (`"paymentMethod must not set 'storedId'
  directly; use PaymentDto instead."`): under the changed contract `storedId` is the key the API
  reads a saved alias from, so a hosted-fields request carrying one next to its `hfToken` would be
  ambiguous — the same alias-on-`HostedFieldDto` case the `id` check prevents. A
  third, later check (this fix) is conditional rather than
  unconditional like the first two: a private `assertFullNameSetWhenSavingFutureUsage()` returns
  immediately unless `paymentMethod['saveFutureUsage']` is truthy per `filter_var(...,
  FILTER_VALIDATE_BOOLEAN)` (not a strict `=== true` — a CMS plugin building this array from form
  data may hand back `"1"`/`1` instead of a real bool, and a strict check would silently skip the
  requirement below for exactly that input, reproducing the incident this validator exists to
  prevent), and only then requires
  `paymentMethod['details']['fullName']` to be a non-empty string
  (`"paymentMethod.details.fullName must not be empty when paymentMethod.saveFutureUsage is
  true."`) — omitting it in that specific case is what the Unified API accepts without a
  client-facing error yet silently fails on, confirmed against a real staging request; outside
  that one case `fullName` remains entirely optional, per `paymentMethod`'s own docblock (see
  `Dto/` above). The `hfToken`/`aliasId` mutual-exclusivity checks from an
  earlier version of this ticket are gone entirely: there is no `aliasId` field left on this class
  to be mutually exclusive with, since that concern moved to `PaymentDto` below.

  `PaymentDtoValidator::validate(PaymentDto $dto): void` (PRE-3590, revised) is
  `HostedFieldDtoValidator`'s sibling for the alias-payment flow — same delegation to
  `CommonFieldsDtoValidator`, wrapping into the new `InvalidPaymentException` (11th subtype in the
  `Exceptions/` hierarchy) instead of `InvalidHostedFieldException`, since `PaymentDto` has its own
  validation rules and its own callers shouldn't need to know about `HostedFieldDto`'s exception
  type. After that: `Assert::notEmpty(aliasId, ...)`, `Assert::notEmpty(recurringMode, ...)` — both
  mandatory (unlike `HostedFieldDto`'s optional `recurringMode`) — then the same
  `paymentMethod['id']`-rejection check as `HostedFieldDtoValidator`, message pointing instead to
  "the `aliasId` constructor argument", extended in PRE-3717 to `paymentMethod['storedId']` (same
  message shape), since `createPayloadBody()` now fills that key in itself too. A fourth, `PaymentDto`-only check (this fix) rejects a
  caller-supplied `paymentMethod['saveFutureUsage']` key outright (`array_key_exists()`, not a
  truthy check — the key itself is disallowed regardless of value): `PaymentDto`'s own docblock
  already documented that its `paymentMethod` shape has no `saveFutureUsage` field at all, since
  creating an alias while paying with one makes no sense, but nothing enforced that at runtime
  until now. Matching tests for both validators in `tests/Validators/`.

  `DomainAssociationValidator::isValid(string $raw, string $environment =
  DomainAssociationEnvironment::PRODUCTION): bool` (PRE-3655) checks that a string is the Apple Pay
  domain-association file of the given Payplug environment. It diverges from the other three on purpose: no
  DTO, no exception, a `bool` — both callers (`DomainAssociationService::resolve()` on a stored
  value about to be served on a public route, `refresh()` on a freshly fetched one) treat invalid
  content as a branch, and a throwing form would force a try/catch on the serving path. Rules, in
  order: reject a raw input longer than 64 KiB (`MAX_LENGTH = 65536`, checked on the raw string
  first; the real file is about 9 KB, and the cap bounds the work spent on a large HTML page);
  strip only trailing `"\r"`/`"\n"`, on a copy (`rtrim($raw, "\r\n")`, not `trim()`: leading
  whitespace, trailing spaces/tabs and a UTF-8 BOM are rejected rather than tolerated, since the
  content is served verbatim); reject an empty or odd-length string, or anything not matching
  `/^[0-9A-Fa-f]+$/D` (`D` so `$` does not match before a trailing newline); `hex2bin()` then
  `json_decode(..., true, 16)` (bounded depth) must give an array; `pspId` must be a string
  (`is_string()`, so an array value cannot raise an "Array to string conversion" notice) equal,
  case-insensitively, to the environment's public constant held on the validator itself:
  `PROD_PSP_ID` (`'0E0C552360010ECC0B5A039C787913D7AC0294C406F4AD7978FF5619BDF31977'`) or
  `QA_PSP_ID` (`'8AA6F4941A057694381109ACBFD6135D3D3D8DC87FADE3B1CD59B09D6A893470'`, read from
  `secure-qa.payplug.com` on 2026-11-02) — the check that rejects the other environment's file. An
  unknown `$environment` makes every content invalid instead of throwing, since this also runs on
  the serving path. Keeping the constants here leaves the dependency one-way, service → validator.
  Accepted consequence: if either pspId ever changes, `refresh()` rejects the new file and keeps
  serving the old one, and the fix is a UPC release updating the constant followed by a release of
  each consuming plugin.
  Depends only on `pcre` and `json`. Matching test in `tests/Validators/`, fixtures in
  `tests/Support/DomainAssociationFixtures`.
- `src/Auth/` (PRE-3563) holds the two classes with real OAuth2 logic — everything else this
  ticket adds (`IOAuthHttpClient`, `PkceHelper`, `TokenOutput`, `AuthorizationRequestOutput`, both
  renamed from `Token`/`AuthorizationRequest` when `Models/` was later split into `DataValues/`/
  `Output/`) is a contract, helper, or value object slotting into an existing category.
  `OAuth2Client` (`final class`) is pure token mechanics against the identity provider, with no
  caching of its own: `buildAuthorizationUrl(string $clientId): AuthorizationRequestOutput`
  generates the PKCE verifier/challenge/state via `PkceHelper`
  and returns the redirect URL without calling `header()` itself (the caller performs the actual
  redirect); `exchangeAuthorizationCode(string $clientId, string $code, string $codeVerifier):
  TokenOutput` and `getClientCredentialsToken(string $clientId, string $clientSecret):
  TokenOutput` both POST
  via the injected `IOAuthHttpClient` and throw the existing `ApiException` on a non-2xx response
  or a malformed body. Both run through the same private `requestToken()`, which reads `id_token`
  off the response when present and passes it to `TokenOutput` — never required, since that one
  method serves both grants and only the authorization-code one can produce it (PRE-3631). The constructor takes `IOAuthHttpClient $httpClient, string $baseUrl,
  string $redirectUri, string $scope, string $audience` — only the two *resource paths*
  (`/oauth2/auth`, `/oauth2/token`) are `private const`s on the class; `$baseUrl` is a plain
  constructor argument, replacing the legacy SDK's pattern of a hardcoded base-URL constant
  swapped via a CI `sed` command for the `-qa` environment. `TokenManager` (`final class`) wraps
  `OAuth2Client`'s client-credentials flow with `ITokenCache`, for background API calls:
  `getValidToken(string $clientId, string $clientSecret): string` checks the cache (key:
  `'upc_oauth_token:' . $clientId`), and on a miss calls
  `OAuth2Client::getClientCredentialsToken()` and caches the resulting access-token string with a
  TTL shortened by a fixed 60-second renewal margin (`max(1, expiresIn - 60)`) — a request should
  never receive a token that's about to expire mid-flight. `getValidToken()` returns the bare
  access-token `string`, not the full `TokenOutput` object: `ITokenCache` only stores a single
  string value, so round-tripping `TokenOutput`'s other fields through the cache would mean either serializing
  them (leaving a misleading `expiresIn` that reflects the original grant, not remaining time — the
  cache's own shortened TTL is what actually enforces freshness) or not bothering, since
  `tokenType` is always `"Bearer"` for this flow anyway.
  `refreshToken(string $clientId, string $clientSecret): string` is the companion escape hatch for
  a caller holding a token the API just rejected: the 60-second renewal margin only covers a token
  aging out, not one invalidated *early* (rotated client secret, revoked grant, changed
  permissions, or clock skew wider than the margin), and without it a single poisoned cache entry
  would fail every call until its TTL runs out. It calls `ITokenCache::delete()` — the first user
  of that contract method — *before* attempting the mint rather than just overwriting afterwards,
  so a failed mint still leaves the rejected token gone instead of replaying it; both methods share
  a private `mintAndCache()`.
- `src/Services/` (PRE-3576, extended PRE-3587) holds application services that use `Auth/`'s JWT
  to call the Unified API — all but `DomainAssociationService`, described at the end of this
  bullet. `AbstractUnifiedApiService` (`abstract class`, PRE-3587) holds the
  mechanics shared by every concrete service: resolving a client-credentials JWT via the injected
  `TokenManager`/`IUnifiedApiHttpClient`/`baseUrl`/`clientId`/`clientSecret` (all `protected`
  constructor-set properties), a protected `sendGet(string $url)` and
  `sendPostJson(string $url, array $body)`, and the 401-retry-then-normalize logic shared by both —
  extracted from `UnifiedApiPaymentService` once its create-side counterpart (originally its own
  sibling service, since merged back onto this same class — see below) needed the same mechanics,
  per this file's own prior instruction not to duplicate the
  pattern a third time. `UnifiedApiPaymentService` (`final class`, extends `AbstractUnifiedApiService`) exposes three public
  methods. `getPayment(string $paymentId): array{status: int, body: string}` — GETs `<baseUrl>/api/payment-gateway/payments/<paymentId>` and returns the raw HTTP response. Since the
  Unified API's 2026-10 contract change (PRE-3717), staging answers 404 ("No static resource
  api/payment-gateway/payments/...") for every id tried — the payment's own id and its operation id
  (observed 2026-10-05) — so this throws `PaymentNotFoundException` there; whether the route was
  removed or moved is still to be confirmed with the API team, and until then a caller needing a
  payment's current state should use `getOperation()` with the creation response's
  `operationIds[0]`, which answers. Behavior and path are deliberately left unchanged pending
  that answer. It does not
  parse the response into a value object: the full payment data model returned by the Unified API
  is explicitly out of scope for this ticket, deferred to a future one. `client_id`/`client_secret`/
  `baseUrl` are plain constructor arguments (matching `OAuth2Client`'s existing pattern) rather than
  sourced from `IConfigurationRepository`, so `getPayment()` itself takes only `$paymentId`. A
  non-2xx HTTP status or a malformed `IUnifiedApiHttpClient` response both throw the existing
  `ApiException`, mirroring `OAuth2Client::requestToken()`'s exact precedent rather than introducing
  a new exception subtype or an error-object return type — with one exception: a **404** throws
  `PaymentNotFoundException` instead, since "this payment doesn't exist" is a terminal outcome a
  plugin handles differently from "the API is broken". Note that subtype is a *sibling* of
  `ApiException` (both extend `PayplugException` directly), so a consumer catching `ApiException`
  alone will **not** catch a missing payment; that's deliberate, and
  `testPaymentNotFoundIsNotCaughtAsAnApiException` guards it, because re-parenting the exception
  later would silently change every consumer's catch behavior. Both exception types carry the HTTP
  status as their exception **code** (`getCode()`), so callers can branch on 404-vs-503 without
  parsing the message; the code is `0` only when the client's response shape was unusable and no
  status was ever received. `OAuth2Client::requestToken()` was updated to match. A 401 is the
  other special case: it retries once via `TokenManager::refreshToken()` (see the `Auth/` bullet
  above) before throwing, since a cached JWT can be rejected while still inside its cache TTL. The
  retry is deliberately bounded at one — a 401 on a token minted seconds ago is a
  credentials/permissions problem that retrying cannot fix — and the non-2xx check runs once, after
  the possible retry (this retry-then-normalize loop lives in `AbstractUnifiedApiService`, not
  on `UnifiedApiPaymentService` itself). Matching unit test in `tests/Services/` (mocked
  `IUnifiedApiHttpClient`), plus the first genuine `tests/Integration/` test — a real curl-based
  `IOAuthHttpClient`/`IUnifiedApiHttpClient` double drives an actual call against a staging fixture
  payment, gated behind `UPC_IT_*` environment variables (see `.env.example`) and skipped when
  unset, since the target environment is VPN-only and can never run in CI.
  `UnifiedApiPaymentService` also exposes `getOperation(string $operationId): array{status: int,
  body: string}` (PRE-3614) — GETs the **public** operation endpoint,
  `<baseUrl>/processing-operations/operations/public/<operationId>`, as opposed to the internal
  `/processing-operations/operations/<operationId>` resource `UnifiedApiOperationService` targets
  below (which a merchant's own client credentials cannot reach — confirmed by a 403 in staging).
  Its response is a flat, webhook-shaped payload (`id`/`execCode`/`orderId`/`amount` at the top
  level) — the same shape `WebhookNotificationHelper::parse()` already knows how to turn into an
  `OperationData`, which is what makes it useful as a polling fallback for a delayed or lost
  webhook (e.g. to resolve a stuck `THREE_DS_PENDING` `OperationData` without waiting on another
  webhook). Unlike `getPayment()`, a 404 here throws the generic `ApiException` rather than a
  dedicated not-found exception type: a caller polling this as a webhook fallback treats every
  failure the same way, so a dedicated type would add a distinction nothing currently uses.
  Everything else (401-retry, non-2xx handling) is inherited from `AbstractUnifiedApiService`
  unchanged. Matching unit test in `tests/Services/`.
  `UnifiedApiPaymentService` also exposes `createRefund(string $operationId, string $accountId,
  string $orderId, string $description, ?string $submerchantExternalId = null, ?int $amount = null,
  ?string $currency = null): array{status: int, body: string}` (PRE-3589) — a full or partial refund of a payment, added as a
  method on this class (rather than a new `Services/` class) because the Unified API's own
  `createRefund` doc (`POST /v2/payments/{id}/refund`, confirmed against both the public GitBook
  OpenAPI schema and the team's own Confluence URL reference page) keys the refund by the payment's
  own id — the exact same value this library's `OperationData`/webhook vocabulary already calls
  `operationId` (see `WebhookNotificationHelper` above), so no new identifier concept or class was
  needed; `UnifiedApiPaymentService` already owns `PAYMENT_PATH`/`HTTP_NOT_FOUND` handling for that
  same id. `REFUND_PATH` carries the same `/api/payment-gateway` prefix PRE-3590 gave
  `PAYMENT_PATH`/`PAYMENTS_PATH` (confirmed against the real staging API, whose own error responses
  echo back `/api/payment-gateway/payments/<id>/refund` as the request path) — `OPERATION_PATH`
  deliberately does not share that prefix, since it routes to a distinct microservice
  (`processing-operations`) behind the same API gateway host. The ticket's own literal 2-parameter
  signature (`CreateRefund(operationId, amount)`)
  omits every one of `accountId`/`orderId`/`description`/`submerchantExternalId` — each added
  because the real staging API requires it; same "doc/API over ticket text" precedent as
  PRE-3587's `submerchantExternalId`/`successUrl`/`cancelUrl`. `accountId` is required per the
  `InitiateRefundRequest`/`RefundOperationRequest` schemas.
  **Design history, corrected twice against the real API rather than the doc alone:**
  `orderId` was initially left optional at design time (the GitBook doc's two schemas disagreed on
  this), but PRE-3552's first round of real-environment testing (2026-08-27) found a body carrying
  neither `orderId` nor `description` rejected with HTTP 400
  (`"The parameter \"description or orderId\" is missing."`), which at the time read as an
  either/or requirement and led to sending `orderId` alone. That reading turned out to be wrong: a
  second, more granular round of real-API testing the same day — probing each field's absence
  individually rather than trusting the combined error message's wording — found `orderId` alone
  still rejected (`"The parameter \"description\" is missing."`), and `description` alone also
  still rejected (`"The parameter \"orderId\" is missing."`). Both are required together; the
  original message's "description or orderId" phrasing was the API concatenating two independently
  missing fields, not describing an either/or rule. `description` is a short free-text note with no
  server-side format requirement observed; since neither `OperationData` nor any existing caller
  carries a natural refund description, the CMS-plugin-side caller is expected to synthesize one
  (see the Sylius plugin's own `UnifiedApiRefundCreator` for its exact wording) rather than this
  library inventing merchant-facing copy. Once both were present, that same testing round surfaced
  a third missing field this account's submerchant routing requires: `subMerchantExternalId` per
  the API's own error message — but sending exactly that capitalization at the top level still
  didn't satisfy the check; only the lower-case `submerchantExternalId` key (the exact same key
  `HostedFieldDto::createPayloadBody()` already sends at payment-creation time) does. This is
  recorded as a confirmed, reproduced-on-staging finding, not a guess: the capitalized key from the
  API's own error text is misleading, and a future maintainer should not "fix" the casing here to
  match that error message. `$amount` is optional and in minor units of the payment's currency:
  omitted, the Unified API refunds
  100% of the payment/capture amount (a full refund); given, it's a partial refund of that amount.
  The Unified API itself rejects an amount exceeding what was captured (HTTP 400), so that business
  rule isn't duplicated client-side — only a `$amount` that's zero or negative is rejected up
  front, via `Assert::positive()`, throwing the existing `RefundAmountException` (present in the
  `Exceptions/` hierarchy since before this ticket, previously unused) before any HTTP call.
  `$orderId` and `$description` get the same local, fail-fast treatment
  via `Assert::notEmpty()`, throwing the new `InvalidRefundRequestException` (13th subtype in the
  `Exceptions/` hierarchy) — added specifically because `ApiException` carries only the HTTP status
  code, not the API's response body, so an empty required field previously surfaced as an opaque
  `"Unified API refund request failed with HTTP status 400."` with no indication of which field was
  missing (exactly the ambiguity this same ticket's own debugging session hit before the real cause
  was found). Request body: `{"account": {"id": $accountId}, "orderId": $orderId, "description": $description}`
  plus `"submerchantExternalId"` (only when non-null **and** non-empty, same reasoning as the
  payment-creation path above), `"amount"` only when non-null, and `"currency"` only when non-null
  and non-empty (an empty currency is never meaningful — it is folded into the already-supported
  "omit and let the platform infer" mode rather than sent as `""`).

  **`submerchantExternalId` and `currency` became optional on 2026-09-04**, correcting the
  "required" conclusion recorded below. The field belongs to the UDV/MID configuration for the
  payment's currency, not to a payment method: the EUR configurations require one, the ones used
  for other currencies have none. That earlier probing only ever ran against EUR payments, whose
  refund must indeed name the same submerchant; refunding a payment made under a non-EUR
  configuration instead fails with 400 `"Invalid parameter."` when the key is sent and succeeds
  when it is omitted. The rule is per-configuration, and a refund must mirror the payment it
  refunds — which is what the nullable parameter now expresses. `currency` was never sent at all before that date,
  so `amount`'s minor units travelled bare for the platform to interpret — unambiguous only while
  every payment used the account's default currency, and a real gap for a multi-currency merchant.
  Evidence caveat worth preserving: the staging run that first succeeded changed both fields at
  once, so which of the two the earlier `"Invalid parameter."` referred to was never isolated.
  Error
  handling mirrors `getPayment()` exactly (same resource, same id): a 404 throws
  `PaymentNotFoundException`, any other non-2xx throws `ApiException`; 401-retry and
  malformed-response handling are inherited from `AbstractUnifiedApiService` unchanged. The GitBook
  doc page for this endpoint embeds two mutually inconsistent OpenAPI snippets (a stale-content
  issue, not a UPC one) — one had `orderId` optional, the other had it in a `required` array
  alongside fields (`id`, `type`) that don't even exist in that schema's own properties, which read
  as templating artifacts at the time and caused `orderId` to be dropped entirely from the first
  implementation; the real API's behavior (above) shows that second schema was closer to right on
  this point, wrong-looking `required` array notwithstanding, though even it didn't capture the
  full requirement (`description` and `submerchantExternalId` too) — a reminder that a doc
  inconsistency isn't safe to resolve by picking whichever reading is simpler, or by trusting a
  single round of empirical testing without probing each field independently. The remaining fields
  both snippets disagreed on or omitted (`currency`, `authentication`, `paymentMethod`) are still
  out of this ticket's scope, same YAGNI reasoning as `createPayment()`'s excluded fields (see
  below). Matching unit test in `tests/Services/`, plus an integration test in `tests/Integration/`
  (`UPC_IT_SUBMERCHANT_ID` is read from the environment but deliberately **not** in that test's
  `requireEnv()` list, see `.env.example` — an unset value is a legitimate non-EUR run, not an
  incomplete setup, so it passes `null` through rather than skipping the test) — it cannot actually
  complete a real refund against the suite's static `UPC_IT_PAYMENT_ID` fixture without breaking
  that same fixture's `'CAPTURED'` invariant relied on by `UnifiedApiPaymentServiceTest`'s own
  `getPayment()` test (a payment can only be refunded to zero once), so it instead drives a real
  request all the way to staging with a deliberately over-large amount and asserts the API's own
  400 rejection — proving the auth/URL/JSON wiring end-to-end without mutating shared fixture
  state.
  `UnifiedApiOperationService` (`final class`, extends `AbstractUnifiedApiService`) is
  `UnifiedApiPaymentService`'s sibling for the operation resource rather than a method on it: an
  operation (one processing event — a payment, a capture, a refund — identified by an id drawn
  from a payment's own `operationIds` array) is a distinct resource from the payment it belongs
  to, with its own endpoint and its own not-found case. `getOperation(string $operationId):
  array{status: int, body: string}` GETs `<baseUrl>/processing-operations/operations/<operationId>`
  and returns the raw HTTP response, unparsed, for the same reason `getPayment()` does. A 404
  throws `OperationNotFoundException` — a sibling of `ApiException`, not a subtype, mirroring
  `PaymentNotFoundException`'s exact precedent — everything else (401-retry, non-2xx handling,
  malformed-response handling) is inherited from `AbstractUnifiedApiService` unchanged. Notably,
  an operation's representation carries `transaction.status.execCode` — the same execCode
  vocabulary `ExecCodeMapper` already maps from the webhook and payment-creation flows — unlike
  the payment representation itself, which does not surface an execCode at all; a caller polling
  for a payment's outcome (e.g. a CMS plugin's fallback for a delayed webhook) fetches the
  operation, not the payment. **Caveat (PRE-3614):** this private-endpoint path returns HTTP 403
  for a merchant's own client credentials in staging, i.e. it does not currently work for the only
  credential type this library uses — `UnifiedApiPaymentService::getOperation()` above, against the
  public endpoint, is the path actually confirmed working end-to-end. Whether
  `UnifiedApiOperationService`/`OperationNotFoundException` should be removed as dead code, or kept
  for a future case where the private endpoint becomes reachable, is an open decision left for a
  follow-up ticket — treat this class as unverified/likely non-functional until then.
  `createPayment(PaymentRequestPayload $dto): PaymentOutput` (PRE-3587, refactored to take a
  `HostedFieldDto` instead of 11 positional parameters at that ticket; widened to
  `PaymentRequestPayload` and renamed from its original method name at PRE-3590; originally lived on
  its own dedicated sibling service class until PRE-3590's follow-up rework
  merged that class's sole method directly onto `UnifiedApiPaymentService` — once a `PaymentDto`-based
  call involves no hosted field at all, keeping a "hosted payment" name on either the method or a
  separate service became misleading, and there was no longer a reason to split payment-reading and
  payment-creation across two classes) is the create-side counterpart to `getPayment()` above: POSTs
  `<baseUrl>/api/payment-gateway/payments` via `sendPostJson($url, $dto->createPayloadBody())`, after dispatching to whichever validator
  matches the concrete type it received — `HostedFieldDtoValidator::validate($dto)` for a
  `HostedFieldDto`, `PaymentDtoValidator::validate($dto)` for a `PaymentDto` — as the method's first
  lines (a two-branch `instanceof` check, needed because the two DTOs' validation rules and
  exception types differ; see `Validators/` above for what each checks and why). The
  request body itself is built entirely by `$dto->createPayloadBody()` (`HostedFieldDto`'s or
  `PaymentDto`'s, whichever was passed — see `Dto/`, above), not by the service — every field
  either body needs lives across the DTO and the `CommonFieldsDto`/`BrowserDto`/`CustomerDto` it
  composes (see the `Dto/` bullet above for the current shape), so the service has nothing left to
  construct for either flow. `HostedFieldDto` (the original, still-primary flow) is built by the
  CMS plugin itself and passed in whole rather than as positional
  arguments — the original ticket's own stated signature only covered the first 4 (`hfToken`,
  `amount`, `currency`, `orderId`); the other 7 (`browser`, `customer`, `description`,
  `paymentMethod`, `descriptor`, `notificationUrl`, `extraData`) were added after
  cross-checking the Unified API's own OpenAPI schema (the "server-to-server" gitbook page's prose
  only covers the raw-card variant and doesn't show where `hfToken` goes). Since the API's 2026-10
  contract change (PRE-3717), the token is read from `paymentMethod.hfToken`, and a request
  carrying it only at the top level is rejected with 400; the library sends both for the
  transition (see `Dto/` above). Historical note: a real hosted-fields Postman example from the
  Unified API team had originally shown `hfToken` as a top-level body field, which is why the
  top-level copy exists at all. Only `account` and `amount` are required per the doc;
  `paymentMethod`, `currency`, `orderId`, `hfToken`, `browser`, `customer`, `description`,
  `descriptor`, `notificationUrl`, `extraData` are all optional — contradicting the ticket's implied
  4-required-parameter shape; the doc is treated as the source of truth over the ticket text.
  `descriptor`/`notificationUrl`/`extraData` were added from a second, separately-supplied summary
  of the same endpoint's full field list, cross-checked against a much larger candidate set
  (recurring/subscriptions, Oney installment `commercialCode`, `transferReason`, etc.) that was
  deliberately **not** added: those are out of this ticket's scope (hosted-fields card payment +
  3DS), and adding them now would be speculative surface area for use cases nobody's asked for yet.
  `metaData` was also excluded, on suspicion it's a summarization artifact/duplicate of `extraData`
  rather than a genuine distinct field — their described purposes were near-identical in that
  summary, unlike every other field pair. Three fields from that same candidate set were added
  later, once an actual consumer needed them: `submerchantExternalId` (PRE-3587, marketplace/
  sub-merchant routing — a required `CommonFieldsDto` constructor parameter, not optional like the
  fields below), `successUrl`/`cancelUrl` (nested under a `redirect` object — the 3DS/SCA
  challenge's return-to-merchant URLs; the Unified API payload documents `redirect.successUrl`/
  `redirect.cancelUrl`, confirmed by the requesting ticket owner, not merely inferred), and
  `description` (this fix — kept as the nullable `CommonFieldsDto` public property it already was,
  but stopped being conditionally omitted from the body, after a real staging request that left it
  unset came back a `400 Bad Request`, `"The parameter \"description\" is missing."`, despite the
  doc's own "optional" label for this field — the key must be present even when the caller never
  set a value). Body:
  `{"account": {"id": $dto->common->accountId}, "amount", "currency", "orderId",
  "submerchantExternalId", "description": $dto->common->description, "capture":
  $dto->common->capture, "hfToken"}`, plus `"paymentMethod"`
  (the DTO's `paymentMethod` property, with `hfToken` merged in as its first key since PRE-3717 — its shape mirrors the Unified API's own
  nesting exactly, e.g. `['details' => ['fullName' => ..., 'selectedBrand' => ...]]`, rather than
  being reconstructed from a flatter parameter), `"browser"`, `"customer"`,
  `"descriptor"`, `"notificationUrl"`, `"extraData"` — each added only when the corresponding
  property (on `HostedFieldDto` itself, or on the composed `CommonFieldsDto` for
  `descriptor`/`notificationUrl`/`extraData` — see `Dto/` above) is non-null; `description` is
  always present regardless, even as `null`, per the same required-skeleton reasoning as
  `submerchantExternalId`.
  `paymentMethod` is **always** present for a `HostedFieldDto` since PRE-3717: it carries at least
  `{"hfToken": …}`, merged ahead of the caller's own `paymentMethod` array, even when that property
  is `null` or `[]` — omitting it would bring back the 400 the changed contract returns for a
  token sent only at the top level. Because the token key is always there, the body never
  `json_encode()`s `paymentMethod` to `[]` (the empty-array-vs-object pitfall that originally
  made the omission necessary). Two unit tests assert on `json_encode()`'s actual output rather
  than PHP array equality (`...JsonEncodedOutputCarriesOnlyTheTokenInPaymentMethodWhenNotProvided`,
  `...JsonEncodedOutputSerializesPaymentMethodAsAnObject`), plus
  `testCreatePayloadBodySendsOnlyTheTokenInPaymentMethodWhenItIsAnEmptyArray`. `"redirect"` is added only when `successUrl` **or** `cancelUrl` is non-null,
  and nests only whichever of the two is actually set — a caller providing just one (e.g. only
  `cancelUrl`, if a merchant-level default already covers the success path) still gets a valid
  partial `redirect` object rather than either field silently being sent as `null`.
  `browser` and `customer` are each all-or-nothing per the schema (`browser.ip`/`.referrer`/
  `.userAgent` and `customer.id`/`.email` are required together whenever the parent object is sent
  at all) — `BrowserDto`/`CustomerDto`'s own required constructor parameters (see `Dto/` above) now
  enforce exactly that: a partial object simply can't be constructed, closing what used to be just a
  documented-but-unchecked constraint; a still-malformed body would in any case surface as an
  `ApiException` from the Unified API's own 400 response. `browser` is optional but documented as
  strongly recommended whenever a real end-user request is available: it's what lets the card
  network/issuer attempt a frictionless (challenge-free) 3DS flow instead of always forcing one —
  directly relevant to this ticket's "3DS-pending vs direct success" deliverable, which is precisely
  why omitting it (as the ticket's literal signature would have) was reconsidered.
  `paymentMethod.details`' own sub-fields (`fullName`/`selectedBrand`/`validityDate`) are all
  optional, even though the schema's free-text summary suggested `validityDate` might be required
  when `details` is sent — a real working hosted-fields Postman example omits `validityDate`
  entirely, and that concrete example is trusted over the schema summary on this specific point.
  One exception (this fix): `paymentMethod.details.fullName` turns out to be required whenever
  `paymentMethod.saveFutureUsage` is `true` (i.e. the request is creating an alias) — omitting it
  triggers a silent failure on the Unified API's side rather than a clear client-facing error, so
  `HostedFieldDtoValidator` (see `Validators/` above) now has a dedicated, conditional check for
  exactly this case; `fullName` stays unenforced whenever `saveFutureUsage` isn't `true`.
  `capture` defaults to `true` (an immediate payment) but can be set to `false` on `CommonFieldsDto`
  for an authorization-only hold — no validation on it either, since both booleans are always valid.
  `accountId` lives on `CommonFieldsDto` (composed within `HostedFieldDto`, see `Dto/` above) rather
  than the service's constructor — unlike `AbstractUnifiedApiService`'s five
  constructor arguments (shared connection configuration: HTTP client, token manager, base URL,
  OAuth2 `clientId`/`clientSecret`), it's data about this specific payment request, not configuration
  shared across every call the service makes, and has no relationship to the OAuth2 `clientId`
  itself. `UnifiedApiPaymentService` has no constructor of its own for either method — it
  inherits `AbstractUnifiedApiService`'s five-argument one directly.
  Error handling for `createPayment()` mirrors `getPayment()` (401-retry, non-2xx throws
  `ApiException`) minus the 404 special case, since there's no resource being looked up by id on a
  create call; `InvalidHostedFieldException`/`InvalidPaymentException` (see `Exceptions/` above) is
  thrown by the matching validator before any of that — a client-side check, not an API response.
  The response is parsed only enough to distinguish a direct success from a 3DS-pending outcome,
  and to surface any alias involved: the response body is decoded once, then a private
  `extractNestedString()` reads `redirect.url` off it for `PaymentOutput::$redirectUrl` (`null` on
  direct success, though in practice only reachable via `card.threeDSecure.displayMode=raw` on the
  request — see `Output/` above) and the alias for `PaymentOutput::$aliasId` — `paymentMethod.storedId`,
  where the changed Unified API contract returns it, falling back to `paymentMethod.id`, where the
  previous contract did (PRE-3717, via a private `extractAliasId()` built on the same extractor)
  (`null` when the operation didn't involve an alias) — one shared method for both derived fields (PRE-3590 code
  review), rather than two near-identical extractors each re-decoding the same body. A decoded value
  that isn't an array (malformed JSON), or is missing/non-string at the requested path, yields
  `null` rather than throwing, since this method extracts one derived field at a time, it does not
  validate the full payment representation (same "out of scope" reasoning as `getPayment()`). A
  sibling private `extractRedirectHtml()` reads `redirect.html` the same way but can't reuse
  `extractNestedString()`: it's the "recommended for web" 3DS-pending shape — the shape actually
  returned by default (no `displayMode` override), confirmed against a real staging 3DS-required
  response (`execCode=0001`) from a consuming plugin's integration test — so on top of the
  is-array/is-string checks it also Base64-decodes the value into `PaymentOutput::$redirectHtml`,
  and treats an empty string the same as absent (`base64_decode('')` returns `''`, not `false`, so
  without that check an empty `html` value would come back as `""` instead of `null`); a value that
  isn't valid Base64 also yields `null` rather than throwing, same "out of scope" reasoning as
  `extractNestedString()`. `createPayment()` itself has no separate method for alias-based payment
  (PRE-3590, revised): the same entry point handles both `HostedFieldDto` and `PaymentDto` via the
  shared `PaymentRequestPayload` interface, with the `instanceof` dispatch above being the only
  place the method needs to know which concrete type it received — `createPayloadBody()` and the
  response-handling logic below it never branch by type. This does mean a hypothetical third
  `PaymentRequestPayload` implementation would need its own `elseif` branch added here to actually
  get validated — until then, the dispatch's `else` branch throws `\LogicException` for it rather
  than silently skipping validation, a fail-closed guard against exactly that gap. Accepted as a
  reasonable trade-off given exactly two concrete DTOs exist and are planned. Mapping the
  eventual outcome to a `PaymentOutcome` constant is explicitly
  **not** this service's job — that's PRE-3588 (parsing the asynchronous webhook/3DS-return
  confirmation), a distinct concern from this synchronous creation call. Matching unit test in
  `tests/Services/` (built around `HostedFieldDto`, plus a case proving an invalid `HostedFieldDto`
  throws `InvalidHostedFieldException` before any HTTP call, cases covering `aliasId` extraction
  from the response, cases covering `redirectHtml` extraction/Base64-decoding including the
  not-valid-Base64/empty-string/non-string edge cases, and — PRE-3590, revised — a `PaymentDto`-based
  request producing a body with no `hfToken` plus a case proving an invalid `PaymentDto` throws
  `InvalidPaymentException` before any HTTP call), plus an equivalent `tests/Integration/` test —
  gated behind the same `UPC_IT_*` variables plus `UPC_IT_ACCOUNT_ID` and `UPC_IT_HF_TOKEN`; unlike
  `UPC_IT_PAYMENT_ID`, `UPC_IT_HF_TOKEN` cannot be a static fixture (an hfToken is single-use and
  short-lived), so it must be freshly minted via the hosted-fields JS SDK in a browser immediately
  before each local run. Extending that integration test for the `PaymentDto` flow is explicitly
  out of scope for PRE-3590 (no VPN-reachable way to mint/verify a real alias in this environment)
  — left for whoever next touches that suite with VPN access.

  `capturePayment(string $paymentId, string $accountId, string $orderId, string $description,
  ?int $amount = null, ?string $extraData = null, ?string $currency = null): CaptureOutput` and
  `cancelPayment(string $paymentId, string $accountId, string $orderId, string $description,
  ?int $amount = null, ?string $extraData = null, ?string $currency = null): CancellationOutput`
  (authorization/capture/cancellation lifecycle ticket) capture or void a payment/authorization,
  full by default or partial when `$amount` is given, one or several times — the same
  `capturePayment()` call whether it's the first capture after a deferred authorization or a
  later successive partial one, since there is no separate "immediate capture" call: an immediate
  capture is just `createPayment()` with `capture: true`. Whether an authorization actually
  accepts more than one capture depends on the account/processor supporting it — `MultipleCaptureNotAllowedException`
  (see `Exceptions/` above) is what a second (or later) `capturePayment()` call throws when it
  doesn't; this method places no limit of its own on how many times it can be called. Both follow `createRefund()`'s exact
  shape and reasoning — scalar parameters, no dedicated `Dto`/`Validator` pair,
  `Assert::notEmpty()` on `orderId`/`description` and `Assert::positive()` on `amount` when given,
  checked locally before any HTTP call (throwing
  `InvalidCaptureRequestException`/`CaptureAmountException` or
  `InvalidCancellationRequestException`/`CancellationAmountException` respectively) — rather than
  introducing new `Dto/` classes, since neither operation needs anything beyond the same
  `account`/`orderId`/`description`/`amount`/`extraData`/`currency` fields refund already
  established this pattern for. `$currency`, like on `createRefund()`, is sent only when non-null
  and non-empty — required by the API whenever `$amount` is given (a partial capture/cancellation
  without it is rejected with `"Invalid parameter."`) — and, since PRE-3670's post-review fix, this
  is now also checked locally: `Assert::notEmpty((string) $currency, 'currency', ...)` runs
  whenever `$amount !== null`, throwing `InvalidCaptureRequestException`/
  `InvalidCancellationRequestException` before any HTTP call, same "avoid an opaque 400" reasoning
  as the existing `orderId`/`description` checks. A full capture/cancellation (`$amount` omitted)
  still treats an empty-string `$currency` the same as `null` (omitted from the body), matching
  `$extraData`'s convention — the new check only fires alongside a given `$amount`. On
  `cancelPayment()` specifically, this local check narrows but does not eliminate
  `PartialCancellationNotAllowedException`'s own ambiguity (see below): a missing `$currency` is
  now caught before the request is ever sent, but a rejected `$amount` (not the exact remaining
  balance) still surfaces as that same exception. `CAPTURE_PATH`/`CANCEL_PATH`
  (`/api/payment-gateway/payments/%s/capture` and `/%s/void`) share `PAYMENT_PATH`/
  `REFUND_PATH`'s prefix. Omitting `$amount` on `cancelPayment()` only releases the full
  authorization when nothing has been captured against it yet — once any capture has occurred, a
  void with no `amount` is rejected with `"The void amount is invalid."`, and the caller must pass
  the exact remaining authorized-but-uncaptured balance as `$amount`. The cumulative amount
  already captured/cancelled across prior calls is not tracked client-side: the
  Unified API itself rejects a cumulative amount exceeding what's available, so that business rule
  isn't duplicated here, same precedent as `createRefund()`'s amount handling.

  `PartialCancellationNotAllowedException` is a known approximation, not a precise diagnosis
  (flagged post-review, PRE-3670): the API signals a partial cancellation rejection with
  `errorCategory === "INVALID_REQUEST"` regardless of whether the actual cause is "partial
  cancellation isn't enabled on this account's contract" (this exception's stated purpose) or an
  `$amount` that isn't the exact remaining authorized-but-uncaptured balance the same paragraph
  above documents as required. Nothing in the response distinguishes the two, so both are
  normalized to the same exception type — a caller cannot assume the contract is at fault without
  independently ruling out an amount mismatch. Documented here rather than resolved, since no more
  precise signal (a dedicated `errorCategory`/`execCode`/message) has been confirmed against a real
  rejection for each cause separately.

  Both delegate their error handling to a shared private `assertOperationSuccess(array $response,
  string $paymentId, string $operationLabel, bool $isPartialCancelAttempt): void`, the one place
  that turns capture/cancel-specific business errors into their own catchable exception type
  rather than a caller having to parse a generic `ApiException` message. A 2xx HTTP status alone
  is not treated as success: the Unified API can return HTTP 200 with a non-`"0000"` `execCode`
  (e.g. a duplicate/replayed request) — `assertOperationSuccess()` reuses `ExecCodeMapper` to
  check the body's `execCode` even on a 2xx response, and only returns (letting
  `capturePayment()`/`cancelPayment()` build their `CaptureOutput`/`CancellationOutput`) when both
  the HTTP status is 2xx **and** the `execCode` maps to `PaymentOutcome::PAID` (or is absent).
  Checked in this order: a
  **404** throws `PaymentNotFoundException` (same as `getPayment()`/`createRefund()`); a **409**
  throws `OperationConflictException` — a caller can tell a replay/race on the same payment apart
  from a plain business rejection, and decide not to retry it blindly; a `"duplicate"` keyword in
  the response's own `message` field then throws `MultipleCaptureNotAllowedException` (for
  `capturePayment()`) or `OperationConflictException` (for `cancelPayment()`; either way, a
  duplicate/replayed request signalled via `execCode` on an otherwise-2xx response, rather than via
  HTTP 409); an `execCode` in the `"4XXX"` bank/supplier-rejection bucket (Payplug's own execCode
  catalog, the same convention `ExecCodeMapper` already documents) then throws
  `CardOperationException` (issuer refusal); the response's own `message` field is then matched
  again, case-insensitively, against `"expired"` / `"not voidable"` / `"not capturable"` /
  (a contiguous `"already (been )?captured"` phrase) / (a contiguous `"already (been )?"` +
  `"cancelled"`/`"canceled"`/`"voided"` phrase) / `"exceed"`, throwing `AuthorizationExpiredException`
  / `PaymentNotVoidableException` / `PaymentNotCapturableException` / `PaymentAlreadyCapturedException`
  / `PaymentAlreadyCancelledException` / `AmountExceedsAvailableException` respectively; a partial
  `cancelPayment()` call (`$amount` given) rejected with `errorCategory ===
  "INVALID_REQUEST"` throws `PartialCancellationNotAllowedException` (see its own known-approximation
  caveat above).

  **`"duplicate"` and the execCode `"4XXX"` bucket are both checked ahead of every other
  `message` keyword (fixed post-review, PRE-3670)**: keywords like `"expired"`/`"exceed"` are
  generic enough to also appear inside a genuine issuer decline's own wording (e.g. `"Card
  expired."`, `"...limit exceeded."`), which must resolve to `CardOperationException` — the
  execCode is the authoritative signal there, a substring of the free-text message is not. Only
  `"duplicate"` is checked ahead of the execCode-`"4XXX"` check itself, since a duplicate/replayed
  request against an authorization that only allows one capture can itself carry a `"4XXX"`-shaped
  execCode (e.g. `4011`) and must still mean "this authorization only supports one capture", not
  "the issuer refused it".

  `"not voidable"`/`"not capturable"` are matched **before** the "already captured"/"already
  cancelled" checks rather than after (fixed post-review, PRE-3670): `"capturable"`/`"voidable"`
  both contain the bare substrings (`"captur"`/`"void"`) those later checks used to match on, so a
  message combining `"already"` with `"not capturable"`/`"not voidable"` (e.g. "already voided and
  therefore not capturable") would otherwise be misread as asserting a captured/cancelled state the
  message never actually claims — checking the operation-specific pair first closes that gap
  regardless of what else the message says. `PaymentNotVoidableException`/`PaymentNotCapturableException`
  are also deliberately
  distinct from `PaymentAlreadyCapturedException`/`PaymentAlreadyCancelledException`: the Unified
  API returns the identical `"not voidable"`/`"not capturable"` message regardless of which of
  those two states caused it, so that message alone cannot distinguish "already captured" from
  "already cancelled" — each of these two exceptions names the rejected operation
  (`cancelPayment()`/`capturePayment()`) rather than guessing a cause the API itself doesn't
  disambiguate.

  **The "already captured"/"already cancelled" checks themselves match a contiguous phrase via
  regex, not two independently co-occurring substrings (fixed post-review, PRE-3670)**: even after
  the `"not voidable"`/`"not capturable"` reordering above, a message like "already been voided and
  cannot be captured" still contains both `"already"` and `"captur"` (via "captured") anywhere in
  the string, but describes a cancelled payment, not a captured one. Matching
  `/already\s+(?:been\s+)?captured/` (and the `"cancelled"`/`"canceled"`/`"voided"` equivalent) as
  one contiguous phrase, rather than `"already"` and `"captur"`/`"cancel"`/`"void"` as separate
  substrings anywhere in the message, avoids that misclassification.

  Anything else falls back to a generic `ApiException` carrying the HTTP status
  (and the `execCode`, when one was present, since a 2xx status alone would otherwise read as
  contradicting a "failed" message), same as every other method
  on this service. This classification is split across two private methods:
  `throwForDuplicateKeyword()` (the `"duplicate"` check, run before the execCode-`"4XXX"` check for
  the reason above) and `throwForMessageKeyword()` (every other keyword, run after it) — factored
  out of `assertOperationSuccess()` to keep its cognitive complexity down, a SonarCloud
  quality-gate concern, not a behavior change on its own (the split follows directly from the
  ordering fix above, which does change behavior).

  **Known gap, not yet handled**: a 2xx response carrying execCode `"0002"`/`"0003"`
  (`WAITING_PROVIDER`/`WAITING_STATUS` — non-terminal per `ExecCodeMapper`'s own doc, same
  "Acceptation" category as `"0001"`) is not distinguished from a genuine failure here and falls
  through to the generic `ApiException`, same as any other non-`PAID` execCode. Neither code has
  ever been observed on a capture/cancellation response; if one is, a caller retrying after this
  `ApiException` risks a double capture/cancellation once the pending operation resolves on its
  own — this would need the same non-terminal treatment `ExecCodeMapper` already gives `"0001"`
  before it's safe to retry on.

  True idempotency (no double capture on a replayed request) is not something this service can
  provide on its own: UPC keeps no persistent state, that's `IPaymentRepository`'s job. What this
  ticket contributes is normalizing the API's own signal for "this already happened"
  (`OperationConflictException`/`PaymentAlreadyCapturedException`/`PaymentAlreadyCancelledException`)
  into distinct, catchable types, so a CMS plugin's own idempotency layer — the same
  `IPaymentRepository`/`ILock` pairing already required for webhook processing (see
  `WebhookNotificationHelper` above) — can recognize a replay and no-op it instead of either
  double-processing or surfacing a confusing generic error.

  `capturedAmount`/`requestedAmount` on `CaptureOutput` and `cancelledAmount`/`requestedAmount` on
  `CancellationOutput` are read straight off the response's own `amount`/`requestedAmount` fields
  via two new private helpers, `extractTopLevelString()`/`extractTopLevelInt()` (one-level
  counterparts to the existing `extractNestedString()`, same null-on-anything-unexpected
  reasoning) — also reused by `assertOperationSuccess()` itself for `execCode`/`errorCategory`/
  `message`, and by `createPayment()` for the new `maxCaptureDate`/`remainingCapturableAmount`
  fields on `PaymentOutput` (see `Output/` above). `createPayment()` itself now also determines
  `$isAuthorizationOnly` from whichever concrete DTO it validated (`!$dto->common->capture`) to
  decide whether `remainingCapturableAmount` is populated at all.

  Matching unit tests for `capturePayment()`/`cancelPayment()` in `tests/Services/` cover: a full
  and a partial operation, `extraData`, payment-id URL-encoding, both local pre-call validation
  exceptions, the 404/409/issuer-refusal/partial-cancellation-not-allowed/expired/already-captured/
  already-cancelled/not-voidable/not-capturable/amount-exceeds-available paths, the generic
  `ApiException` fallback, and the
  401-retry-then-normalize behavior inherited from `AbstractUnifiedApiService`. Two integration
  tests in `tests/Integration/` drive real capture/cancel requests against the same
  `UPC_IT_PAYMENT_ID` fixture `testGetPaymentFetchesARealFixturePayment()` already relies on being
  `'CAPTURED'` — since that fixture is already fully captured, both requests are expected to be
  rejected by the API, which is what proves the auth/URL/JSON wiring end-to-end without mutating
  shared fixture state (same precedent as `createRefund()`'s own integration test); the exact
  exception type these two tests get back is deliberately not asserted narrowly, only that some
  `PayplugException` carrying a 4xx/5xx code came back.

  `DomainAssociationService` (`final class`, PRE-3655) is the one service that does **not** extend
  `AbstractUnifiedApiService` and uses no JWT. It fetches the Apple Pay domain-association file, a
  public static file at `SOURCE_URL`
  (`https://secure.payplug.com/.well-known/apple-developer-merchantid-domain-association`) in
  production or `QA_SOURCE_URL` (same path on `https://secure-qa.payplug.com`) in QA: no
  token, no `Authorization` header, no credentials, which is what lets a plugin call it at install
  time, before the merchant has connected an account. Extending the abstract class would have
  forced `TokenManager`/`clientId`/`clientSecret` arguments that make no sense here. Constructor:
  `(IUnifiedApiHttpClient $http, IDomainAssociationStorage $storage, ILogger $logger, string
  $environment = DomainAssociationEnvironment::PRODUCTION)`; the environment selects the source URL
  and the pspId the validator expects, and an unknown value throws `\InvalidArgumentException` at
  construction (a wiring mistake, same reasoning as `createPayment()`'s `\LogicException` guard,
  so no new `PayplugException` subtype). `IUnifiedApiHttpClient::get()` is reused as is (no new
  HTTP contract) and called with the URL as its only argument. The source URLs, like the pspIds the
  file must carry (`DomainAssociationValidator::PROD_PSP_ID`/`QA_PSP_ID`, see `Validators/` above),
  are frozen in UPC rather than in each plugin. Switching a plugin from one environment to the
  other needs no migration: the stored file fails the new environment's validation, so
  `resolve()` returns `null` and the next `ensureStored()` fetches the right one. None of its three
  public methods throws:
  `resolve(): ?string` never calls the network: it returns the stored content byte for byte when
  `DomainAssociationValidator::isValid()` accepts it, `null` otherwise (the route then answers
  404). A throwing `readContent()` is logged (`apple_pay.well_known.resolve_failed`) and also
  yields `null`, since this runs on a public route where a storage fault must be a 404, not a 500.
  `ensureStored(): void` calls `refresh()` only when `resolve()` returns `null` — what adapters call
  on install and on the first upgrade that ships the feature; later upgrades download nothing.
  `refresh(): DomainAssociationRefreshResult` is the only network entry point (first sync, the
  admin Resync button, a CLI command; there is no scheduled task). It catches any `\Throwable` from the HTTP client, not
  just `\Exception` (real clients throw `RuntimeException`, Guzzle exceptions, or a `\TypeError`
  from a misused CMS helper); checks the response shape strictly (an array whose `status` is an
  `int` and `body` a `string` — a numeric-string `'200'`, or the `''` code WordPress returns on a
  transport error, is rejected as malformed rather than coerced); requires HTTP 200, then a valid
  body, each with its own failure message; then compares the body with the stored content (`!==`)
  and writes it verbatim only when it differs. The status record is written on every attempt,
  always with exactly its three keys: on success `lastAttemptAt = lastSuccessAt = time()` and
  `lastError = null`, even when the content is unchanged, so the diagnostics screen shows the last
  successful sync; on failure `lastAttemptAt = time()`, `lastError` set, and `lastSuccessAt` kept
  from the previous record when it is an `int` or a digit string (`/^\d+$/D`, cast to `int`), the
  form a store keeping each key as a string setting hands back; anything else from a partial or
  corrupted store becomes `null`. Failure messages, stored in `lastError` and returned in
  `DomainAssociationRefreshResult::$error`, are English sentences:
  `Source unreachable: <class>: <message>`, `Source returned a malformed HTTP response.`,
  `Unexpected HTTP status <status> from <host>.` (any status other than 200),
  `Invalid domain-association content received from <host>.` (a 200 whose body
  `DomainAssociationValidator` rejects: an HTML page, the other environment's file, a truncated
  file), where `<host>` is `secure.payplug.com` or `secure-qa.payplug.com`, and
  `Could not store the file: <class>: <message>`; the response body is never logged. The
  exception `<message>` is capped at 500 bytes (`MAX_EXCEPTION_MESSAGE_BYTES`), followed by `...`
  when cut, so a huge message cannot bloat the status column or the logs; a multibyte character
  left incomplete by the cut is dropped (pcre only, no `mbstring`), so the stored text stays valid
  UTF-8 for a store that `json_encode()`s it. Every failure
  logs `apple_pay.well_known.refresh_failed` at error level with `['message' => <same text>]`.
  Storage exceptions are contained, not propagated: a throwing `readContent()`/`writeContent()`
  during a refresh fails it and leaves the previous copy in place; a throwing `readStatus()` is
  logged (`apple_pay.well_known.status_read_failed`) and `lastSuccessAt` becomes `null`; a throwing
  `writeStatus()` is logged (`apple_pay.well_known.status_write_failed`) and the result is returned
  as is (after a successful content write the file is correct, only the diagnostic date is stale).
  An already-stored valid file therefore keeps being served whatever fails. No lock: two
  concurrent refreshes both write the same valid bytes.

  Adapter obligations, documented on the class and on the contract or output each one concerns:
  - an HTTP client that verifies TLS, times out after a few seconds (cURL has no timeout by
    default) and adds no credentials of its own (the class, `IUnifiedApiHttpClient`);
  - the `DomainAssociationEnvironment` matching the Payplug platform the plugin talks to (the
    class constructor);
  - byte-exact storage (`IDomainAssociationStorage`);
  - a plain-text response on the route (the class);
  - escaping `DomainAssociationRefreshResult::$error` and the stored `lastError` whenever they are displayed, since
    both may embed a raw exception message from the CMS HTTP client or storage
    (`get_class($e) . ': ' . $e->getMessage()`) and would otherwise be an XSS vector on the
    diagnostics screen (the class, `DomainAssociationRefreshResult`, `IDomainAssociationStorage`).

  Purely additive, so it ships in a minor release. Matching unit test in `tests/Services/` (mocked
  `IUnifiedApiHttpClient`/`ILogger`, the in-memory `tests/Support/InMemoryDomainAssociationStorage`);
  no integration test. `scripts/verify-php71-smoke.php` also exercises the validator and
  `DomainAssociationRefreshResult` under PHP 7.1.
- `Traits/` is a category of its own — split out from `Dto/` once `PaymentRequestPayload`
  (moved to `Contracts/`, see that bullet above) and two traits no longer read as DTO input/output
  shapes themselves, just internal plumbing shared across DTOs. Holds two traits.
  `BuildsCommonPayloadBody` (PRE-3590) is a trait — not a shared abstract base class, since
  `HostedFieldDto`/`PaymentDto` are otherwise unrelated `final class`es with no other reason to
  share a type hierarchy — both DTOs `use`. Its `buildPayloadBody(array
  $paymentMethodSpecificFields): array` builds the `account`/`submerchantExternalId`/`amount`/
  `currency`/`orderId`/`description`/`capture` skeleton — `description` sits in this required
  skeleton rather than among the optional fields below it, always present in the body (even as
  `null`) rather than conditionally omitted, since the Unified API needs the key present at all —
  splices in the caller's own payment-method-specific fields (preserving their key order — e.g.
  `HostedFieldDto`'s `hfToken`/`paymentMethod`/`recurringMode`, `PaymentDto`'s
  `paymentMethod`/`recurringMode`), then appends
  `browser`/`customer` (via `->toArray()`, when non-null), `descriptor`/`notificationUrl`/
  `extraData` (each when non-null), `billing`/`shipping` (each set directly from
  `$this->common->billing->toArray()`/`$this->common->shipping->toArray()`, only when non-null —
  no additional wrapping here, since `BillingDto`/`ShippingDto`'s own `toArray()` already produces
  the exact body value, `address` sub-object included), a `redirect` object nesting
  `successUrl`/`cancelUrl` (only when at least one of the two is non-null), and, added for the
  authorization/capture/cancellation lifecycle ticket, a top-level `partialAuthorization` (only
  when `$this->common->partialAuthorization` is non-null) and an `operation` object nesting
  `authorizationType` (only when `$this->common->authorizationType` is non-null) — every field
  either DTO's body needs besides its own payment-method-specific piece.
  `OmitsNullPropertiesFromArray`
  is the other trait — shared by every "plain public scalar properties, each keyed by its own
  property name" value object in `Dto/` (`AddressDto`, `ContactDto`, `ShippingScheduleDto`) — its
  `toArrayOmittingNulls()` does `array_filter(get_object_vars($this), ...)`, replacing what each of
  those three classes used to hand-roll independently as a per-field `if ($this->x !== null) {
  $arr['x'] = $this->x; }` block. Not used by `BuildsCommonPayloadBody`, whose body maps to
  renamed/nested keys and splices in payment-method-specific fields, so a straight property dump
  doesn't apply there.

## Documentation

Every top-level `src/` category (`Auth/`, `Contracts/`, `DataValues/`, `Dto/`, `Exceptions/`,
`Output/`, `Services/`, `Traits/`, `Utilities/Helpers/`, `Validators/`) is documented at implementation-detail
depth (real method signatures, validation rules, design rationale) in **this file's Architecture
section above** — one bullet per category — and must be updated in the same task/PR whenever a
category gains, loses, or changes a class, not left for a later cleanup pass. This applies to
whoever is doing the work, human or AI assistant.

`README.md` is deliberately **not** a technical reference as of the `Dto`/`Validators`/
`DataValues`/`Output` split — it's a short, marketing-style overview (what this library is, why a
plugin would use it, a quick-start snippet) that points to the project
**[wiki](https://github.com/payplug/unified-plugin-core/wiki)** for the full API reference and
integration guides. The wiki is maintained separately by the team, not synced automatically by
this file's own rules or by an AI session — don't add per-category `## X` sections back to
`README.md` to "keep it in sync" with `src/`; that's exactly the technical-reference role the wiki
now owns. Docs drifting out of sync between `src/` and *this file* is still a defect; `README.md`
just isn't one of the two sync targets anymore.

## Constraints to preserve

- No PHP syntax newer than 7.1 in `src/` or `tests/`: no typed properties, arrow functions,
  constructor property promotion, `match`, or `enum`. `void` return types,
  `declare(strict_types=1)`, nullable types, and short array syntax are fine (7.0/7.1 features).
  This is enforced at the parser level by the CI `compatibility` job (real PHP 7.1 interpreter),
  not by any single config file.
- `composer.json`'s `require.php` is `>=7.4` **on purpose** — it reflects the build-tooling floor
  of the PrestaShop/WooCommerce plugins that `composer require` this package, not the runtime the
  shipped code executes on. The final plugin is distributed as a marketplace ZIP that bundles this
  library's source directly, without a live `vendor/` install on the merchant's server — so it
  still has to run on PHP 7.1 hosts. Don't conflate the two: the syntax constraint above is about
  what ships in the ZIP; `require.php` is about what can run `composer install` against this
  package during plugin development/CI.
  - This distinction has a sharp edge that PRE-3466 (`PhoneHelper`, the first UPC helper with a
    real runtime dependency) hit directly: `require.php`'s own `>=7.4` value gets baked into
    Composer's generated `vendor/composer/platform_check.php`, which `vendor/autoload.php` runs
    unconditionally — so if `vendor/` is ever bundled as literally installed, that overly
    conservative build-tooling floor would fatal-error on a real PHP 7.1 merchant host, even
    though every actual dependency is genuinely 7.1-compatible. Fixed via
    `"config": {"platform-check": false}` in `composer.json` — deliberate, not a suppressed
    warning: `make verify-71` independently proves the shipped code and its dependencies
    actually run on PHP 7.1 (see Commands above), so disabling the blunt aggregate check trades
    it for a real one.
  - Any new runtime dependency (`require`, not `require-dev`) needs its **actual PHP floor**
    verified against its own upstream `composer.json` — a caret range on a dependency's major
    version is not sufficient proof of compatibility, because a package can raise its own PHP
    floor mid-line without a major bump (this happened to `giggsey/libphonenumber-for-php`
    between `8.13.45` and `8.13.50`). Composer resolves one shared dependency graph across
    `require` and `require-dev` combined (there is only one `vendor/` copy of any package), so a
    transitive dependency shared with dev tooling (e.g. `symfony/polyfill-mbstring`, needed by
    both `giggsey/libphonenumber-for-php` and `friendsofphp/php-cs-fixer`) may need an **exact**
    version pin, not a caret range, chosen where both requirers' constraints and the PHP 7.1 floor
    all overlap. Run `make verify-71` after touching any dependency version — it's the only thing
    that actually proves the floor holds.
  - **`giggsey` ranges (PRE-4001).** `composer.json` requires
    `giggsey/libphonenumber-for-php: "8.13.45 || ^9.0.46"` and `giggsey/locale: "1.9 || ^2.8"`.
    A host on PHP 8.1+ resolves the patched 9.x; PHP < 8.1 stays on 8.13.45/1.9, which the committed
    lock also holds. `locale` starts at 2.8 on purpose: 2.0 to 2.7.0 accept PHP 7.x but not 7.1, so
    a wider range would put them in a ZIP built under PHP 7.4. A plugin ZIP built under PHP 8.1+
    gets 9.x and no longer runs below 8.1: set `config.platform.php` in that build. Advisory
    `PKSA-bwjr-ntkx-rszd` (`findNumbers()`, never called by UPC) covers 8.13.45 and is listed in
    `config.audit.ignore`, which applies to this repo only, not to consumers: an unlocked resolve
    of a consumer on PHP < 8.1 with Composer's advisory blocking is still refused. The patched
    `8.13.55.1` is deliberately not allowed, since it requires PHP 7.4 and Composer would pick it
    over 8.13.45 in a 7.4 build. The CI `tests-php8` job is what covers 9.x.
- `captainhook/captainhook` must stay in `require-dev` only, never in `require`.
- PSR-4 namespace root is exactly `PayplugUnifiedCore\` (lowercase "plug").

## Tooling config

- `phpstan.neon` — level 8, `phpVersion: 70100` (reasons about the code as PHP 7.1 regardless of
  the PHP 7.4 runtime PHPStan itself executes under — this is what catches accidental use of
  newer syntax semantically).
- `.php-cs-fixer.dist.php` — `@PSR12` + `@PHP71Migration` rule sets, plus `single_quote`, short
  array syntax, `declare_strict_types`, `void_return`, `ordered_imports`, `no_unused_imports`.
- `captainhook.json` — commit messages must match `/^((PRE|SMP)-\d+|PATCH-\d+\.\d+\.\d+(-rc\d+)?): .+/`,
  i.e. either a Jira ticket prefix or a ticket-less `PATCH-X.Y.Z` / `PATCH-X.Y.Z-rcN` prefix for
  fixes that ride along on a patch/release branch with no ticket of their own; branch names must
  match `(feature|fix|hotfix|refactor)/(PRE|SMP)-\d+...` or `(release|patch)/x.y.z` with an
  optional `-rcN` suffix (e.g. `release/0.0.2` or `patch/0.0.2-rc0`); pre-commit also runs
  PHP-CS-Fixer.
- `phpunit.xml.dist` — bootstraps `vendor/autoload.php`, two testsuites: `unit` (`tests/`,
  excluding `tests/Integration/`) and `integration` (`tests/Integration/`, scaffolded empty as of
  PRE-3563 — nothing in the library does genuine I/O yet); `composer.json`'s `test`/`test-coverage`
  scripts target `--testsuite=unit` explicitly (a CLI path argument to `phpunit` would otherwise
  override the testsuite config entirely), and a new `test-integration` script targets
  `--testsuite=integration`;
  `executionOrder="random"` + `resolveDependencies="true"` to surface hidden test-order coupling,
  `failOnWarning`/`failOnRisky`/`beStrictAboutTestsThatDoNotTestAnything`/
  `beStrictAboutOutputDuringTests` all `true` so silent problems (unverified mock expectations,
  empty tests, stray output) become hard failures instead of passing quietly; `<coverage>` scopes
  instrumentation to `src/` (the actual Clover report generation is a `--coverage-clover` CLI flag
  on the `test-coverage` Composer script, not a static `<report>` block, so the output path stays
  visible in `composer.json`/CI config). The suite is unit-only because everything so far
  (`Exceptions/`, `Utilities/Helpers/`) is I/O-free by design — no CMS calls, no network calls;
  `PhoneHelper` has a real Composer dependency (`giggsey/libphonenumber-for-php`) but still no I/O,
  so it stays a unit test. The first class that does real I/O (most likely a Payplug API client,
  given the existing `ApiException`) should trigger splitting this into `unit` + `integration`
  testsuites and adding a matching `tests/Integration/` directory — no E2E tests are planned,
  since this is a frontend-less PHP library.
- `Dockerfile` — the dev image installs PCOV (`pecl install pcov`) as the coverage driver for local
  `make coverage`/`make quality` runs; CI's `coverage` job instead requests
  `coverage: pcov` directly via `shivammathur/setup-php@v2` on the GitHub-hosted runner.

## CI

`.github/workflows/ci.yml` runs on PRs targeting `develop`, `master`, or any `release/**`/
`patch/**` branch — the glob patterns matter because patch branches merge into release branches
(e.g. `patch/0.0.2-rc0` → `release/0.0.2`), not just into `master` directly, and a fixed branch
list missed that hop entirely before this was caught:

- **`compatibility`** — matrix over PHP 7.1/7.4/8.0/8.1/8.2: `php -l` on every file in `src/` and
  `tests/`, directly against the checked-out files (no `composer install` — that would fail on the
  7.1 leg for an unrelated reason, since `require.php` is `>=7.4`; this job is a pure syntax check
  independent of installability). Proves the code parses on every supported runtime.
- **`tests-php8`** — matrix over PHP 8.1/8.5: installs from the lock, upgrades the two `giggsey`
  packages to their 9.x-compatible versions, fails if libphonenumber is not 9.x, then runs the
  unit suite (see "`giggsey` ranges" under Constraints to preserve).
- **`quality`** — delegates to the reusable workflow
  `payplug/template-ci/.github/workflows/php-quality.yml@main` on PHP 7.4 (static analysis, code
  style, unit tests). This is the authoritative equivalent of local `make quality`.
- **`coverage`** — runs `composer test-coverage` on PHP 7.4 (PCOV via `setup-php`), uploads
  `build/logs/clover.xml` as the `clover-coverage` artifact. Exists as its own job (rather than
  folded into `quality`, which is an external reusable workflow with no coverage support) so
  coverage generation stays this repo's own concern.
- **`sonarcloud`** — `needs: coverage`; delegates to
  `payplug/template-ci/.github/workflows/sonarcloud-coverage.yml@main`, downloads the
  `clover-coverage` artifact and feeds it to SonarCloud as `sonar.php.coverage.reportPaths`, with
  `enforce-quality-gate: true` (a failed SonarCloud Quality Gate fails this job).
  `sonarcloud-coverage.yml` is a new, purely-additive file in `template-ci` (the pre-existing
  `sonarcloud.yml`, used by 4 other Payplug repos with no coverage/unit tests of their own, is
  untouched). The SonarCloud project key is `github-payplug-unified-plugin-core` (also used in the
  README coverage badge) — auto-provisioned successfully on first scan, confirmed via a real CI
  run. The badge's `token=` query parameter is a SonarCloud-issued **badge token**, scoped solely to
  reading that one metric's SVG — not a general API credential — and is meant to be published
  publicly for private projects; this is the intended/documented usage, not a leaked secret.

## Release flow

Branching model: `feature/**` branches PR into `develop`; a `release/X.Y.Z` branch cut from
`develop` becomes a release candidate; once merged into `master`, a manually pushed `X.Y.Z` tag
publishes it. A `patch/*` branch exists to fix a specific version rather than introduce new
scope, and where it's cut from depends on which version it's fixing: `patch/X.Y.Z` (no `-rcN`)
branches from `master` to patch an already-published release; `patch/X.Y.Z-rcN` branches from
the corresponding still-open `release/X.Y.Z` branch to fix that pre-release before it's finalized
(this repo's own `patch/0.0.2-rc0` → `release/0.0.2` is the latter case). Two workflows automate
the tagging/changelog side, both thin wrappers around `payplug/template-ci` reusable workflows
(same pattern as the `quality` CI job):

- **`.github/workflows/release-rc.yml`** — fires on branch creation; if the new branch matches
  `release/*`, calls `auto_tag_rc.yml` (needs the `RELEASE_TOKEN` repo secret — a PAT, since tags
  pushed with the default `GITHUB_TOKEN` don't trigger further workflow runs) to create and push
  a `X.Y.Z-rc0` tag.
- **`.github/workflows/release.yml`** — fires on any tag matching `*.*.*` (this glob catches both
  `X.Y.Z` and `X.Y.Z-rc0`). Routes by whether the tag name contains `-rc`: RC tags get a GitHub
  **pre-release** via `github_release_rc.yml`; plain `X.Y.Z` tags (pushed manually on `master`)
  get a full GitHub **release** via `github_release.yml`. Both auto-generate release notes from
  merged PRs/commits.
