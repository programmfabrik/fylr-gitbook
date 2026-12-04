---
description: Running fylr behind a CDN such as AWS CloudFront, with a separate hostname for the origin
---

# CDN in front of fylr

A CDN (content delivery network) in front of fylr can log the traffic and filter it with a web application firewall (WAF). The setup has two hostnames:

```
browser → fylr.example.com → CDN → fylr-origin.example.com → fylr
```

* `fylr.example.com` is the public hostname. Users and integrations use it, and its DNS record points to the CDN.
* `fylr-origin.example.com` is the origin: the hostname only the CDN uses to reach fylr.

fylr needs no change for this. Two settings of the CDN are essential: it forwards the browser's `Host` header to the origin, and it caches nothing below `/api/`.

## Hostname and redirect

fylr compares the `Host` header of every request with the host of `fylr.externalURL` and redirects (308) any other host to `externalURL`. It does not look at the TLS server name (SNI), `X-Forwarded-Host` or `X-Forwarded-Proto`.

A CDN that sends `Host: fylr-origin.example.com` to the origin gets a redirect to `fylr.example.com`, which leads the browser back to the CDN, and the requests loop. Let the CDN forward the browser's `Host: fylr.example.com` instead, and keep the public hostname in `fylr.yml`:

```yaml
fylr:
  externalURL: "https://fylr.example.com"
```

