# Noburi Send send examples

All read the key from `NOBURI_SEND_API_KEY` and send an `Idempotency-Key`.

## Node.js (fetch)

```js
export async function sendEmail({ to, subject, html, text, idempotencyKey }) {
    const res = await fetch('https://send.noburi.space/api/v1/emails', {
        method: 'POST',
        headers: {
            Authorization: `Bearer ${process.env.NOBURI_SEND_API_KEY}`,
            'Content-Type': 'application/json',
            'Idempotency-Key': idempotencyKey,
        },
        body: JSON.stringify({
            from: 'Acme <hello@acme.com>',
            to,
            subject,
            html,
            text,
        }),
    });
    const body = await res.json();
    if (!res.ok) {
        const err = new Error(
            body.error?.message ?? `Noburi Send ${res.status}`,
        );
        err.code = body.error?.code;
        err.status = res.status;
        throw err;
    }
    return body; // { id: "em_…", status: "queued", test_mode, … }
}
```

## Laravel

`config/services.php`:

```php
'noburi-send' => [
    'key' => env('NOBURI_SEND_API_KEY'),
    'webhook_secret' => env('NOBURI_SEND_WEBHOOK_SECRET'),
],
```

```php
use Illuminate\Http\Client\ConnectionException;
use Illuminate\Http\Client\RequestException;
use Illuminate\Support\Facades\Http;

$email = Http::withToken(config('services.noburi-send.key'))
    ->withHeaders(['Idempotency-Key' => "order-{$order->id}-receipt"])
    ->retry(3, 1000, fn ($e) => $e instanceof ConnectionException
        || ($e instanceof RequestException && in_array($e->response->status(), [429, 500, 502, 503], true)
            && $e->response->json('error.code') !== 'daily_limit_reached'))
    ->post('https://send.noburi.space/api/v1/emails', [
        'from' => 'Acme <billing@acme.com>',
        'to' => $order->customer_email,
        'subject' => "Receipt for order #{$order->number}",
        'html' => view('emails.receipt', ['order' => $order])->render(),
    ])
    ->throw()
    ->json();
```

Send from a queued job, not inside the HTTP request.

## Python (`noburi-send`)

`pip install noburi-send`. Sync and async clients, typed errors, idempotency key generated on `send`.

```python
from noburi_send import NoburiSend, ValidationError

noburi = NoburiSend()  # reads NOBURI_SEND_API_KEY

try:
    email = noburi.emails.send(
        {"from": "Acme <hello@acme.com>", "to": "jane@example.com", "subject": "Your code", "html": "<p>482913</p>"},
        idempotency_key="otp-42",
    )
except ValidationError as e:
    print(e.param, e.message)
```

Async: `AsyncNoburiSend` with `await`. Webhooks: `noburi_send.webhooks.construct_event(body, header, secret)`. Without the SDK, any HTTP client works (`requests.post` to `/api/v1/emails` with the Bearer key and an `Idempotency-Key` header).

## PHP (no framework)

```php
$ch = curl_init('https://send.noburi.space/api/v1/emails');
curl_setopt_array($ch, [
    CURLOPT_POST => true,
    CURLOPT_RETURNTRANSFER => true,
    CURLOPT_TIMEOUT => 10,
    CURLOPT_HTTPHEADER => [
        'Authorization: Bearer '.getenv('NOBURI_SEND_API_KEY'),
        'Content-Type: application/json',
        'Idempotency-Key: signup-'.$userId,
    ],
    CURLOPT_POSTFIELDS => json_encode([
        'from' => 'Acme <hello@acme.com>',
        'to' => $email,
        'subject' => 'Welcome',
        'text' => 'Welcome to Acme.',
    ]),
]);
$body = json_decode(curl_exec($ch), true);
$status = curl_getinfo($ch, CURLINFO_RESPONSE_CODE);
```

## Go (`send-go`)

`go get github.com/usenoburi/send-go`. No dependency, `context.Context` on every call, idempotency key generated on `Send`.

```go
import noburisend "github.com/usenoburi/send-go"

client, err := noburisend.New("") // reads NOBURI_SEND_API_KEY
email, err := client.Emails.Send(ctx, noburisend.Params{
    "from":    "Acme <hello@acme.com>",
    "to":      "jane@example.com",
    "subject": "Your code",
    "text":    "Your code is 482913",
}, noburisend.WithIdempotencyKey("otp-"+userID))
if errors.Is(err, noburisend.ErrValidation) {
    // err is an *noburisend.APIError with Param, Code and RequestID
}
```

Webhooks: `noburisend.ConstructEvent(body, r.Header.Get(noburisend.SignatureHeader), secret)`.

## Shell / CI

Prefer the CLI (`pulsesend send … --json`) in scripts; see the `noburi-send-cli` skill.
