`SendAsync` returns one `DeliveryOutcome` per target. Anything the platform decides is returned,
not thrown.

## Statuses

| `DeliveryStatus` | Means | Resend? |
| --- | --- | --- |
| `NotSubmitted` | Not sent; `Issues` or `Error` says why | yes, after fixing it |
| `Accepted` | The platform queued it and will deliver later (a mail provider, a push service) | no |
| `Delivered` | The platform confirmed delivery or publication | no |
| `Failed` | The platform rejected it | as `Error.Retry` says |
| `Unknown` | The request went out and no answer came back; the message may exist | only if you accept a duplicate |

## Errors

`HulakiError` has a stable `Code`, a `Retry` disposition and a `Message` that is safe to log: it
never contains tokens, recipients or message content. `RetryAfter`, `HttpStatus` and
`PlatformCode` are set when the platform said.

| `RetryDisposition` | Do this |
| --- | --- |
| `Never` | Do not retry the same request |
| `AfterDelay` | Retry after `RetryAfter`, or a backoff when it is null |
| `AfterReconnect` | A person has to reconnect the account first |
| `ReconcileFirst` | Find out whether the first attempt landed before retrying |

The codes worth acting on per recipient:

| Code | Do this |
| --- | --- |
| `RecipientNotFound`, `RecipientBlocked` | stop sending to that recipient |
| `RateLimited` | reschedule after `RetryAfter` |
| `Unauthorized`, `ReconnectRequired`, `PermissionDenied` | fix the credential |
| `InvalidInput`, `UnsupportedCapability`, `ContentRejected` | change the message |
| `AmbiguousOutcome` | see `Unknown` above |

New codes can arrive in minor versions; treat an unknown value as `UpstreamFailure`.

```csharp
foreach (var (target, outcome) in result.Outcomes)
{
    switch (outcome.Error?.Code)
    {
        case null: break;
        case HulakiErrorCode.RecipientBlocked:
        case HulakiErrorCode.RecipientNotFound: /* disable this subscription */ break;
        case HulakiErrorCode.RateLimited: /* reschedule after outcome.Error.RetryAfter */ break;
        default: /* log outcome.Error.Code; never the recipient */ break;
    }
}
```

## Double sends

| Situation | Hulaki |
| --- | --- |
| Too many requests, or the connection was refused | retries: the platform did not act |
| Request sent, answer lost | `Unknown`; resends only with `ResendUnknown` |
| Platform deduplicates by key (Mastodon) | retries safely |
| Same `IdempotencyKey` again | replays earlier outcomes, sends only what is missing |
