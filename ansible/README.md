# Ansible deployment (Podman Quadlet)

[`install.yml`](./install.yml) runs the same stack as the `docker-compose.yml`
deployment under Podman Quadlet. Quadlet turns the units this playbook renders
into systemd services, so the stack is managed with `systemctl --user` instead
of `podman compose`. Compose remains the default standalone deployment; this is
the alternative for systemd hosts.

The stack runs rootless only, as a dedicated unprivileged account with
lingering enabled. The playbook runs without `become` and refuses to run as
root: rootful installs ran systemd units and image builds as root from files a
normal user could modify.

The `ledger_quadlet` role renders these units into
`~/.config/containers/systemd/ascender-ledger/`:

| Unit | Purpose |
| ---- | ------- |
| `ledger-web.build`, `ledger-web.container` | Reporting interface over HTTP and HTTPS on host ports 8080 and 8443 by default |
| `ledger-parser.build`, `ledger-parser.container` | Ascender log stream parser on HTTPS port 5000 |
| `ledger-db.build`, `ledger-db.container` | MySQL database, reachable only by the other containers on the private network |
| `ledger.network` | Private network shared by the three containers |
| `ledger-db-data.volume` | Persistent `/var/lib/mysql` storage |
| `ledger-vendor.volume` | Composer dependencies mounted over the deployment's missing `src/vendor` |

The database port is not published on the host. `ledger-web` and
`ledger-parser` reach it as `db` over the `ledger` network. The units refer to
the deployment directory (`ledger_repo_dir`) by absolute path for the image
build context and the `src` and `certs` bind mounts, so keep that directory in
place. Do not edit the rendered units: the playbook overwrites them and removes
any other file in that directory.

## Requirements

- Controller: `ansible-core` 2.16 or newer, and Git for remote installs.
- Managed host: Python, GNU tar, systemd, Podman with Quadlet `.build` support,
  and OpenSSL if generating a certificate.
- A dedicated account on the managed host with lingering enabled, so its user
  manager starts the stack at boot and keeps it running without a login
  session:

  ```bash
  sudo useradd --create-home ledger
  sudo loginctl enable-linger ledger
  ```

  The playbook tries to enable lingering itself, but a normal user usually
  needs an administrator or polkit authorization. If it cannot, it reports the
  command and continues.

## Secrets

Before the first deployment, give the four secret files in `secrets/` on the
controller unique values. The playbook refuses empty files and the values
published in the repository:

```bash
for f in admin_password db_ledger_password firstkey secondkey; do
  (umask 077; openssl rand -base64 32 | tr -d '\n' > "secrets/$f.txt")
done
```

`firstkey` and `secondkey` must be base64; the command above produces 32-byte
keys. `admin_password.txt` seeds the initial admin account (user `admin`).

## Install

For a remote installation, put the target in the `ledger` inventory group and
connect as the Ledger account:

```bash
cp ansible/inventory.example ansible/inventory   # then edit it
ansible-playbook -i ansible/inventory ansible/install.yml
```

```ini
[ledger]
ledger.example.com ansible_user=ledger
```

Ansible copies the application, build files, scripts, and secret inputs from
the controller. It creates `~/app/ascender-ledger` **on the target**, under the
Ledger account's home. No target checkout or manual file copy is needed.

For a local installation, run from the repository root as the account that
runs Ledger and owns the checkout. The checkout is used in place:

```bash
ansible-playbook -i 'ledger,' -c local ansible/install.yml
```

The playbook:

1. Checks the account, the Ansible version, and that no rootful install exists.
2. Transfers the selected Git revision (remote installs).
3. Generates a self-signed TLS certificate in `certs/` when none is present, or
   installs a supplied certificate and key.
4. Creates the `admin-password`, `db-ledger-password`, `firstkey`, and
   `secondkey` Podman secrets in the account's store, replacing only those
   whose input file changed.
5. Renders the Quadlet units with the configured ports.
6. Checks that the published ports are free and not below
   `net.ipv4.ip_unprivileged_port_start` (usually 1024). Ports of a Ledger
   service that is already running are not checked.
