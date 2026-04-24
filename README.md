# Traefik local development setup

## Requirements

- Docker installed
- WSL2

---

## Step 1 - Install mkcert in WSL

### Check your WSL architecture

```bash
uname -m
# Expected output: x86_64
```

### Download and install

```bash
# For x86_64 (most common)
curl -Lo /tmp/mkcert https://github.com/FiloSottile/mkcert/releases/download/v1.4.4/mkcert-v1.4.4-linux-amd64

# For aarch64 (ARM)
# curl -Lo /tmp/mkcert https://github.com/FiloSottile/mkcert/releases/download/v1.4.4/mkcert-v1.4.4-linux-arm64

# Install
chmod +x /tmp/mkcert
sudo mv /tmp/mkcert /usr/local/bin/mkcert

# Confirm
mkcert --version
```

---

## Step 2 - Clone the repository

```bash
git clone https://github.com/tomaslieffering/traefik-local.git traefik
cd traefik
```

---

## Step 3 - Generate certificates

### Check where your CA lives

```bash
mkcert -CAROOT
# May return: /mnt/c/Users/<yourname>/AppData/Local/mkcert
```

### Install the CA

```bash
mkcert -install
```

### Generate per-client certs

```bash
cd ~/traefik/certs

# local - covers traefik.local and any other *.local dev domains
mkdir -p local
mkcert "*.local" localhost 127.0.0.1
mv _wildcard.local.pem     local/local.crt
mv _wildcard.local-key.pem local/local.key

# <your-site>
mkdir -p <your-site>
mkcert "*.<your-site>.local" "*.<subdomain>.<your-site>.local"
mv _wildcard.<your-site>.local+1.pem     <your-site>./<your-site>.crt
mv _wildcard.<your-site>.local+1-key.pem <your-site>./<your-site>.key

```

> **Wildcard depth:** Each subdomain level needs its own wildcard entry:
>
> | Domain | Cert entry needed |
> |---|---|
> | `<your-site>.local` | `*.local` |
> | `<subdomain>.<your-site>.local` | `*.<your-site>.local` |
> | `<subdomain>.<subdomain>.<your-site>.local` | `*.<subdomain>.<your-site>.local` |

### dynamic.yml

List each cert in `~/traefik/dynamic.yml`:

```yaml
tls:
  certificates:
    - certFile: /certs/local/local.crt
      keyFile:  /certs/local/local.key
    - certFile: /certs/<your-site>/<your-site>.crt
      keyFile:  /certs/<your-site>/<your-site>.key
      ...
  stores:
    default:
      defaultCertificate:
        certFile: /certs/local/local.crt
        keyFile:  /certs/local/local.key
```

---

## Step 4 - Trust the CA on Windows (Firefox)

**Option A - Import manually:**

1. Open `about:preferences`
2. Search for "*authorities*"
3. Select "*Manage certificates*" → "*Import*"
4. Navigate to `C:\Users\<yourname>\AppData\Local\mkcert\rootCA.pem`
5. Check **Trust this CA to identify websites** → OK
6. Restart Firefox

**Option B - Use Windows cert store:**

1. Open `about:config`
2. Search for `security.enterprise_roots.enabled`
3. Set to `true`
4. Restart Firefox

---

## Step 5 - Windows hosts file

Add an entry for every `.local` domain you want to use. Open `C:\Windows\System32\drivers\etc\hosts` as administrator:

```
127.0.0.1  traefik.local
127.0.0.1  <your-site>.local <subdomain>.<your-site>.local
```

---

## Step 6 - Start Traefik

- Make sure the certs from Step 3 are in place:

  ```bash
  ls ~/traefik/certs/
  # local/  <your-site>/
  ```

- Make sure no other webservers are running on port 80 or 443

- Bring up Traefik:

  ```bash
  docker compose up -d
  docker compose logs -f
  ```

- Visit the Traefik dashboard at `https://traefik.local` - with the mkcert CA trusted you should get a valid padlock instead of a self-signed warning

---

## Step 7 - Proxy services through Traefik

Add the following labels to any compose project to route it through Traefik:

```yaml
labels:
  - "traefik.enable=true"
  - "traefik.http.routers.<SERVICE_NAME>.rule=Host(`<SERVICE_URL>`)"
  - "traefik.http.routers.<SERVICE_NAME>.entrypoints=websecure"
  - "traefik.http.routers.<SERVICE_NAME>.tls=true"
  - "traefik.http.services.<SERVICE_NAME>.loadbalancer.server.port=<SERVICE_PORT>"
  - "traefik.docker.network=traefik"
```

Replace `<SERVICE_NAME>`, `<SERVICE_URL>`, and `<SERVICE_PORT>` with their respective values. For example:

```yaml
labels:
  - "traefik.enable=true"
  - "traefik.http.routers.<your-site>.rule=Host(`<subdomain>.<your-site>.local`)"
  - "traefik.http.routers.<your-site>.entrypoints=websecure"
  - "traefik.http.routers.<your-site>.tls=true"
  - "traefik.http.services.<your-site>.loadbalancer.server.port=3000"
  - "traefik.docker.network=traefik"
```

Traefik picks up new containers automatically - no restart needed.

---

## Step 8 - Adding a new site

```bash
# 1. Generate cert
cd ~/traefik/certs
mkdir <new-site>
mkcert "*.<new-site>.local"
mv _wildcard.<new-site>.local.pem     <new-site>/<new-site>.crt
mv _wildcard.<new-site>.local-key.pem <new-site>/<new-site>.key

# 2. Append to dynamic.yml - Traefik picks it up instantly, no restart needed
cat >> ~/traefik/dynamic.yml << 'EOF'
    - certFile: /certs/<new-site>/<new-site>.crt
      keyFile:  /certs/<new-site>/<new-site>.key
EOF
```

Also add the new domain to the Windows hosts file.