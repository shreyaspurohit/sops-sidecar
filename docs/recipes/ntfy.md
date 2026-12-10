# Recipe: ntfy with its users and access tokens from sops-sidecar

[ntfy](https://github.com/binwiederhier/ntfy) is a push-notification server. It can define users, topic access and access tokens declaratively in `server.yml` (`auth-users`, `auth-access`, `auth-tokens`). Those settings have no `_FILE` variant, and an environment variable would put them in `docker inspect`. In this recipe:

- the non-secret `server.yml` stays in the project folder;
- sops-sidecar writes the secret part (password hashes and tokens) as a YAML fragment;
- a short entrypoint appends the fragment to a private copy of the config before ntfy starts.

This differs from the [env-wrapper recipe](env-wrapper.md) in that nothing is exported as an environment variable. The secret part reaches ntfy only as a config file in a tmpfs that only ntfy's user can read.

## What has been tested

One run on a Linux x86_64 host (kernel 4.4) with Docker 24.0.2 and Compose v2.20.1. It used the released sops-sidecar v0.2.0 image and ntfy 2.38.4, with ntfy running as a non-root uid.

| Check | Result |
|---|---|
| The fragment file in the ntfy container | Owned by ntfy's uid, mode `0400`, on a read-only tmpfs mount |
| The merged config written by the entrypoint | Owned by ntfy's uid, mode `0600`, in a `0700` tmpfs |
| Password hashes and tokens in `docker inspect` of every container in the project | None |
| Users, topic access and tokens from the fragment | Applied: each account can do exactly what its `auth-access` line grants, and a wrong password gets 401 |
| ntfy started with an empty state folder (no `auth.db`) | ntfy creates the database with every user and token from the fragment |
| A copy of `auth.db` taken with `sqlite3 .backup`, restored into a throwaway container | Same users and tokens; `PRAGMA integrity_check` returns `ok` |
| The entrypoint started with an empty secrets mount (no fragment yet) | `cat` fails and the container exits with status 1 before ntfy starts |

**Not tested:**

- The steps in [Change a value](#change-a-value), and a HUP alone. ntfy reads its config only at start, so the steps restart it after the sidecar has rewritten the fragment.
- Docker's restart policy bringing ntfy up once the fragment appears after a reboot. Only the exit itself was tested.

## How it fits together

- **The fragment is one secret.** Its SOPS key (`auth_yml` here) holds a YAML block with `auth-users` and `auth-tokens`, and the map file writes it as `auth.yml`. With both lists in one value, the file is always a complete, valid fragment.
- **`auth-access` stays in the plain `server.yml`.** Topic permissions name users and topics but are not secret, and they're easier to review when visible.
- **The entrypoint** joins `server.yml`, a newline, and the fragment into a file in a private tmpfs, then `exec`s `ntfy serve --config` on it.
  - If the fragment is missing (the sidecar hasn't written it yet after a reboot), `cat` fails and the container exits.
  - With `restart: unless-stopped`, Docker then starts it again (the exit was tested; the restart was not).
- **The sidecar runs as root with only `CHOWN` and `FOWNER`,** as in the [authentik recipe](authentik.md), so it can give the file to ntfy's uid. `age.key` is owned by `0:0` with mode `0400`.
- **ntfy's uid:**
  - The ntfy image runs as root unless `user:` is set.
  - This recipe uses `61000:61000`, an otherwise unused uid. Any unused uid works.
  - The state folder must be owned by that uid.
  - Use the same number in the map file and in the `/run/ntfy` tmpfs options.
- **Secrets for host scripts,** such as monitoring ping URLs, can sit in the same SOPS file with their own map entries owned by `0:0`. ntfy never reads them.

## Map file

`secrets.map.yaml`:

```yaml
# 61000 is the uid ntfy runs as (the `user:` line in compose.yaml).
files:
  - key: auth_yml
    path: auth.yml
    uid: 61000
    gid: 61000
    mode: "0400"
```

## Compose

```yaml
services:
  secrets:
    image: ghcr.io/shreyaspurohit/sops-sidecar:0.2.0@sha256:a59645a3fbfea2621d54dd79635d2535005acbc22f2d2b68b8c49568dbabaded
    user: "0:0"
    read_only: true
    network_mode: none
    cap_drop: [ALL]
    cap_add: [CHOWN, FOWNER]
    security_opt:
      - no-new-privileges:true
    restart: unless-stopped
    volumes:
      - /path/outside/project/age.key:/config/age.key:ro
      - ./secrets.sops.yaml:/config/secrets.sops.yaml:ro
      - ./secrets.map.yaml:/config/secrets.map.yaml:ro
      - secrets:/secrets
    healthcheck:
      test: ["CMD", "/sops-sidecar", "health"]
      interval: 2s
      timeout: 3s
      retries: 15

  ntfy:
    image: binwiederhier/ntfy:v2
    user: "61000:61000"
    read_only: true
    cap_drop: [ALL]
    security_opt:
      - no-new-privileges:true
    restart: unless-stopped
    entrypoint:
      - /bin/sh
      - -c
      - |
        set -eu
        umask 077
        { cat /etc/ntfy/server.yml; echo; cat /run/secrets/auth.yml; } > /run/ntfy/server.yml
        exec ntfy serve --config /run/ntfy/server.yml
      - --
    tmpfs:
      - /run/ntfy:size=1m,mode=0700,uid=61000,gid=61000,noexec,nosuid,nodev
      - /tmp:size=8m,mode=1777,noexec,nosuid,nodev
    volumes:
      - ./server.yml:/etc/ntfy/server.yml:ro
      - ./state:/var/lib/ntfy
      - secrets:/run/secrets:ro
    healthcheck:
      test: ["CMD", "wget", "-q", "-T", "3", "-O", "/dev/null", "http://127.0.0.1:2586/v1/health"]
      interval: 30s
      timeout: 5s
      retries: 3
    depends_on:
      secrets:
        condition: service_healthy

volumes:
  secrets:
    driver: local
    driver_opts:
      type: tmpfs
      device: tmpfs
      o: "size=1m,mode=0711,nosuid,nodev,noexec"
```

The trailing `--` becomes `$0` for `sh -c`. The [authentik recipe](authentik.md#where-the-numbers-come-from) explains the volume options.

`server.yml` holds everything that isn't secret: `auth-file`, `auth-default-access: deny-all`, the `auth-access` lines, `listen-http`, `base-url` and so on. It must not contain `auth-users` or `auth-tokens`. The fragment adds those keys, and a key defined twice is either an error or silently overridden, depending on the YAML parser.

## Create the SOPS file

Generate the bcrypt hashes and the tokens with ntfy's own commands, so their format matches what the server expects:

```sh
docker run --rm -it binwiederhier/ntfy:v2.38.4 user hash     # prompts for the password, prints $2a$10$...
docker run --rm binwiederhier/ntfy:v2.38.4 token generate    # prints tk_ followed by 29 characters
```

Write the fragment as the value of `auth_yml` in `plain.yaml`:

```yaml
auth_yml: |
  auth-users:
    - "reader:$2a$10$...:user"
    - "publisher:$2a$10$...:user"
  auth-tokens:
    - "publisher:tk_...:publisher token"
```

Then encrypt it. `$ME` and `$STACK` are the age public keys, as in the [poznote recipe](poznote.md#create-the-sops-file):

```sh
sops encrypt --age "$ME,$STACK" --input-type yaml --output-type yaml \
  --filename-override secrets.sops.yaml plain.yaml > secrets.sops.yaml
rm plain.yaml
```

Keep `plain.yaml` in a `0700` temporary folder and delete it right after encrypting. A user who only publishes with a token still needs an `auth-users` line: use the hash of a random password that nobody keeps.

## Roll it out

1. Copy the stack age key to the path the compose file mounts, then run `sudo chown 0:0 age.key && sudo chmod 0400 age.key`.
2. Create `state/`, owned by ntfy's uid with mode `0700`: `sudo install -d -o 61000 -g 61000 -m 0700 state`.
3. Put `server.yml`, `secrets.sops.yaml` and `secrets.map.yaml` in the project folder.
4. Run the sidecar's `check` command as in the [poznote recipe](poznote.md#roll-it-out). It lists `auth_yml`.
5. Run `docker compose up -d`. Then `curl` the health endpoint and try one publish with a token.

## Change a value

1. Run `sops edit secrets.sops.yaml` on the workstation, then copy it over the host's file with `cat new > secrets.sops.yaml`.
2. Run `docker compose kill -s HUP secrets` and wait for the sidecar to log `secrets written`.
3. Run `docker compose restart ntfy`.

## Backups

The live `auth.db` holds the bcrypt hashes and the tokens themselves, so treat backups of the state folder as secret. Because users and tokens come from the fragment, an empty state folder rebuilds them. A backup of `auth.db` is only needed for anything created at runtime. Copy it with `sqlite3 auth.db ".backup copy.db"` rather than copying the live file.

## Reboots

As with the other recipes, Docker restarts containers after a reboot without waiting for `depends_on`. ntfy exits until the fragment exists (tested), and its restart policy should bring it up once it does (not tested here). See [reboot ordering](../reboot-ordering.md).
