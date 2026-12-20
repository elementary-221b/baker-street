---

layout: post
title: "Get Your Incognito Back"
date: 2026-12-19 19:19:00 -0500
description: Deploy a private, self-hosted SearXNG metasearch engine with Valkey on an Oracle Cloud ARM64 Ubuntu instance via Docker Compose, tuned for cybersecurity, OSINT, and developer workflows.
img: 221b_searxng.png # Add your post header image in assets/img/ (optional)
tags: [Cybersecurity, OSINT, Docker, ARM64, Privacy, SearXNG, Self-Hosting]
---

In modern digital reconnaissance—whether you are an entry-level analyst studying for **CompTIA Security+ (SY0-701)** or a seasoned threat hunter tracking indicators of compromise (IoCs)—your search engine is often your biggest Operational Security (**OPSEC**) liability. Every query sent to a commercial search engine leaks your IP address, browser fingerprint, session cookies, and investigative intent.

To borrow a phrase from 221B Baker Street, we need a way to gather intelligence from the London fog without leaving footprints in the mud. Enter **SearXNG**: a free, open-source metasearch engine that queries 70+ upstream search engines in parallel, strips tracking headers, removes telemetry, and hands you clean, aggregated results.

In this guide, we will deploy **SearXNG** using the modern **Docker Compose + Valkey** stack on an **Oracle Cloud Infrastructure (OCI) Ampere ARM64 (`aarch64`)** Ubuntu instance, harden the configuration using industry-standard cybersecurity principles (**Zero Trust**, **Defense in Depth**, and **Least Privilege**), tune `settings.yml` for cybersecurity/GitHub/coding workflows, and wire it into your desktop and mobile browsers so it seamlessly activates in Incognito/Private mode.

---

## 1. The Threat Model & Architecture (CompTIA Security+ Context)

Before firing up the terminal, let's align our architecture with core **CompTIA** security concepts:

* **Attack Surface Reduction & Network Segmentation:** Instead of exposing SearXNG directly to the internet on port `8080`, we bind the container strictly to `127.0.0.1` (localhost) inside a dedicated Docker bridge network. Only an encrypted reverse proxy (like **Caddy** or **Nginx**) or a zero-trust tunnel (**WireGuard/Tailscale/Cloudflare Access**) exposes it on ports `443`.
* **Availability & DoS Mitigation (CIA Triad):** Public or semi-public search instances are magnets for scrapers. We pair SearXNG with **Valkey** (the open-source Redis fork) to enforce per-IP rate limiting (`limiter: true`).
* **Data in Transit & Privacy Boundaries:** Enabling `image_proxy: true` ensures that thumbnails and favicons are fetched by your OCI server rather than your client device, preventing third-party servers from logging your home IP.

---

## 2. Environment Audit & Prerequisites

Because we are running on an **OCI Always-Free Ampere ARM64 (`aarch64`)** instance running Ubuntu (24.04 LTS), verify two critical cloud constraints before deploying:

