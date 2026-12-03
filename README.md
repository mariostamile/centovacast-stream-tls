# Centova Cast stream TLS

Deploy and renew HTTPS certificates for Centova Cast v3 stations using native TLS. Station hostnames, ports, and mount paths stay the same.

## Requirements

- The Centova Cast control panel and the SHOUTcast and Icecast instances managed by these scripts must run on the same Linux server. The scripts write local certificate files and use Centova's local commands to reload or restart stations.
- Root access on the Centova host, Bash 4.2+, OpenSSL, curl, GNU coreutils, util-linux, and POSIX ACL tools.
- Centova Cast v3 with `ccmanage`, `sumanage`, and `lego`. Renewal uses the `lego` v3.4 command syntax.
- One DNS hostname shared by the stations, native TLS enabled, and station certificate paths pointing to the files below.
- A CA bundle that validates both certificate chains and public HTTP access to the configured ACME challenge webroot.

The deployment approach was tested with Centova Cast 3.3.5, SHOUTcast 2, and Icecast 2.4.4. The Icecast pilot worked with RSA. Both pilots needed a restart to load the replacement certificate.

## Reuse the control panel certificate

If your Centova Cast control panel already uses a Let's Encrypt certificate, that certificate can also secure native HTTPS streams when it covers the hostname in their tune-in URLs and the streaming server supports its key type. Configure the streaming server to load the certificate chain and matching private key, then reload or restart it to pick up the change. [Centova Cast native TLS setup](https://centova.com/en/faq/cast3/information/prevent_mixed_content_and_insecure_warnings)

The scripts use Centova's existing certificate for SHOUTcast and a separate RSA certificate for Icecast. That reflects the tested setup, where SHOUTcast worked with the panel's EC certificate and the Icecast installation needed RSA.

## Install

```sh
install -m 0700 deploy-stream-tls renew-and-deploy-stream-tls /usr/local/sbin/
install -m 0600 stations.example.conf /etc/centovacast-stream-tls.conf
```

Run these commands as root. Edit the installed config with your hostname, ACME email, and station usernames and HTTPS tune-in URLs. The config is executable Bash and must be a root-owned regular file with mode `0600`. Use empty arrays for unused server types. Check the active station configs before deploying to confirm that they refer to these existing files.

| Server | Certificate source | Files under Centova's `etc/ssl` |
| --- | --- | --- |
| SHOUTcast | Existing Centova control panel certificate in `certificates/` | `HOST.crt` (full chain) and `HOST.key` |
| Icecast | Separate RSA ACME output | `HOST.icecast.pem` (full chain and private key) |

## Configure the streaming servers

Enable native TLS for the stations in Centova Cast. Use the following examples to check each station's active configuration. Replace `stream.example.com` with the hostname in your installed configuration and use your Centova installation path. [Centova Cast native TLS setup](https://centova.com/en/faq/cast3/information/prevent_mixed_content_and_insecure_warnings)

### SHOUTcast

Set two paths in the SHOUTcast configuration. The `.crt` file contains the server certificate and its intermediate chain, and the `.key` file contains the matching private key.

```ini
sslcertificatefile=/usr/local/centovacast/etc/ssl/stream.example.com.crt
sslcertificatekeyfile=/usr/local/centovacast/etc/ssl/stream.example.com.key
```

### Icecast

In the Icecast configuration's existing `<paths>` section, set the certificate path to the combined PEM. It contains the RSA certificate chain followed by its private key. The Icecast 2.4.4 configuration used here has the following entry:

```xml
<ssl-certificate>/usr/local/centovacast/etc/ssl/stream.example.com.icecast.pem</ssl-certificate>
```

#### Enable HTTPS on an Icecast port

For a Centova-managed station, enable **Allow native TLS** in the station's administrator settings and set **Enable native TLS** to **Yes** in the station settings. Save through Centova so the setting survives regeneration of the Icecast configuration. [Centova Cast native TLS setup](https://centova.com/en/faq/cast3/information/prevent_mixed_content_and_insecure_warnings)

In Icecast 2.4.4, TLS is enabled per listener. To convert an existing port to HTTPS, add `<ssl>1</ssl>` to that port's existing `<listen-socket>` block. To keep an HTTP listener available for existing players or source encoders, use a separate, unused port for the HTTPS listener. For example:

```xml
<listen-socket>
    <port>9100</port>
    <ssl>1</ssl>
</listen-socket>
```

The listener uses the PEM in `<ssl-certificate>` above. Allow inbound TCP traffic on the HTTPS port where required, restart the station, and confirm playback with a URL such as `https://stream.example.com:9100/live`. If you converted an existing HTTP port, update any clients using that port to connect over HTTPS. Use the resulting HTTPS tune-in URL in the runner's station list. [Icecast listener configuration](https://www.icecast.org/docs/icecast-2.4.1/config-file.html)

These paths are set once. On renewal, the scripts replace the certificate files at those same paths and have Centova reload or restart the selected stations.

## Issue the initial Icecast certificate

For the initial Icecast certificate, set the variables to match your config and read the [Let's Encrypt subscriber agreement](https://letsencrypt.org/repository/) before using `--accept-tos`.

```sh
HOST=stream.example.com
ACME_EMAIL=admin@example.com
CENTOVA=/usr/local/centovacast
ICECAST_ACME=/root/icecast-stream-acme

install -d -m 0700 "$ICECAST_ACME"
"$CENTOVA/sbin/lego" --email "$ACME_EMAIL" --accept-tos \
  --domains "$HOST" --key-type rsa2048 --path "$ICECAST_ACME" \
  --http --http.webroot "$CENTOVA/etc/ssl/acme-challenges" run
```

## Pilot deployment

```sh
deploy-stream-tls --check --shoutcast \
  --station 'radio-one=https://stream.example.com:8000/stream'
deploy-stream-tls --apply --shoutcast \
  --station 'radio-one=https://stream.example.com:8000/stream'
```

Repeat with `--icecast` and an Icecast URL. The check validates the certificate chain and key, checks the destination files, and tests TCP reachability. Applying the certificate replaces the selected server type's shared certificate files in place. The script reloads and verifies only the stations supplied with `--station`. Other stations sharing those files can pick up the certificate on their next reload or restart.

If reload leaves the old certificate in memory, use `--allow-restart` during a quiet period. A restart disconnects listeners, and a live source may need time to reconnect. A failed deployment reports the path to the previous files when a backup is available.

## Schedule renewal

Configure [Centova's unattended management](https://centova.com/doc/cast/internals/commandline_tools/management_utility/invocation). Run `/usr/local/centovacast/sbin/sumanage info YOUR_STATION_USERNAME` to verify that authentication works without a prompt.

```sh
renew-and-deploy-stream-tls --check
renew-and-deploy-stream-tls --run
```

The runner lets Centova renew the SHOUTcast certificate and renews the separate Icecast RSA certificate when it enters a 30-day renewal window. It processes stations individually and verifies the expected certificate and a stream response at each configured URL. Set `allow_restart=1` in the installed config to allow scheduled restarts.

After a successful manual run, add a root cron entry during a quiet period after Centova's renewal job. For example, save this as `/etc/cron.d/centovacast-stream-tls`:

```cron
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
0 4 * * * root /usr/local/sbin/renew-and-deploy-stream-tls --run >> /var/log/centovacast-stream-tls.log 2>&1
```

Review the log after the first scheduled run and after the first renewal. Keep live configs, ACME state, backups, and credentials on the server.