fylr has no setting for additional hostnames, and this setup needs none, see [DNS Domains](dns-domains.md). fylr builds every URL it hands out from `externalURL`: file URLs, OAuth2 and SAML callbacks, links. The `Secure` flag of its cookies and HSTS follow the scheme of `externalURL`, and CORS admits its origin, see [Security headers and CORS](http-and-https.md#security-headers-and-cors). Sessions, single sign-on and CORS need nothing more than the CDN forwarding `Host`, the cookies, `Authorization` and `Origin`.

The origin needs a certificate the CDN accepts; for CloudFront, see [below](#example-aws-cloudfront-and-aws-waf). If fylr gets its certificate from Let's Encrypt itself, check that the renewal still works once `fylr.example.com` points to the CDN: Let's Encrypt then reaches `fylr.example.com` through the CDN.

## Client address

fylr reads the client address from `x-real-ip`, or else from the last entry of `x-forwarded-for`, and only when the request comes from a peer listed in `fylr.trustedProxies`, see [Trusting a proxy for the client address](../installation/linux-docker-compose/proxy-and-fylr.md#trusting-a-proxy-for-the-client-address). fylr uses this address for IP-filtered group membership, the lockout after failed logins and the audit log. It has no rate limit of its own, and a session is not bound to an address.

Do not list the address ranges of a CDN in `fylr.trustedProxies` when its other customers share them, as they do with CloudFront: then any other customer of the CDN could name any client address. Put a reverse proxy at the origin instead, one that

* rejects every request without a secret header that the CDN adds to each request it sends to the origin, so that nobody can bypass the CDN and its WAF by calling `fylr-origin.example.com` directly,
* takes the client address from the header the CDN sets and passes it to fylr in `x-real-ip`,
* is the only peer fylr trusts. A proxy that connects to fylr over loopback needs no entry in `fylr.trustedProxies`. With fylr in a Docker container, list the gateway address of its Docker network.

The proxy terminates TLS for the origin hostname, and fylr listens without TLS behind it, see [You provide the service that does HTTPS](http-and-https.md#you-provide-the-service-that-does-https). An nginx example for CloudFront is [below](#nginx-at-the-origin).

## Uploads, WebSocket and timeouts

* **Uploads:** each file is one POST to `/api/v1/eas/put`, with the file as the request body. Its size is limited by the upload settings of the base configuration; fylr's web server adds no limit of size or time. A body size limit in the CDN, the WAF or the origin proxy blocks larger uploads.
* **WebSocket:** the web frontend keeps a WebSocket open to `/api/v1/event/stream`, over HTTP/1.1. The CDN and the origin proxy have to pass the WebSocket handshake on, `Sec-WebSocket-Protocol` included. From fylr 6.36.0 on, fylr sends a ping over it every 25 seconds, so an idle timeout above that, such as CloudFront's of about 10 minutes or nginx's `proxy_read_timeout` of 60 seconds by default, does not end it. If the connection drops anyway, the frontend reconnects every 3 seconds; after more than ten failed reconnects in a row it polls `/api/v1/event/poll` every 3 seconds instead, until the page is reloaded. Up to fylr 6.35, fylr sends nothing over a quiet connection, so an idle timeout ends it, and after more than ten drops the frontend polls instead: set the idle timeout of the origin proxy well above the CDN's.
* **Timeouts:** fylr's web server sets no request timeout. If long-running requests, such as large uploads or exports, end with a 504, raise the response timeout of the CDN and of the origin proxy.

## Caching

Cache nothing at the edge: one rule for all paths, with caching disabled.

* Responses below `/api/` carry data of the user who asked. fylr sends most of them with `Cache-Control: no-store`, but some, file downloads among them, allow browsers to cache them. fylr delivers a file only with a valid session or a signed URL that expires. A cache at the edge would deliver it to anyone who has the URL, even after the signature has expired or the right to the file has been revoked.
* The web frontend (`/`, `/web/`, `/cui/`) is sent with `Cache-Control: no-cache, must-revalidate`, and its file names carry no version. A lifetime forced on these at the edge keeps serving the old frontend after a fylr update.

If you want edge caching anyway, limit it to `/web/*` and `/cui/*` and let it follow the cache headers of the origin. Never cache `/api/*`, `/oauth2/*`, `/login`, `/logout`, `/share/*`, `/inspect/*` or `/`.

## Example: AWS CloudFront and AWS WAF

{% hint style="info" %}
The CloudFront and AWS WAF settings follow the AWS documentation. Check them against your distribution.
{% endhint %}

### Distribution

* **Origin:** `fylr-origin.example.com`, protocol HTTPS only. Add a custom header, for example `X-Origin-Verify` with a long random value, which the origin proxy checks.
* **Default behavior**, for all paths:
  * cache policy `CachingDisabled` (managed),
  * origin request policy `AllViewer` (managed), not `AllViewerExceptHostHeader`. It forwards the `Host` header, all other headers with `Authorization`, `Origin` and the WebSocket headers among them, all cookies and all query strings,
  * allowed HTTP methods `GET, HEAD, OPTIONS, PUT, POST, PATCH, DELETE`. The API needs all of them, and the default `GET, HEAD` blocks every upload and every save.
* **Origin certificate:** it must be valid for `fylr-origin.example.com` or, since `AllViewer` forwards the `Host` header, for `fylr.example.com`. Otherwise CloudFront answers with 502.
* **Origin response timeout:** 30 seconds by default. Raise it if long-running requests end with a 504.
* **WebSocket:** CloudFront passes WebSockets over HTTP/1.1 and closes them after about 10 minutes without data.
* **Client address:** CloudFront appends the viewer's address to `X-Forwarded-For`, as the last entry. `AllViewer` also forwards an `X-Real-IP` header sent by the viewer, and all AWS customers share the CloudFront address ranges, so the origin proxy sets `x-real-ip` itself.

### AWS WAF

With the managed core rule set `AWSManagedRulesCommonRuleSet`:

* `SizeRestrictions_BODY` blocks request bodies larger than 8 KB. Override it to Count, otherwise uploads, saving records and larger searches are blocked.
* The cross-site scripting rule for the body, `CrossSiteScripting_BODY`, can match records whose fields contain HTML. After the switch, watch the WAF logs for blocked requests to `/api/`.

### nginx at the origin

nginx between CloudFront and fylr, with fylr listening on port 80 without TLS on the same host. Use it as a starting point: adapt the names, the certificate, the address of fylr and the secret.

```nginx
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

server {
    listen 443 ssl;
    server_name fylr.example.com;

    ssl_certificate     /etc/nginx/tls/fylr.crt;
    ssl_certificate_key /etc/nginx/tls/fylr.key;

    # only CloudFront knows the value of the custom origin header
    if ($http_x_origin_verify != "a-long-random-secret") {
        return 403;
    }

    # the client address: the last entry of X-Forwarded-For, accepted only
    # from CloudFront. List every CLOUDFRONT_ORIGIN_FACING range of
    # https://ip-ranges.amazonaws.com/ip-ranges.json
    set_real_ip_from 192.0.2.0/24;
    real_ip_header   X-Forwarded-For;

    client_max_body_size    0;     # the upload limits of fylr apply
    proxy_request_buffering off;   # pass uploads on while they arrive
    proxy_read_timeout      1h;    # above CloudFront's idle timeout
    proxy_send_timeout      1h;

    location / {
        proxy_pass         http://127.0.0.1:80;
        proxy_http_version 1.1;
        proxy_set_header   Host       $host;
        proxy_set_header   X-Real-IP  $remote_addr;
        proxy_set_header   Upgrade    $http_upgrade;
        proxy_set_header   Connection $connection_upgrade;
    }
}
```

`server_name` is the public hostname, because CloudFront forwards it as `Host`. nginx connects to fylr over loopback, so `fylr.trustedProxies` needs no entry. With fylr in a Docker container, list the gateway address of its Docker network instead.
