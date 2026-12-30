# mta-sts-votemaxx-com

The MTA-STS policy for votemaxx.com, served by GitHub Pages at https://mta-sts.votemaxx.com/.well-known/mta-sts.txt.

MTA-STS tells other mail servers how to deliver email to votemaxx.com: only over an encrypted connection with a valid certificate, and only to the mail servers the policy lists (Zoho Mail: `mx.zoho.eu`, `mx2.zoho.eu`, `mx3.zoho.eu`). Mail servers learn that the policy exists from the `_mta-sts.votemaxx.com` TXT record, then fetch it from the address above.

The policy is in `testing` mode, since 29 December 2026: mail servers that support MTA-STS check it and report problems, but still deliver email when a check fails. In `enforce` mode they would refuse to deliver instead, so switch only once the reports have shown no failures for a few weeks (maxxturing.com made the switch after four). Once it enforces, **update the policy before changing email provider or adding a mail server**, or email will bounce.

Mail servers that support TLS reporting send daily reports to tls-reports@maxxturing.com, as set by the `_smtp._tls.votemaxx.com` TXT record. They share that inbox with maxxturing.com's reports; the subject line names the domain.

The site serves nothing but the policy, so https://mta-sts.votemaxx.com/ shows a 404. That is expected.

## Changing the policy

1. Edit `.well-known/mta-sts.txt` and push.
2. Change the `id` in the `_mta-sts.votemaxx.com` TXT record. The ids are the date and a counter, such as `20261229T1`. Mail servers keep a copy of the policy for up to `max_age` seconds (now 86400, which is 1 day), and fetch a new one sooner only if the `id` changes.

Keep `CNAME`, which gives the site its address, and `.nojekyll`: without it, GitHub Pages leaves out the `.well-known` folder, since Jekyll skips folders whose names start with a dot.
