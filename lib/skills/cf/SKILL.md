---
name: cf
description: Use the Cloudflare REST API to inspect or manage zones, DNS records, and other Cloudflare resources with the configured Global API Key.
---

# Cloudflare REST API

Use `https://api.cloudflare.com/client/v4` for requests. The `CF` environment variable contains the Global API Key, and `EMAIL` contains the Cloudflare account email. Send them as `X-Auth-Key` and `X-Auth-Email`, respectively. Check that both variables are set and nonempty before making a request. Report missing variables by name. Keep credential values out of logs, files, and responses.

For example, list zones with this read-only request:

```bash
curl --silent --show-error --fail-with-body \
  -H "X-Auth-Key: $CF" \
  -H "X-Auth-Email: $EMAIL" \
  https://api.cloudflare.com/client/v4/zones
```

Use the [Cloudflare API reference](https://developers.cloudflare.com/api/) to confirm the method, parameters, and required IDs for the operation. For a zone-scoped request, resolve the zone ID by domain name with `GET /zones?name=<domain>` if needed. Follow the endpoint's pagination when the user needs the complete result set.

Check the HTTP status and the response's `success` and `errors` fields when present. Make changes only within the user's requested scope. Before retrying a write with an uncertain outcome, check whether it already took effect.
