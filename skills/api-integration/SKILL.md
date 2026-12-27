---
name: api-integration
description: "Use when connecting an app in any language to an external API, payment gateway, webhook or SDK, or restructuring such code: thin controllers, logic in repositories, folders for enums, services and DTOs."
---

# API Integration

Build each third-party API integration as a self-contained module where every file type has its own folder. Anyone opening the project should know where a status value, a request field or an API call lives without searching.

## 1. Requirements first, then the user chooses

Do not create or change project files until the user chooses to start. Changing a plan is much cheaper than changing finished code.

### Step A: collect

Gather everything already available: the user's messages, attached files, API documentation and the existing project. Use the checklist in "What to find out" below. Do not ask for something that can be found by reading.

### Step B: study

Read it all, then work out the operations needed, the data flow, what can be reused from the project, and what is missing or unclear.

### Step C: show a short summary

Keep it to what the user needs in order to decide:

- **Goal**: one sentence
- **Provider and operations**
- **Language and framework**
- **Files**: folder tree of what will be created or changed
- **Reused**: existing or shared code that will be used
- **Assumptions**: defaults chosen
- **Missing**: anything still unknown, marking what blocks the work

### Step D: give the choices

End with these three choices. Use the question tool with clickable options if there is one; otherwise write them as a numbered list and accept a number as the answer.

1. **Start the work**: build it as summarized
2. **Add more details**: the user gives more requirements
3. **Questions**: go through the open questions

Then act on the answer:

- **Start the work**: build using the stated assumptions. If something that blocks the work is still missing, ask for only that.
- **Add more details**: take the new details, study them, show only what changed in the summary, and give the three choices again.
- **Questions**: ask the open questions, most important first, at most four at a time, each with a suggested default. If the user wants to ask questions instead, answer them. Then update the summary and give the three choices again.

Skip the choices when the user has already said to start without asking, or for a small fix to an existing integration. If nobody is there to answer, deliver the summary and stop before changing files.

### What to find out

1. Look at the project: language, framework and version, existing naming, HTTP client, and any earlier integration. If the project already has a clear convention, follow it and tell the user where it differs from this layout.
2. Read the provider's official API documentation. Do not guess endpoints, field names, status values or signature rules. If the docs cannot be reached, ask the user for them, or mark each unconfirmed value with a `TODO` and list these in the reply.
3. Settle these points from the docs: base URLs (sandbox and live), authentication, endpoints needed, request and response fields, status values, error format, rate limits, idempotency support, webhooks.
4. Separate what blocks the work, such as which provider or which operations, from what has a sensible default. List the defaults as assumptions in the summary.

This skill works for any programming language. Write the code in the language the user names, or the one the project already uses. Never switch a project to PHP because the examples here are PHP. If no language is given and there is no project to inspect, use PHP with Laravel and say so.

## 2. Folder structure

One folder per provider. Laravel layout:

```
app/Integrations/{Provider}/
├── Enums/        # fixed values: statuses, types, endpoints, currencies
├── DTO/          # getter/setter classes for request and response data
│   ├── Request/
│   └── Response/
├── Repositories/ # all logic: decisions, database reads and writes, calling services
├── Services/     # one method per API operation: createPayment(), refund()
├── Contracts/    # interfaces the rest of the app depends on
├── Client/       # the only place that sends HTTP requests
├── Mappers/      # converts app models to DTOs, and API arrays to DTOs
├── Exceptions/   # typed errors
├── Webhooks/     # signature check and event handling
└── Support/      # small helpers: signing, formatting, log masking
config/{provider}.php
tests/Unit/Integrations/{Provider}/
tests/Feature/Integrations/{Provider}/
```

Always create `Enums`, `DTO`, `Repositories`, `Services`, `Client` and `Exceptions`. If the project has no controllers or database, such as a small script or library, leave out `Repositories` and say so. Add the others only when they will contain a real file, because empty folders and one-line wrappers make a small integration harder to read.

