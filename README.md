# Pocket ID: one passkey login for Immich, Portainer, Grafana and Proxmox

These are the files, settings and commands from my Pocket ID video. I tested everything here in a lab on December 17, 2026, except the parts marked as not tested.

Video: https://youtu.be/9YG5oiCu28E

| App | Version I used |
|---|---|
| Pocket ID | 3.2.0 |
| Nginx Proxy Manager | 2.17.1 |
| Immich | 3.4.3 |
| Portainer CE | 2.45.6 LTS |
| Grafana | 13.4.0 |
| Proxmox VE | 9.3.1 |

I use `example.com` below. Replace it with your own domain everywhere.

## What you need

- A server with Docker and Docker Compose.
- A domain name. A free DuckDNS name works.
- A reverse proxy with a certificate your browser trusts. I use Nginx Proxy Manager with a wildcard certificate.
- An HTTPS address for every app you want to connect, added in the proxy first. For Proxmox the proxy host uses scheme `https` and port `8006`.

The apps talk to Pocket ID directly to finish a sign-in, so each app's server has to be able to open the Pocket ID address too. You don't need to open any ports on your router for this.

## Install Pocket ID

Run this on the same machine as Nginx Proxy Manager, because the proxy reaches Pocket ID by its container name. If Docker says permission denied, put `sudo` in front of the docker commands.

```bash
mkdir pocket-id && cd pocket-id
docker network ls
```

Find the network your proxy uses. Mine is called `proxy`. If you followed my Nginx Proxy Manager video, yours is called `npm_default`. Use your name in the next command, and in the two places in `compose.yaml` that say `proxy`.

```bash
docker network inspect proxy | grep Subnet
```

Copy [compose.yaml](compose.yaml) into the folder, and copy [.env.example](.env.example) there as `.env`. Set `APP_URL` to your address and `TRUST_PROXY` to the range the last command printed. Then add the encryption key and start it:

```bash
chmod 600 .env
echo "ENCRYPTION_KEY=$(openssl rand -base64 32)" >> .env
docker compose up -d
docker compose ps
```

Run the `echo` line only once. After a few seconds the status should say healthy.

Some guides set `TRUST_PROXY=true`. That makes Pocket ID believe the visitor address sent by anything that can reach it, so I use the proxy's range instead. Every container on that network is trusted too, so only put containers you trust on it.

### Proxy host

| Field | Value |
|---|---|
| Domain | `id.example.com` |
| Scheme | `http` |
| Forward hostname | `pocket-id` |
| Port | `1411` |
| SSL | your certificate, Force SSL on, HTTP/2 on |

Open `https://id.example.com` right after that and create the first account, because anyone who can reach the page before you can claim the administrator account. Use the same email address you already have in Immich.

Add a second passkey on another device before you depend on this. It's under My account > Passkeys. I did not test this part.

### Turn off self-service account editing

Do this before you add anyone else. By default people can change their own email address and username in Pocket ID, and the address isn't verified. Immich links an account by its email address, and Portainer and Proxmox use the username, so somebody could type in another person's and get their account.

In Pocket ID, go to Administration > Configuration > General and turn off Self-service account editing. This setting comes from the Pocket ID documentation.

## Groups

A new client lets nobody in until you allow a group on its Access tab, so I make the groups first. Save after you pick the groups.

| Group | Members | Apps |
|---|---|---|
| Admins | Alex | Immich, Portainer, Grafana, Proxmox |
| Family | Sam | Immich |

## Callback URLs

Create one OIDC client per app in Pocket ID. The client secret is shown once, so keep that tab open until you have pasted it.

| App | Callback URL |
|---|---|
| Immich | `https://immich.example.com/auth/login` |
| | `https://immich.example.com/user-settings` |
| | `app.immich:///oauth-callback` |
| Portainer | `https://portainer.example.com/` |
| Grafana | `https://grafana.example.com/login/generic_oauth` |
| Proxmox | `https://proxmox.example.com` |

A callback with a path has to match exactly. One without a path, like the Proxmox one, accepts every page on that host. Leave the client type on Confidential. The `app.immich` one is for the phone app. I took it from the Immich documentation and did not test it on a phone.

## If you already have an account in the app

| App | What it matches on | What happens |
|---|---|---|
| Immich | email address | your existing account is linked |
| Portainer | username | the account with the same username is used |
| Grafana | its own link to Pocket ID | with Allow sign up off, my existing account with the same details was refused |
| Proxmox | username in the PocketID realm | you get a new user, separate from `root@pam` |

## Immich

Administration > Settings > Authentication Settings > OAuth

| Field | Value |
|---|---|
| Login with OAuth | on |
| Issuer URL | the Discovery URL from Pocket ID |
| Client ID, Client secret | from Pocket ID |
| Button text | Login with Pocket ID |

Leave password login on. Leave Auto register on too, so a new person gets an account at the first sign-in. Immich links an existing account when the email address is the same, so only give people an email address that is really theirs.

## Portainer

Settings > Authentication > OAuth > Custom, with Use SSO and Automatic user provisioning on. Leave Hide internal authentication prompt off, because that button is your way in if Pocket ID is down.