7. Recreates the `ledger-vendor` volume when `src/composer.lock` changed, so
   dependency updates take effect.
8. Reloads systemd and starts the services, restarting them only when
   something they use changed.

Bind-mounted `src/` files are made readable to the unprivileged container
workers, so installs with `umask 077` work. Secret input files are kept at mode
`0600` in a `0700` directory, and the TLS private key is `0600`.

## Variables

Set these in inventory or with `--extra-vars`:

| Variable | Default or purpose |
| --- | --- |
| `ledger_repo_dir` | Absolute deployment path on the target, without whitespace; defaults to `~/app/ascender-ledger` for remote installs and the current checkout for local installs. |
| `ledger_copy_source` | `true` for SSH installs; set `false` to use source and secret files already present at `ledger_repo_dir` on the target. |
| `ledger_source_ref` | Git revision to deploy from the controller checkout; defaults to `HEAD`. Commit application changes before deploying them. |
| `ledger_controller_secrets_dir` | Directory containing the four secret files on the controller; defaults to `secrets/` in the checkout. |
| `ledger_allow_default_secrets` | `false`. Set `true` only for an existing deployment that already runs with the published secret values; changing `firstkey` or `secondkey` there makes stored passwords and encrypted settings unreadable. |
| `ledger_http_port` | `8080`. |
| `ledger_https_port` | `8443`. |
| `ledger_ingest_port` | `5000`. |
| `ledger_http_bind` | `127.0.0.1`, so plaintext HTTP is only reachable from the host. Set `::1` for IPv6 loopback, or an empty string to publish HTTP on all addresses. HTTPS is always published on all addresses. |
| `ledger_tls_cert`, `ledger_tls_key` | Absolute paths to PEM files. Supply both or leave both unset to reuse or generate the certificate. |
| `ledger_tls_remote_src` | `true` for PEM paths on the target; set `false` to copy a supplied certificate and key from the controller. |
| `ledger_tls_hosts` | List of extra DNS names to include when generating a self-signed certificate. |
| `ledger_start` | `true`; set `false` to install or update without starting or restarting services. |

Re-run the playbook after changing the Git revision, secret files, or
variables. Source transfer updates files in place and leaves other files in the
deployment directory intact. Pending restarts from a run with
`ledger_start=false` are applied on the next run with `ledger_start=true`. Use
a separate account for each deployment on the same host: the units, container
names, and Podman secrets are per account.

## TLS

The web interface listens for HTTPS as well as HTTP. The HTTPS listener uses
`/etc/nginx/certs/ledger.crt` and `ledger.key`, which the containers mount
read-only from `certs/` in the deployment directory.

When `certs/ledger.crt` and `certs/ledger.key` do not exist, the playbook
generates a self-signed certificate with
[`scripts/gen-certs.sh`](../scripts/gen-certs.sh), which the Compose workflow
also uses. Its subject alternative names include the host's FQDN,
`localhost`, `127.0.0.1`, `::1`, `host.containers.internal`,
`host.docker.internal`, and every address on the host. Add more names with
`ledger_tls_hosts`:

```bash
ansible-playbook -i ansible/inventory ansible/install.yml \
  -e '{"ledger_tls_hosts": ["ledger.example.com"]}'
```

To use an existing or CA-issued certificate instead, set both files. They are
installed into `certs/` with mode `0644` for the certificate and `0600` for the
key:

```bash
ansible-playbook -i ansible/inventory ansible/install.yml \
  -e ledger_tls_cert=/etc/pki/tls/certs/ledger.crt \
  -e ledger_tls_key=/etc/pki/tls/private/ledger.key
```

To replace a generated certificate, remove both files from `certs/` and re-run
the playbook.

A self-signed certificate produces browser warnings until it is trusted.
Import `certs/ledger.crt` into the client trust store, or use `curl -k` for
checks.