### What goes where

| Content | Folder | Rule |
|---|---|---|
| Any value from a fixed list | `Enums/` | No raw status or type strings elsewhere |
| Data sent or received | `DTO/` | Private properties with getters and setters; no HTTP or database calls |
| Request in, response out | Controller (the app's normal controller folder) | Controls data flow only; no logic, queries or API calls |
| Business logic and database access | `Repositories/` | Makes the decisions, reads and saves data, calls services |
| API operation | `Services/` | Takes and returns DTOs; never raw arrays; no database access |
| HTTP, auth headers, timeout, retry | `Client/` | Knows nothing about business rules |
| Array-to-DTO conversion | `Mappers/` | Pure conversion, easy to test |
| Failure types | `Exceptions/` | Carry HTTP status and provider error code |
| Helper used by several classes | `Support/` | One purpose per class; no general `Helper` file |
| URLs, keys, timeouts | `config/` | Read from environment variables |

Call flow: `Controller, Job or Webhook -> Repository -> Service -> Client -> API`, and back the same way.

### Controller rule

A controller only controls data. Each action does these steps and nothing else:

1. receive the request, validated by a request or validator class
2. check that the user is allowed to do it, using the project's policy or guard
3. call one repository method
4. return the response

Business conditions, calculations, loops over data, database queries, status checks and API calls belong in the repository. This lets a job, command or webhook reuse the same logic, and lets it be tested without a web request.

### Other stacks

Keep the same separation in every language and use that language's naming habits. Every stack below also gets a repositories folder, named in its own style (`repositories/`, `repository`, `Repositories/`), and keeps controllers or route handlers thin. These are starting points, not a complete list:

- **CodeIgniter / CakePHP / plain PHP**: same folders under the app's library or `src` namespace. Before PHP 8.1, use a final class of constants in `Enums/`.
- **Node.js / TypeScript**: `src/integrations/{provider}/` with `enums/`, `dto/`, `services/`, `client/`, `mappers/`, `errors/`, `support/`.
- **Python**: `integrations/{provider}/` with `enums/`, `dto/`, `services/`, `client/`, `exceptions/`, `support/`. Use `@property` and setters where validation is needed.
- **.NET**: `Integrations/{Provider}/` with `Enums/`, `Models/`, `Services/`, `Interfaces/`, `Clients/`, `Exceptions/`. Use `{ get; set; }` properties.
- **Flutter / Dart**: `lib/integrations/{provider}/` with `enums/`, `models/`, `services/`, `client/`, `exceptions/`, `support/`.
- **Java / Kotlin (Spring, Android)**: package `integrations.{provider}` with `enums`, `dto`, `service`, `client`, `mapper`, `exception`, `support`. `enum` is a reserved word, so the package must be `enums`. Use Java getters and setters, or Lombok if the project has it; Kotlin properties already provide them.
- **Go**: `internal/integrations/{provider}/` with `enums/`, `dto/`, `service/`, `client/`, `support/`. Use typed string constants for enums, and struct fields with JSON tags; add setter methods only where validation is needed. Return typed errors. Each folder is a package, so make sure imports do not form a cycle.
- **Ruby / Rails**: `app/integrations/{provider}/` with `enums/`, `dto/`, `services/`, `client/`, `errors/`, `support/`. Use `attr_accessor`, with a custom setter for validation. Match module names to folders so autoloading works.
- **Swift**: `Integrations/{Provider}/` with `Enums/`, `Models/`, `Services/`, `Client/`, `Errors/`, `Support/`. Use `Codable` structs.
- **Rust**: `src/integrations/{provider}/` with modules `enums`, `dto`, `services`, `client`, `errors`, `support`. Use `serde`, and getter and setter methods where fields are private. `enum` is a reserved word, so the module must be `enums`.
- **C / C++**: `integrations/{provider}/` with `enums/`, `models/`, `services/`, `client/`, `errors/`, `support/`, following the project's header and source layout.
- **Godot / GDScript**: `res://integrations/{provider}/` with `enums/`, `models/`, `services/`, `client/`, `support/`. Use `HTTPRequest` nodes and property `set`/`get`. GDScript has no exceptions, so return a result object with an error code.

### Any language not listed

1. Keep the responsibilities in the table above, one folder or module for each.
2. Name folders and files the way that language's community does, and avoid its reserved words.
3. If it has no enums, use named constants in the enums folder. If it has no classes, use records, structs or typed maps in the DTO folder.
4. Use its normal form of getters and setters: methods, properties or accessors.
5. If it has no exceptions, return typed errors or result values.
6. Use the project's existing HTTP client, or the language's standard one.

Apps that run on the user's device or in a browser (mobile, desktop, game, frontend JavaScript) cannot keep a secret. Keep secret keys and secret-key calls on a backend, and let the app call that backend.

### Reusability

Write each piece once and use it everywhere. Before creating a class, search the project for one that already does the job, and use or extend it.

Code that is the same for every provider goes in a shared folder beside the provider folders:

```
app/Integrations/
├── Shared/
│   ├── Client/       # base client: timeout, retry, error handling, logging
│   ├── Contracts/    # common interfaces, e.g. PaymentGatewayInterface
│   ├── DTO/          # common data, e.g. Money, Address
│   ├── Enums/        # common values, e.g. Currency, HttpMethod
│   ├── Exceptions/   # base integration exception
│   └── Support/      # log masking, signature helpers
├── {ProviderA}/
└── {ProviderB}/
```

- **Shared or provider**: put code in `Shared/` when it contains nothing specific to one provider. Provider names, fields, URLs and status values stay in the provider folder. `Shared/` never imports from a provider folder.
- **Base client**: each provider client adds only its base URL, authentication and error format.
- **Swappable providers**: when several providers do the same job, such as payments or SMS, give them one shared interface and one set of app-level DTOs and statuses. Choose the provider in config, so that changing it needs no change in controllers or repositories. In that case keep one repository for the job instead of one per provider.
- **Repositories**: use the same method from controllers, jobs, commands and webhooks. Never copy its logic into them.
- **No copied blocks**: if the same code is needed a second time, move it to one place and call it.
- **Do not force it**: two pieces that look alike but change for different reasons stay separate. Do not add options, base classes or interfaces for uses nobody has asked for, because they make code harder to reuse.

When the project has only one provider, create in `Shared/` only what is clearly general, usually the base client, base exception and log masking.

## 3. Code patterns

The examples are in PHP and use an invented provider, `Acme`. For another language, carry over the design and write it in that language's own style instead of translating line by line. Replace names, fields and values with those in the real documentation.

### Enum

```php
<?php

declare(strict_types=1);

namespace App\Integrations\Acme\Enums;

enum PaymentStatus: string
{
    case Pending = 'pending';
    case Paid = 'paid';
    case Failed = 'failed';
    case Unknown = 'unknown';

    public static function fromApi(?string $value): self
    {
        return self::tryFrom(strtolower((string) $value)) ?? self::Unknown;
    }

    public function isFinal(): bool
    {
        return in_array($this, [self::Paid, self::Failed], true);
    }
}
```

The `Unknown` case matters because providers add new statuses without notice, and that should not crash the app. Log it when it appears, and never treat it as success.

### DTO with getters and setters

```php
<?php

declare(strict_types=1);

namespace App\Integrations\Acme\DTO\Request;

use InvalidArgumentException;

final class CreatePaymentRequest
{
    private int $amount;
    private string $currency;
    private string $reference;

    /** Amount in the smallest currency unit. */
    public function getAmount(): int
    {
        return $this->amount;
    }

    public function setAmount(int $amount): self
    {
        if ($amount <= 0) {
            throw new InvalidArgumentException('Amount must be greater than zero.');
        }

        $this->amount = $amount;

        return $this;
    }

    public function getCurrency(): string
    {
        return $this->currency;
    }

    public function setCurrency(string $currency): self
    {
        $this->currency = strtoupper($currency);

        return $this;
    }

    public function getReference(): string
    {
        return $this->reference;
    }

    public function setReference(string $reference): self
    {
        $this->reference = $reference;

        return $this;
    }

    public function toArray(): array
    {
        return [
            'amount' => $this->getAmount(),
            'currency' => $this->getCurrency(),
            'reference' => $this->getReference(),
        ];
    }
}
```

Setters return `$this` so calls can be chained, and simple validation lives in them. Response DTOs use the same style. Do not use floats for money: use the smallest unit as an integer, or a decimal string if the API needs one.

### Client

```php
<?php

declare(strict_types=1);

namespace App\Integrations\Acme\Client;

use App\Integrations\Acme\Exceptions\AcmeApiException;
use Illuminate\Http\Client\ConnectionException;
use Illuminate\Support\Facades\Http;

final class AcmeClient
{
    public function __construct(
        private readonly string $baseUrl,
        private readonly string $apiKey,
        private readonly int $timeout,
    ) {
    }

    public function post(string $uri, array $payload, string $idempotencyKey): array
    {
        try {
            $response = Http::baseUrl($this->baseUrl)
                ->withToken($this->apiKey)
                ->withHeaders(['Idempotency-Key' => $idempotencyKey])
                ->acceptJson()
                ->connectTimeout(5)
                ->timeout($this->timeout)
                ->post($uri, $payload);
        } catch (ConnectionException $e) {
            throw AcmeApiException::connection($e);
        }

        if ($response->failed()) {
            throw AcmeApiException::fromResponse($response);
        }

        $data = $response->json();

        if (! is_array($data)) {
            throw AcmeApiException::invalidBody($response);
        }

        return $data;
    }
}
```

The idempotency header is an example: use the provider's own mechanism, and leave it out if there is none.

### Service

```php
<?php

declare(strict_types=1);

namespace App\Integrations\Acme\Services;

use App\Integrations\Acme\Client\AcmeClient;
use App\Integrations\Acme\Contracts\PaymentServiceInterface;
use App\Integrations\Acme\DTO\Request\CreatePaymentRequest;
use App\Integrations\Acme\DTO\Response\PaymentResponse;
use App\Integrations\Acme\Enums\Endpoint;
use App\Integrations\Acme\Mappers\PaymentMapper;

final class PaymentService implements PaymentServiceInterface
{
    public function __construct(
        private readonly AcmeClient $client,
        private readonly PaymentMapper $mapper,
    ) {
    }

    public function create(CreatePaymentRequest $request): PaymentResponse
    {
        $data = $this->client->post(
            Endpoint::Payments->value,
            $request->toArray(),
            $request->getReference(),
        );

        return $this->mapper->toPaymentResponse($data);
    }
}
```

Bind the interface and build the client from config in a service provider, and register that provider. Read `env()` only inside config files, because Laravel returns null for it elsewhere once config is cached.

### Repository

```php
<?php

declare(strict_types=1);

namespace App\Integrations\Acme\Repositories;

use App\Integrations\Acme\Contracts\PaymentServiceInterface;
use App\Integrations\Acme\DTO\Request\CreatePaymentRequest;
use App\Integrations\Acme\Enums\PaymentStatus;
use App\Models\Order;
use App\Models\Payment;

final class PaymentRepository
{
    public function __construct(
        private readonly PaymentServiceInterface $service,
    ) {
    }

    public function createForOrder(Order $order): Payment
    {
        $payment = Payment::firstOrCreate(
            ['reference' => 'order-' . $order->id],
            [
                'order_id' => $order->id,
                'amount' => $order->total_minor,
                'currency' => $order->currency,
                'status' => PaymentStatus::Pending,
            ],
        );

        if ($payment->provider_id !== null) {
            return $payment;
        }

        $request = (new CreatePaymentRequest())
            ->setAmount($payment->amount)
            ->setCurrency($payment->currency)
            ->setReference($payment->reference);

        $response = $this->service->create($request);

        $payment->update([
            'provider_id' => $response->getProviderId(),
            'status' => $response->getStatus(),
        ]);

        return $payment;
    }
}
```

This needs a unique database index on `reference`, fillable fields on the model, and `status` cast to the enum. The pending row is saved before the API call, so a timeout still leaves a record to check or retry with the same reference. Do not keep a database transaction open during an API call, because a slow provider would hold the locks.

### Controller

```php
<?php

declare(strict_types=1);

namespace App\Http\Controllers;

use App\Http\Resources\PaymentResource;
use App\Integrations\Acme\Repositories\PaymentRepository;
use App\Models\Order;
use Illuminate\Support\Facades\Gate;

final class PaymentController extends Controller
{
    public function __construct(
        private readonly PaymentRepository $payments,
    ) {
    }

    public function store(Order $order): PaymentResource
    {
        Gate::authorize('pay', $order);

        return new PaymentResource($this->payments->createForOrder($order));
    }
}
```

The amount comes from the saved order, never from the browser. Turn API exceptions into safe responses in the app's central exception handler, not with `try/catch` in every controller.

## 4. Reliability and security

- **Secrets**: keep them in environment variables. Add the names, without values, to `.env.example`. If the user pastes a live key, do not write it into code, and suggest rotating it.
- **Timeouts**: set connect and total timeouts on every request.
- **Retries**: retry connection errors, 429 and 5xx with increasing delay, and respect `Retry-After`. Retry a create, charge or refund only with idempotency support, because a timed-out request may already have succeeded. Without it, check the status with the provider first.
- **Errors**: turn provider failures into typed exceptions. Show users a safe message and keep the detail in logs.
- **Logging**: log provider, operation, HTTP status, duration and reference. Mask keys, tokens, card data, and personal or health data.
- **Webhooks**: verify the signature on the raw request body with a constant-time comparison, store the event ID to ignore duplicates, return quickly and process in a queue. Never trust a browser redirect as proof of payment; confirm by webhook or a server-side status call.
- **TLS**: never turn off certificate verification to make a request work.
- **Slow or bulk calls**: run them in a queued job.

## 5. Tests

Fake the HTTP layer; tests must never call the live API. Cover:

- a successful call, checking the URL, headers and payload sent
- a validation error, an authentication error, a 5xx and a timeout
- an unknown status value
- webhooks, if used: valid signature, invalid signature, duplicate event

Run the tests when the environment allows it. If they could not be run, say so.

## 6. Restructuring existing integration code

1. List the current calls, raw strings and arrays, and where each will move.
2. Keep behaviour the same. Report bugs found separately instead of fixing them silently.
3. Move in this order: enums, DTOs, client, services, repositories, then controllers and other callers. Move all logic found in controllers into repositories.
4. Remove old code only once nothing uses it.

## 7. Final check and reply

Before finishing, confirm:

- [ ] No raw status or type strings outside `Enums/`
- [ ] No HTTP calls outside `Client/`
- [ ] Controllers only receive, authorize, call a repository and return a response
- [ ] Business logic and database queries are in `Repositories/`
- [ ] Services take and return DTOs, with no database access
- [ ] Existing code was searched and reused, with no copied blocks
- [ ] General code is in `Shared/`, with nothing specific to one provider
- [ ] No secrets in code or logs
- [ ] Every file referenced by an import exists
- [ ] Sandbox and live are switched by config only

Reply with the folder tree of files created or changed, the environment variables to set, a short usage example, and anything unconfirmed or untested. Keep it brief.