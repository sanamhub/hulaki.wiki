Every channel except email is in the `Hulaki` package. Channels you never construct are trimmed
from a Native AOT app.

| Channel | Namespace | Sends through | Setup |
| --- | --- | --- | --- |
| Telegram | `Hulaki.Telegram` | Telegram Bot API | [telegram.md](https://github.com/sanamhub/hulaki/blob/main/docs/channels/telegram.md) |
| Discord | `Hulaki.Discord` | Discord webhooks | [discord.md](https://github.com/sanamhub/hulaki/blob/main/docs/channels/discord.md) |
| ntfy | `Hulaki.Ntfy` | ntfy.sh or a self-hosted server | [ntfy.md](https://github.com/sanamhub/hulaki/blob/main/docs/channels/ntfy.md) |
| Webhook | `Hulaki.Webhook` | signed JSON to any HTTPS endpoint | [webhook.md](https://github.com/sanamhub/hulaki/blob/main/docs/channels/webhook.md) |
| Web Push | `Hulaki.WebPush` | browser push (VAPID, RFC 8291) | [webpush.md](https://github.com/sanamhub/hulaki/blob/main/docs/channels/webpush.md) |
| Slack | `Hulaki.Slack` | incoming webhooks | [slack.md](https://github.com/sanamhub/hulaki/blob/main/docs/channels/slack.md) |
| Teams | `Hulaki.Teams` | a Workflows webhook | [teams.md](https://github.com/sanamhub/hulaki/blob/main/docs/channels/teams.md) |
| Bluesky | `Hulaki.Bluesky` | posts and threads | [bluesky.md](https://github.com/sanamhub/hulaki/blob/main/docs/channels/bluesky.md) |
| Mastodon | `Hulaki.Mastodon` | statuses | [mastodon.md](https://github.com/sanamhub/hulaki/blob/main/docs/channels/mastodon.md) |
| Email | `Hulaki.Email` package | SMTP, or FreeTierMail | [[Email]] |

## Limits per channel

| Channel | Text limit |
| --- | --- |
| Bluesky | 300 graphemes |
| Discord | 2,000 UTF-16 units |
| Email | 1,000,000 UTF-16 units |
| Mastodon | 500 characters (each URL counts 23) |
| ntfy | 4,096 bytes |
| Slack | 40,000 UTF-16 units |
| Teams | 28,000 bytes |
| Telegram | 4,096 UTF-16 units |
| Webhook | 65,536 bytes |
| Web Push | 3,993 bytes |

What each channel does with a title, markup, priority and a click action is in
[docs/capabilities.md](https://github.com/sanamhub/hulaki/blob/main/docs/capabilities.md), generated
from the providers' manifests (`hulaki capabilities --markdown`), so it cannot go out of date.

## Secrets in the path

Telegram puts the bot token in the request path, and Discord and Slack webhook URLs are secrets.
Each `Add…` registration removes the loggers from its `HttpClient`. If you build the client
yourself, do not log request URIs, and leave these hosts out of HTTP client tracing:

```csharp
string[] secretInPathHosts = ["api.telegram.org", "discord.com", "hooks.slack.com"];
Sdk.CreateTracerProviderBuilder()
    .AddSource("Hulaki")
    .AddHttpClientInstrumentation(o => o.FilterHttpRequestMessage =
        request => request.RequestUri is not { } uri || !secretInPathHosts.Contains(uri.Host, StringComparer.OrdinalIgnoreCase))
    .Build();
```
