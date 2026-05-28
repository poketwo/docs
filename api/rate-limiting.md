---
description: >-
  Learn about the Pokétwo API rate limits, how they work, and best practices for
  handling them in your application.
---

# Rate Limiting

{% hint style="warning" %}
This site is an early **work in progress**. Many pages may be missing or incomplete. Please let us know at [discord.gg/poketwo](https://discord.gg/poketwo) if you would like to help write or improve a page.
{% endhint %}

The Pokétwo API enforces rate limits to ensure fair usage and protect the service from abuse. All API consumers must respect these limits to maintain access.

## How Rate Limiting Works

Rate limits restrict the number of requests a client can make within a given time window. When you exceed a rate limit, the API will respond with an **HTTP 429 Too Many Requests** status code. The response will include headers indicating when you can retry.

### Rate Limit Headers

Every API response includes the following headers:

| Header                  | Description                                                        |
| ----------------------- | ------------------------------------------------------------------ |
| `X-RateLimit-Limit`     | The maximum number of requests allowed in the current time window. |
| `X-RateLimit-Remaining` | The number of requests remaining in the current time window.       |
| `X-RateLimit-Reset`     | Unix timestamp (in seconds) when the current window resets.        |
| `Retry-After`           | Seconds to wait before retrying (only present on 429 responses).   |

## Endpoint Rate Limits

Different endpoints have different rate limits depending on the nature of the operation.

| Endpoint Category      | Rate Limit          | Time Window | Notes                            |
| ---------------------- | ------------------- | ----------- | -------------------------------- |
| **General (GET)**      | 60 requests         | 60 seconds  | Standard read operations.        |
| **Search / List**      | 30 requests         | 60 seconds  | Pokémon search, market listings. |
| **Write (POST/PATCH)** | 20 requests         | 60 seconds  | Creating or updating resources.  |
| **Authentication**     | 10 requests         | 60 seconds  | Login, token refresh.            |
| **Bulk Operations**    | 5 requests          | 60 seconds  | Batch endpoints.                 |
| **Webhooks**           | 30 requests         | 60 seconds  | Webhook delivery endpoints.      |

{% hint style="info" %}
Rate limits are applied **per API key**. If you have multiple API keys, each key has its own independent rate limit counters.
{% endhint %}

## Handling Rate Limits

### Reading Rate Limit Headers

When making requests, always check the rate limit headers in the response to track your remaining quota.

```python
import requests

response = requests.get(
    "https://api.poketwo.net/v1/pokemon",
    headers={"Authorization": "Bearer YOUR_API_KEY"}
)

remaining = int(response.headers.get("X-RateLimit-Remaining", 0))
reset_time = int(response.headers.get("X-RateLimit-Reset", 0))

print(f"Requests remaining: {remaining}")
print(f"Window resets at: {reset_time}")
```

### Implementing Retry Logic

When you receive a 429 response, use the `Retry-After` header to wait before retrying.

```python
import time
import requests

def make_request(url, headers):
    while True:
        response = requests.get(url, headers=headers)

        if response.status_code == 429:
            retry_after = int(response.headers.get("Retry-After", 5))
            print(f"Rate limited. Retrying after {retry_after} seconds...")
            time.sleep(retry_after)
            continue

        return response
```

### JavaScript Example

```javascript
async function makeRequest(url, apiKey) {
  const response = await fetch(url, {
    headers: { Authorization: `Bearer ${apiKey}` },
  });

  if (response.status === 429) {
    const retryAfter = parseInt(response.headers.get("Retry-After") || "5", 10);
    console.log(`Rate limited. Retrying after ${retryAfter}s...`);
    await new Promise((resolve) => setTimeout(resolve, retryAfter * 1000));
    return makeRequest(url, apiKey);
  }

  return response;
}
```

### Proactive Rate Limit Management

Instead of waiting for a 429, you can proactively manage your request rate by reading the headers before each call.

```python
import time
import requests

class RateLimitedClient:
    def __init__(self, api_key):
        self.api_key = api_key
        self.remaining = None
        self.reset_time = None

    def request(self, method, url, **kwargs):
        if self.remaining is not None and self.remaining <= 0:
            wait_time = max(0, self.reset_time - time.time())
            if wait_time > 0:
                print(f"Waiting {wait_time:.1f}s for rate limit reset...")
                time.sleep(wait_time)

        response = requests.request(
            method, url,
            headers={"Authorization": f"Bearer {self.api_key}"},
            **kwargs
        )

        self.remaining = int(response.headers.get("X-RateLimit-Remaining", 0))
        self.reset_time = int(response.headers.get("X-RateLimit-Reset", 0))

        return response
```

## Best Practices

1. **Cache responses whenever possible.** Avoid making redundant requests for data that does not change frequently, such as Pokémon species information.

2. **Use bulk endpoints.** When you need data for multiple resources, prefer batch or list endpoints over making many individual requests.

3. **Implement exponential backoff.** If you are consistently rate limited, increase the delay between retries exponentially rather than retrying at a fixed interval.

4. **Monitor your usage.** Track the `X-RateLimit-Remaining` header to understand your consumption patterns and adjust your request rate accordingly.

5. **Avoid unnecessary polling.** Instead of polling for updates on a tight loop, use webhooks or longer polling intervals to reduce your request volume.

6. **Spread requests over time.** If you have a batch of requests to make, distribute them evenly over the time window rather than sending them all at once.

7. **Handle 429 errors gracefully.** Never ignore rate limit responses. Always wait the specified `Retry-After` duration before retrying.

{% hint style="danger" %}
Repeatedly ignoring rate limits or attempting to circumvent them may result in your API key being revoked. Respect the limits to maintain uninterrupted access.
{% endhint %}
