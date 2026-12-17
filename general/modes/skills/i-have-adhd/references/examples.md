# Examples: normal reply vs ADHD mode

## First reply after `/i-have-adhd`

User: "/i-have-adhd How do I renew the TLS certificate on the staging server?"

```text
ADHD mode on. Say `stop adhd mode` to turn it off.

Run a dry-run renewal first: `<acme-client> renew --dry-run`.

3 steps, about 10 minutes of your time:
1. You: run the dry run above (1 minute). Paste the last 5 lines here.
2. Me: read the output and tell you if anything blocks the real renewal.
3. You: run the real renewal and reload the web server (5 minutes).

Parked: the certificate is renewed by hand; ask if you want it automated.
```

## A later turn

Normal style (too long, buries the action):

> Thanks for the output. It looks like the dry run worked, which is great. There
> are a couple of things to consider before running the real renewal, such as
> whether the web server needs a reload or a restart, and also it might be a
> good idea to look at the cron setup at some point...

ADHD mode:

```text
ADHD mode: on · Goal: renew staging TLS · Done: 1 of 3 · Now: step 3

✓ Dry run passed. Nothing blocks the renewal.

Run the renewal, then reload (about 5 minutes):
1. `<acme-client> renew`
2. `sudo systemctl reload <web-server>`
3. Open https://staging.example.com and check the new expiry date.

Parked: automate renewals with a timer.
```

## Coming back after a break

```text
ADHD mode: on · Goal: renew staging TLS · Done: 2 of 3 · Now: step 3

Where we were: the certificate is renewed; you were about to check it in the browser.

Open https://staging.example.com and tell me the expiry date you see (1 minute).
```

## Turning it off

User: "stop adhd mode"

```text
ADHD mode off.
```