The HTTP listener still serves the application rather than redirecting to
HTTPS. The published HTTPS port is configurable, so a redirect would have to
guess which port the client used. Use the HTTPS URL directly, and set Ledger's
`base_url` (Settings -> General) to it so report and password-reset emails link
to the encrypted endpoint:

```
https://ledger.example.com:8443
```

### Ingest listener (port 5000)

The parser accepts Ascender's log stream over HTTPS on the same certificate and
key. The host port defaults to 5000 and can be changed with
`ledger_ingest_port` when something else already uses it. Clients must trust
the certificate; while it is self-signed, Ascender's aggregator has to skip
verification.

Configure Ascender's logging settings:

| Setting | Value |
| ------- | ----- |
| `LOG_AGGREGATOR_TYPE` | `ledger` |
| `LOG_AGGREGATOR_HOST` | `https://host.containers.internal` |
| `LOG_AGGREGATOR_PORT` | `5000` |
| `LOG_AGGREGATOR_PROTOCOL` | `https` |
| `LOG_AGGREGATOR_PASSWORD` | Ledger's auth token |
| `LOG_AGGREGATOR_VERIFY_CERT` | `false` while the certificate is self-signed |

`LOG_AGGREGATOR_PROTOCOL=https` uses HTTPS unless the hostname starts with
`http://`, and `VERIFY_CERT=false` makes rsyslog accept the self-signed
certificate. The generated rsyslog action should contain `usehttps="on"`.
Switch `VERIFY_CERT` back to `true` after replacing the self-signed certificate
with one signed by a CA that Ascender trusts, or after adding the certificate to
Ascender's trust store. The certificate already includes
`host.containers.internal` in its subject alternative names.

## Composer dependencies

The containers bind mount `src/` over `/var/www/html`, so the PHP dependencies
that `vendor/autoload.php` loads come from the `ledger-vendor` volume. The image
runs `composer install` at build time, and the volume is seeded from that image
the first time a container starts.

The volume is not updated when it already exists, so the playbook records the
`src/composer.lock` it was seeded for. When a deployment brings a different
lock file, the playbook stops `ledger-web` and `ledger-parser`, removes the
volume, and restarts the stack, which rebuilds the images and seeds a new
volume from them. The first run after upgrading from an earlier version
refreshes the volume once, because no record exists yet. Runs with
`ledger_start=false` leave the volume alone and refresh it on the next run that
starts the services.

To refresh it by hand, as the Ledger account:

```bash
systemctl --user stop ledger-web.service ledger-parser.service
podman volume rm ledger-vendor
systemctl --user restart ledger-vendor-volume.service ledger-web.service ledger-parser.service
```

## Firewall

Publish the chosen web ports through the host firewall (8443 by default; HTTP
is on loopback unless `ledger_http_bind` is changed, so it needs no rule). The
containers also resolve `db` through Podman's DNS server on the bridge gateway,
so the host must accept DNS from the container subnet. The examples below use
`10.89.1.0/24`, the subnet Podman typically assigns to the `ledger` network;
check `podman network inspect ledger` as the Ledger account and substitute your
own value.

With `firewalld`:

```bash
sudo firewall-cmd --permanent --add-port=8443/tcp
sudo firewall-cmd --permanent --add-rich-rule='rule family=ipv4 source address=10.89.1.0/24 port port=53 protocol=udp accept'
sudo firewall-cmd --permanent --add-rich-rule='rule family=ipv4 source address=10.89.1.0/24 port port=53 protocol=tcp accept'
sudo firewall-cmd --reload
```

With a plain nftables ruleset, add the equivalent rules to the input chain
before its drop policy, for example:

```nft
tcp dport 8443 accept
ip saddr 10.89.1.0/24 udp dport 53 accept
ip saddr 10.89.1.0/24 tcp dport 53 accept
```

If Ascender sends job events to `ledger-parser`, it must also be able to reach
the ingest port. Do not publish the ingest port outside the Ascender network:
it is an authenticated but still write-capable endpoint.

