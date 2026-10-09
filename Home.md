Docs for [Hulaki](https://github.com/sanamhub/hulaki): deliver a message to people and accounts on
chat, push, email and social platforms from .NET, with one API and an honest answer about what
happened to each one.

**Status: alpha.** `Hulaki`, `Hulaki.Email` and `Hulaki.Testing` are on nuget.org as 0.1.0-alpha.1
(`dotnet add package Hulaki --prerelease`), and the API can change until 1.0. The
examples on these pages are from the README and the package docs, and CI compiles the README's
from [samples/Hulaki.Samples](https://github.com/sanamhub/hulaki/tree/main/samples/Hulaki.Samples).

## Send one message

```csharp
using Hulaki;
using Hulaki.Telegram;

using var http = new HttpClient();
using var telegram = new TelegramChannel("alerts", http, new TelegramChannelOptions
{
    BotToken = configuration["Hulaki:Channels:alerts:BotToken"]!,
});
var client = new HulakiClient([telegram]);

var result = await client.SendAsync(
    new Message("Orange rain warning for Myagdi on 26 Sep.") { IdempotencyKey = "watch-42:2026-09-26:rev-7" },
    [new Target("alerts", new Recipient("123456789"))]);
```

With dependency injection, one registration serves every environment; a section with
`"Enabled": false` skips the channel:

```csharp
builder.Services.AddHulaki()
    .AddTelegram("alerts", builder.Configuration.GetSection("Hulaki:Channels:alerts"))
    .AddNtfy("ops", o => o.BaseAddress = new Uri("https://ntfy.sh/"));
```

## Pages

- [[Delivery outcomes]]: the five statuses, the error codes, and when a retry helps.
- [[Channels]]: every channel, what it sends through, and its limits.
- [[Email]]: one SMTP server, or several accounts with failover through FreeTierMail.
- [[Testing]]: fake channels and the contract tests for provider authors.

## Limits

- `net10.0` only.
- A platform can change its API, pricing or availability at any time.
- Paid or verified platforms (X, Viber, WhatsApp, Facebook Pages) come after the free ones.
