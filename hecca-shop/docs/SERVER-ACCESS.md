# Server access

Canonical, session-agnostic guide to the Namecheap cPanel host that runs
heccahybrid.com. Read this before touching the server.

**No secrets live in this file.** The private key and the mailbox password exist
only on the server and in the container at `~/.ssh/`. Never copy either here.

---

## TL;DR

```bash
ssh sheep                                        # shell on the host
cd ~/projects/heccahybrid && ./deploy.sh         # publish the site
ssh sheep 'php -l heccahybrid.com/contact.php'   # syntax check after deploy
```

If `ssh sheep` fails, jump to **Rebuilding access**.

---

## Host

| Item | Value |
| --- | --- |
| Provider | Namecheap shared hosting |
| Package | StellarPlus18 |
| Server | `premium224.web-hosting.com` |
| Public IP | `66.29.146.18` |
| SSH port | **21098** (not 22) |
| SSH user | `openentf` (uid 1733) |
| cPanel | 134.0.71 |
| OS | CloudLinux 8 (CageFS) |
| PHP | 8.3.36 CLI |
| rsync | 3.1.3 |
| Document root | `/home/openentf/heccahybrid.com` |
| Private data | `/home/openentf/heccahybrid-data` |

---

## The SSH alias

Lives in `~/.ssh/config` **in the container**, not on the server:

```
Host sheep
    HostName premium224.web-hosting.com
    User openentf
    Port 21098
    IdentityFile ~/.ssh/heccahybrid_deploy
    IdentitiesOnly yes
    BatchMode yes
```

- Key type: **ed25519**
- Private key: `~/.ssh/heccahybrid_deploy` (mode 600, container only)
- Public key comment: `heccahybrid-deploy@penguin`
- Fingerprint: `SHA256:TI+kI6qMSpd1Cf5Y5t3XAhv45R33OaTMTtkVC0BAxnw`
- Authorized in **cPanel -> Security -> SSH Access -> Manage SSH Keys**
  (import, then click *Authorize* — importing alone is not enough)

Password auth is not available. Key only.

---

## Rebuilding access (new container, or key lost)

The private key never goes to Drive, so a fresh container has no access. That is
intentional. To restore it:

1. Generate a new pair:
   ```bash
   ssh-keygen -t ed25519 -f ~/.ssh/heccahybrid_deploy -C heccahybrid-deploy@penguin -N ''
   chmod 600 ~/.ssh/heccahybrid_deploy
   cat ~/.ssh/heccahybrid_deploy.pub
   ```
2. Hand the **public** line to David. He pastes it into
   **cPanel -> Security -> SSH Access -> Manage SSH Keys -> Import Key**, then
   clicks **Authorize**.
3. Recreate the `Host sheep` block above in `~/.ssh/config`.
4. Test: `ssh sheep 'id -un'` should print `openentf`.

If cPanel shows SSH Access disabled entirely, the feature has to be enabled on
the hosting package first — that is a provider-side setting.

---

## Where things live

| Path | Contents |
| --- | --- |
| `/home/openentf/heccahybrid.com/` | Document root. Deployed from `~/projects/heccahybrid/public/` |
| `/home/openentf/heccahybrid-data/` | Private, `0700`, outside the web root |
| `.../heccahybrid-data/messages.csv` | Contact form submissions |
| `.../heccahybrid-data/subscribers.csv` | Launch signups |
| `.../heccahybrid-data/mail-config.php` | SMTP credentials, `0600`. **Never in Drive** |
| `.../heccahybrid-data/lib/notify.php` | Mail helper: SMTP first, `mail()` fallback |
| `.../heccahybrid-data/lib/smtp-mailer.php` | Dependency-free SMTP client |

The document root also contains a `cgi-bin/` and `assets/` directory. Leave
`cgi-bin/` alone.

---

## Deploying

`~/projects/heccahybrid/deploy.sh` handles both halves:

- `public/` -> `sheep:heccahybrid.com/` with `--delete`
- `lib/*.php` -> `sheep:heccahybrid-data/lib/` (no `--delete`)

Never point `--delete` at `heccahybrid-data/` — the CSVs and credentials live
there and would be erased.

After any PHP change:

```bash
ssh sheep 'php -l heccahybrid.com/contact.php && php -l heccahybrid.com/subscribe.php'
```

---

## Five things that will waste your time

1. **DNS from this container is intercepted.** The hotspot answers plain UDP/53
   queries from its own cache, and it answers *identically for every resolver* —
   so `dig`, `nslookup`, or a raw socket query to `8.8.8.8` will confidently
   return stale records. `dig` is not installed anyway. **Always verify DNS over
   HTTPS**, which is not intercepted:
   ```
   https://cloudflare-dns.com/dns-query?name=<name>&type=<type>
   https://dns.google/resolve?name=<name>&type=<type>
   ```
   Diagnostic tell: if every "server" returns byte-identical answers with an
   identical TTL, you are reading a proxy cache, not the zone.

2. **CloudLinux CageFS blocks outbound port 25.** A script dialling port 25 from
   the account will fail. PHP `mail()` still works, because `/usr/sbin/sendmail`
   is a CageFS proxy that hands off to the host MTA *outside* the cage. For
   direct sending, use authenticated SMTP on **465**.

3. **cPanel keeps its own DNS zone**, separate from Namecheap's authoritative
   one. `uapi Email list_mxs domain=...` reports the local zone, which can
   disagree with public DNS. Do not treat it as truth.

4. **Exim logs and the mail queue are not readable** as the account user.
   `exim -bpc` returns "permission denied; not admin". Diagnose by sending a real
   test message to an inbox you can read, not by inspecting the queue.

5. **The MX record does not decide where `mail()` delivers.** cPanel decides
   that, based on whether the domain is in its local mail domains list. A domain
   can have remote MX and still be delivered locally.

---

## Mail, as configured (2026-11-16)

| Item | Value |
| --- | --- |
| Inbound MX | `mx1.privateemail.com`, `mx2.privateemail.com` (both priority 10) |
| SPF | `v=spf1 include:spf.privateemail.com ~all` |
| DKIM | TXT at `default._domainkey` (key not yet verified against PrivateEmail's) |
| Mailbox | `support@heccahybrid.com` |
| Site sending | Authenticated SMTP, `smtp.privateemail.com:465` |
| Sender name | `HECCA Online Store` |
| Bounce address | `support@heccahybrid.com` |

The forms store to CSV **first**, then notify. A mail failure never loses a
submission.

Why authenticated SMTP rather than `mail()`: `mail()` sends from the shared
hosting IP, which soft-fails the domain's SPF and gets filtered as junk.
Authenticating as the mailbox makes the message genuinely come from PrivateEmail.

---

## Safe checks

```bash
ssh sheep 'id; hostname; php -v | head -1'          # connectivity
ssh sheep 'tail -3 ~/heccahybrid-data/messages.csv' # recent submissions
ssh sheep 'ls -l ~/heccahybrid-data/mail-config.php'# should be -rw------- (600)
```

## Never

- Put the private key, the mailbox password, or `mail-config.php` in Drive.
- Run git inside `~/gdrive`.
- `rsync --delete` into `~/heccahybrid-data`.
- Add a second TXT record at an existing DKIM selector — two records at one
  selector breaks verification entirely.