The database port is not published, so it needs no firewall rule.

## Manage the stack

Run these as the Ledger account:

```bash
systemctl --user status ledger-web.service ledger-parser.service ledger-db.service
systemctl --user restart ledger-web.service
journalctl --user -u ledger-web.service -f
```

The `.build` units run automatically when a container service starts, and
Podman's layer cache makes an unchanged rebuild quick. Restart the container
after changing a Dockerfile or the image contents.

To change a credential, update its file in `secrets/` on the controller and
re-run the playbook; it replaces the Podman secret and restarts the services.
Changing `admin_password.txt` also resets the admin password the next time the
database container starts.

## Upgrading from the `quadlet/` installer

Earlier versions installed with `quadlet/install.sh`, which linked the
checkout's `quadlet/` directory to
`~/.config/containers/systemd/ascender-ledger`. The playbook replaces that link
with its rendered units and keeps the existing Podman volumes. Port options map
to `ledger_http_port`, `ledger_https_port`, `ledger_ingest_port`, and
`ledger_http_bind`; note that `ledger_http_bind` now defaults to `127.0.0.1`.

To adopt the existing checkout in place, run the playbook locally as the
account that owns it, which uses the checkout's `secrets/` files:

```bash
ansible-playbook -i 'ledger,' -c local ansible/install.yml
```

If those files still have the published values, either rotate them before
any data depends on them, or set `ledger_allow_default_secrets=true`;
`firstkey` and `secondkey` must not change on a deployment with stored data.

## Migrating from a rootful install

Older versions could install Ledger as root under
`/etc/containers/systemd/ascender-ledger`. Rootful installs are not supported,
and the playbook refuses to run while that path exists. To move the stack to
the Ledger account:

1. Stop the rootful stack and export its database volume:

   ```bash
   sudo systemctl stop ledger-web.service ledger-parser.service ledger-db.service
   sudo podman volume export ledger-db-data |
     sudo -H -u ledger sh -c 'umask 077; cat > ~/ledger-db-data.tar'
   ```

2. Copy the old checkout's `secrets/` files into the controller's `secrets/`
   directory. `firstkey` and `secondkey` must stay the same: they key the stored
   password hashes and encrypted settings. Set
   `ledger_allow_default_secrets=true` if they are the published values.

3. Remove the rootful units:

   ```bash
   sudo rm /etc/containers/systemd/ascender-ledger
   sudo systemctl daemon-reload
   ```

4. Deploy without starting, import the data as the Ledger account, then start
   the stack:

   ```bash
   ansible-playbook -i ansible/inventory ansible/install.yml -e ledger_start=false
   # as the Ledger account on the target:
   podman volume create ledger-db-data
   podman volume import ledger-db-data ~/ledger-db-data.tar
   rm ~/ledger-db-data.tar
   # back on the controller:
   ansible-playbook -i ansible/inventory ansible/install.yml
   ```

The rootful host ports were 80 and 443 by default; the stack now publishes
8080 and 8443. Update firewall rules, bookmarks and Ledger's `base_url`
(Settings -> General). Remove the root-owned volume and secrets with
`sudo podman volume rm ledger-db-data` and `sudo podman secret rm <name>` once
the new stack works.

## Migrating from Compose

The Compose deployment stores MySQL data in Docker's `mysql_data` volume; the
Quadlet units use a Podman volume named `ledger-db-data`. Moving does not copy
that data automatically. Dump the old database before switching and restore it
after the new stack starts, or copy the old volume's contents into the new
volume before starting the database. Compose and Quadlet use the same container
names, so run one or the other, not both at once.

## Remove

As the Ledger account:

```bash
systemctl --user stop ledger-web.service ledger-parser.service ledger-db.service
rm -r ~/.config/containers/systemd/ascender-ledger
systemctl --user daemon-reload
```

The `ledger-db-data` volume and the Podman secrets are left in place. Remove
them with `podman volume rm ledger-db-data` and `podman secret rm <name>` only
when the data is no longer needed.
