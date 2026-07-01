# banking-bouncer

Tiny HTTPS -> loopback bouncer for PSD2 OAuth callbacks.

The bank's PSD2 consent flow requires an HTTPS redirect URL. Local scripts listen on `http://127.0.0.1:8765/callback`, which most aggregators refuse. This page is the smallest possible workaround: served over HTTPS by GitHub Pages, it does a client-side redirect that hands the OAuth `?code=&state=` params off to the local listener.

**No data is stored, logged, or sent anywhere else.** The full source is [`index.html`](./index.html) - three lines of JavaScript.

Used with a personal Belgian bank aggregation script that talks to Enable Banking. Repo is public because there is nothing sensitive in it and OAuth redirect URIs are inherently public.