| Field | Value |
|---|---|
| Client ID, Client secret | from Pocket ID |
| Authorization URL | `https://id.example.com/authorize` |
| Access token URL | `https://id.example.com/api/oidc/token` |
| Resource URL | `https://id.example.com/api/oidc/userinfo` |
| Redirect URL | `https://portainer.example.com/` |
| Logout URL | `https://id.example.com/api/oidc/end-session` |
| User identifier | `preferred_username` |
| Scopes | `email openid profile` |

The first sign-in creates a user with no access to any environment. Sign in through Use internal authentication, open the user under User-related > Users, and turn on Administrator if you trust that person with everything Portainer manages.

Once OAuth is on, only the first admin account Portainer ever had can still use a password, so keep that password. Don't give an old username to a new person, because Portainer would give them the old account.

## Grafana

Administration > Authentication > Generic OAuth

| Field | Value |
|---|---|
| Display name | Pocket ID |
| Client ID, Client secret | from Pocket ID |
| Scopes | `openid` `profile` `email` (remove `user:email`) |
| Discovery | click Enter OpenID Connect Discovery URL and paste it |
| Allow sign up | on |
| Skip organization role sync | on |

New people arrive as Viewer. With Allow sign up off, I got "Sign up is disabled" even for a user that already existed in Grafana.

## Proxmox

Datacenter > Permissions > Realms > Add > OpenID Connect Server

| Field | Value |
|---|---|
| Issuer URL | `https://id.example.com` (the plain address, not the Discovery URL) |
| Realm | `PocketID` |
| Client ID | from Pocket ID |
| Client Key | the client secret |
| Autocreate Users | on |
| Username Claim | `username` |

Set the username claim before you save, because it can't be changed on an existing realm.

A new user sees no virtual machines or containers. Sign in as root with the Linux PAM realm and add Datacenter > Permissions > Add > User Permission:

| Field | Value |
|---|---|
| Path | `/vms` |
| User | `alex@PocketID` |
| Role | `PVEVMUser` |
| Propagate | on |

That role can start and stop machines, open their consoles, make backups and reach files inside machines that run the guest agent.

## Dockhand

I did not test this one. These settings come from the Dockhand documentation.

Settings > Authentication > SSO/OIDC > Add Provider, with the callback `https://dockhand.example.com/api/auth/oidc/callback` and the scopes `openid profile email`.

## Adding another person

1. In Pocket ID, add the user and pick a group.
2. Open the user, click Login code and create one. It works once.
3. Send the link privately. The person has to be on your home network or your VPN to open it.
4. They sign in and add their own passkey.

If somebody loses a device, delete its passkey in Pocket ID. Then open the user under Administration > Users, go to Devices and click Sign out everywhere. Sign the device out in each app as well. Removing someone from a group stops new sign-ins, but an app that is already open can stay open, and the account inside each app stays until you delete it there.

## If you lose your passkey

Run this in the `pocket-id` folder, with your own username:

```bash
docker compose exec pocket-id /app/pocket-id one-time-access-token alex
```

It prints a link that works once, within one hour. Sign in and add a new passkey straight away. Anyone who can run Docker commands on the server can do the same, so protect that login.

## If Pocket ID is down

In my test Immich was already open and kept working. For a new sign-in, use the local accounts:

| App | Way in |
|---|---|
| Immich | email and password |
| Portainer | Use internal authentication, with the first admin |
| Grafana | the local admin |
| Proxmox | root with the Linux PAM realm |

Keep those passwords somewhere that doesn't need Pocket ID.

## Backup and restore

Run these in the server's own Linux shell.

```bash
docker compose run --rm -T pocket-id /app/pocket-id export --path - > pocket-id-export.zip
```

Use a new file name each time, so a failed export can't replace a good one. Save `pocket-id-export.zip`, `.env` and `compose.yaml` somewhere encrypted that isn't on this server. The zip is not encrypted and the encryption key is not inside it, so you need both the zip and `.env`, and both should be kept private.

To restore, put the three files in a folder and run this. It erases whatever data that Pocket ID has now.

```bash
docker compose stop
docker compose run --rm -T pocket-id /app/pocket-id import --yes --path - < pocket-id-export.zip
docker compose up -d
```

I deleted the data volume and restored it this way. The users, groups and clients came back, and the same passkey signed in.

## Common errors

| What you see | What to check |
|---|---|
| The redirect_uri is not registered for this client | Copy the address from the message into the client's callback URLs, click Add, then Save |
| You're not allowed to access this service | The person's group isn't allowed on that client's Access tab |
| 502 Bad Gateway on the Pocket ID address | Pocket ID is stopped, or it isn't on the proxy's network |
| The browser shows a certificate warning | Fix the certificate first, passkeys need a trusted HTTPS page |
| You do not have access to any environment (Portainer) | The user has no rights in Portainer yet |
| Sign up is disabled (Grafana) | Turn on Allow sign up |

## Documentation

- [Pocket ID](https://pocket-id.org/docs)
- [Immich OAuth](https://docs.immich.app/administration/oauth)
- [Grafana Generic OAuth](https://grafana.com/docs/grafana/latest/setup-grafana/configure-access/configure-authentication/generic-oauth/)
- [Proxmox user management](https://pve.proxmox.com/wiki/User_Management)