1. **OCI Security List (VCN Ingress Rules):** In the Oracle Cloud Console, ensure your Virtual Cloud Network (VCN) Subnet Security List allows inbound TCP traffic on ports `80` and `443` (if using a reverse proxy with Let's Encrypt), or *no* public web ports at all if accessing strictly via **Tailscale/WireGuard**.
2. **Host Firewall (`iptables` / `ufw`):** Ubuntu images on Oracle Cloud ship with strict default `iptables` rules. Make sure your host firewall permits traffic only on your intended interface.

Update your system and install Docker, if not already present:

{% highlight bash %}
# Add Docker's official GPG key:
sudo apt update
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF

sudo apt update
{% endhighlight %}

{% highlight bash %}
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
{% endhighlight %}

---

<div style="margin: 30px 0; text-align: center;">
    <div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden; max-width: 100%; border-radius: 8px; border: 1px solid #333;">
        <iframe 
            style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;"
            src="https://www.youtube.com/embed/ifT6npY39Dw?si=EVBx0_-Xl89Bo6rQ" 
            title="ditch Google!! (build your own PRIVATE search engine))" 
            frameborder="0" 
            allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" 
            allowfullscreen>
        </iframe>
    </div>
    <div style="margin-top: 10px; font-size: 0.85em; color: #888; font-style: italic;">
        Video credit: <a href="https://www.youtube.com/@NetworkChuck" target="_blank" style="color: #007bff; text-decoration: none;">NetworkChuck Official Channel</a> | 
        Platform provided by <a href="https://networkchuck.com/" target="_blank" style="color: #007bff; text-decoration: none;">NetworkChuck.com</a>
    </div>
</div>

---

## 3. Deploying SearXNG + Valkey via Docker Compose

> **Note:** The legacy `searxng/searxng-docker` repository is archived. Modern deployments use the official `searxng/searxng` image paired with `valkey/valkey:8-alpine`. Both images natively support `linux/arm64`.

Create an isolated directory structure:

{% highlight bash %}
sudo mkdir -p /opt/searxng/core-config /opt/searxng/valkey-data
sudo chown -R $USER:$USER /opt/searxng
cd /opt/searxng
{% endhighlight %}

Generate a cryptographically strong secret key and store it in a `.env` file (`chmod 600` to enforce **Least Privilege**):

{% highlight bash %}
cat <<EOF > .env
SEARXNG_SECRET=$(openssl rand -hex 32)
SEARXNG_PORT=8080
SEARXNG_HOST=127.0.0.1
EOF
chmod 600 .env
{% endhighlight %}

Create `docker-compose.yml`:

{% highlight yaml %}
name: searxng

services:
  valkey:
    container_name: searxng-valkey
    image: docker.io/valkey/valkey:8-alpine
    command: valkey-server --save 30 1 --loglevel warning
    restart: unless-stopped
    volumes:
      - ./valkey-data:/data
    networks:
      - searxng-net
    cap_drop:
      - ALL
    cap_add:
      - SETGID
      - SETUID
      - DAC_OVERRIDE

  core:
    container_name: searxng-core
    image: docker.io/searxng/searxng:latest
    restart: unless-stopped
    depends_on:
      - valkey
    ports:
      # Bound strictly to localhost for reverse proxy or VPN access
      - "${SEARXNG_HOST}:${SEARXNG_PORT}:8080"
    env_file:
      - .env
    volumes:
      - ./core-config:/etc/searxng:rw
    networks:
      - searxng-net
    cap_drop:
      - ALL
    cap_add:
      - CHOWN
      - SETGID
      - SETUID
    logging:
      driver: "json-file"
      options:
        max-size: "1m"
        max-file: "1"

networks:
  searxng-net:
    driver: bridge
{% endhighlight %}

---

## 4. Tuning `settings.yml` for Cybersecurity, GitHub/Gitea, Coding & Apps

In modern SearXNG, using `use_default_settings: true` keeps your configuration clean, maintainable, and resilient across container updates—you only declare the overrides you need.

Create `/opt/searxng/core-config/settings.yml`:

{% highlight yaml %}
use_default_settings: true

general:
  debug: false
  instance_name: "Baker Street MetaSearch"
  privacypolicy_url: false
  donation_url: false
  contact_url: false

search:
  safe_search: 0
  autocomplete: "duckduckgo"
  default_lang: "en"
  # Enable JSON/RSS formats if integrating with local AI agents or CLI scripts
  formats:
    - html
    - json

server:
  secret_key: "REPLACE_WITH_OPENSSL_RAND_HEX_32"
  limiter: true                   # Enables Valkey-backed bot/rate limiting
  public_instance: false          # Keeps instance private
  image_proxy: true               # Proxies images through OCI to hide client IP
  method: "POST"                  # Keeps search queries out of URL logs

valkey:
  url: valkey://valkey:6379/0

ui:
  static_use_hash: true
  default_theme: simple
  query_in_title: false
  infinite_scroll: false
  center_alignment: true
  theme_args:
    simple_style: dark

# Custom Engine Tweaks: Cybersecurity, GitHub/Gitea, Coding, Packages & Apps
engines:
  # --- Code & Repositories (GitHub / Gitea / GitLab) ---
  - name: github
    disabled: false
  - name: gitlab
    disabled: false
  - name: gitea
    disabled: false
    # Optional: Point to a self-hosted Gitea instance by setting base_url
    # base_url: https://git.yourdomain.com
  - name: codeberg
    disabled: false

  # --- Coding & Documentation ---
  - name: stackoverflow
    disabled: false
  - name: mdn
    disabled: false
  - name: arch linux wiki
    disabled: false
  - name: docker hub
    disabled: false
  - name: pypi
    disabled: false
  - name: crates.io
    disabled: false

  # --- Cybersecurity, Threat Intel & OSINT ---
  - name: brave
    disabled: false
  - name: mojeek
    disabled: false
  - name: marginalia
    disabled: false
  - name: yandex
    disabled: false # Valuable for reverse image & OSINT correlation

  # --- Privacy & De-Googled General Search ---
  - name: duckduckgo
    disabled: false
  - name: startpage
    disabled: false
  - name: qwant
    disabled: false

# Modern Plugins Configuration (enabled_plugins is deprecated)
plugins:
  searx.plugins.calculator.SXNGPlugin:
    active: true
  searx.plugins.unit_converter.SXNGPlugin:
    active: true
  searx.plugins.hash_plugin.SXNGPlugin:
    active: true # Instant MD5/SHA256 hashing right from the search bar
  searx.plugins.tracker_url_remover.SXNGPlugin:
    active: true # Strips utm_* and tracking parameters automatically
  searx.plugins.tor_check.SXNGPlugin:
    active: false
  searx.plugins.self_info.SXNGPlugin:
    active: false
{% endhighlight %}

> **Watson's Pro-Tip (`plugins:`):** Notice the old `enabled_plugins:` block is deprecated in current SearXNG releases. All built-in plugins now live under `plugins:` using their fully qualified Python class path. Turning on `hash_plugin` and `tracker_url_remover` is a must-have quality-of-life upgrade for incident responders.

Launch the stack and verify Valkey connectivity:

{% highlight bash %}
cd /opt/searxng
docker compose up -d
docker compose ps
docker compose logs --tail=30 core valkey
curl -fsS http://127.0.0.1:8080/healthz
{% endhighlight %}

> **Note** I needed to create a limiter file to stop errors:

{% highlight bash %}
sudo touch /etc/searXNG/limiter.toml
sudo docker restart searxng
{% endhighlight %}

---

## 5. Securing Access with Caddy (TLS 1.3 Reverse Proxy)

Never expose plaintext HTTP to the open web. If you have a domain pointed at your OCI instance (e.g., `search.yourdomain.com`), drop a block into `/etc/caddy/Caddyfile` to get automatic Let's Encrypt TLS 1.3:

{% highlight text %}
search.yourdomain.com {
    encode zstd gzip
    reverse_proxy 127.0.0.1:8080
}
{% endhighlight %}

Reload Caddy (`sudo systemctl reload caddy`). For **Zero Trust** perfection, put your instance behind **Cloudflare Access** or only listen on your **Tailscale/WireGuard** interface so unauthorized scouts can't even see the login page.

---

## 6. Browser Integration: Normal Mode vs. Incognito/Private Mode

The secret to adopting SearXNG without disrupting your daily muscle memory is using **SearXNG as your Incognito/Private default** while keeping your usual engine (or a quick bang shortcut like `@sx`) in standard tabs.

### Desktop Browsers

* **Firefox (Native Split Default — Best Experience):**
  1. Open your SearXNG URL (`https://search.yourdomain.com`).
  2. Right-click the address bar and select **Add "Baker Street MetaSearch"** (or click the `+` icon in the address bar).
  3. Go to **Settings -> Search -> Default Search Engine**.
  4. Keep your normal engine for regular windows, then check **Use this search engine in Private Windows** and select **SearXNG** from the dropdown.

* **Chrome / Brave / Edge (Keyword Shortcut + Custom Engine):**
  1. Navigate to **Settings -> Search engine -> Manage search engines and site search**.
  2. Under **Site search**, click **Add**:
     * **Search engine:** `SearXNG`
     * **Shortcut:** `@sx`
     * **URL with `%s` in place of query:** `https://search.yourdomain.com/search?q=%s`
  3. Typing `@sx CVE-2026-` in any tab queries your private instance directly. Chromium does not natively support a separate default strictly for Incognito without an extension, so Firefox or Brave is preferable if you want automatic private-window switching.

### Mobile Browsers

* **Firefox for Android / iOS:**
  1. Open **Settings -> Search -> Default search engine -> Add search engine**.
  2. Enter Name: `SearXNG`, and Search String URL: `https://search.yourdomain.com/search?q=%s`.
  3. Set it as your default in Private browsing or switch from the search bar icon inside any tab.

* **Chrome on Android:**
  1. Visit `https://search.yourdomain.com` and run one search query.
  2. Chrome discovers it via OpenSearch; go to **Settings -> Search engine** and select it under **Recently visited**.

---

## 7. Maintenance

Keeping your container patched is critical for **Vulnerability Management**:

{% highlight bash %}
cd /opt/searxng
docker compose down
docker compose pull
docker compose up -d
{% endhighlight %}

To quote the great detective one last time: *"Data! Data! Data! I can't make bricks without clay."* With your own ARM64-powered SearXNG instance running behind Valkey and TLS, you now have all the clay you need—without handing your blueprints over to third-party trackers.
