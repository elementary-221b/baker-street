---
layout: post
title: "Sandbox in the Cloud"
date: 2026-12-12 19:30:00 -0500
description: "A step-by-step blueprint for building an Always-Free ARM64 cybersecurity sandbox on Oracle Cloud, locking down SSH with Tailscale and UFW, and streaming isolated Kali Linux, Nessus, and browser workspaces via Kasm."
img: cloud_sandbox.jpeg # Add your post header image to assets/img/
tags: [Cybersecurity, Homelab, Oracle-Cloud, Tailscale, Kasm, Zero-Trust, CompTIA]
---

> *"It is a capital mistake to theorize before one has data. Insensibly one begins to twist facts to suit theories, instead of theories to suit facts."*  
> — Sherlock Holmes, *A Scandal in Bohemia*

Every practitioner—whether studying for their **CompTIA Security+** or reverse-engineering suspicious payloads in the wild—faces the same elementary dilemma: **where do you detonate untrusted links, run noisy vulnerability scans, and test offensive tooling without compromising your primary workstation or leaking your home IP?**

Local virtual machines are wonderful until a rogue script escapes a shared clipboard or eats 16 GB of RAM while you are mid-report. Today, we are constructing an **ephemeral, zero-trust cloud laboratory** on Oracle Cloud Infrastructure (OCI) using their **Always Free Ampere ARM64** tier. We will cloak the server behind a **Tailscale** mesh network (linking seamlessly to your home **OPNsense** or **pfSense** firewall), slam the door shut on public **Port 22**, and deploy **Kasm Workspaces** to stream containerized **Chrome**, **Kali Linux**, and **Tenable Nessus** sessions straight to your browser.

Grab your magnifying glass and a fresh terminal. The game is afoot.

---

## Architectural Blueprint & CompTIA Concepts

Before touching a single cloud toggle, let's map our build to core defensive principles recognized across **CompTIA Security+ (SY0-701)** and **CySA+** frameworks:

* **Attack Surface Reduction & Implicit Deny:** Publicly exposed SSH (`TCP/22`) is the digital equivalent of leaving your front door unlocked on Whitechapel High Street. By routing management traffic exclusively over a WireGuard-based Tailscale interface (`tailscale0`) and dropping public ingress rules, our cloud instance becomes invisible to Shodan and automated credential-stuffing bots.
* **Sandboxing & Ephemeral Isolation:** Kasm Workspaces streams containerized desktops and browsers via KasmVNC. When you finish inspecting a phishing domain or running a scan, you destroy the container—wiping any persistent malware artifacts into the ether.
* **Zero Trust & Microsegmentation:** Instead of trusting a static perimeter, every connection between your laptop, your home OPNsense/pfSense subnet, and your OCI lab is mutually authenticated via cryptographic node keys.

---

## Phase I: Provisioning the Cloud Fortress

Oracle Cloud’s **Always Free** tier offers up to **4 Ampere Altra ARM64 (`aarch64`) OCPUs and 24 GB of RAM**, alongside **200 GB of total Block Volume storage**. That is more than enough horsepower to run Kasm, Kali, and Nessus simultaneously without spending a single shilling.

### 1. Create the Virtual Cloud Network (VCN)
If you do not already have a VCN in your home region:
1. Log into the **Oracle Cloud Console** (`cloud.oracle.com`).
2. Open the navigation menu (top-left hamburger icon) and go to **Networking → Virtual Cloud Networks**.
3. Click **Start VCN Wizard → Create VCN with Internet Connectivity**, and click **Start VCN Wizard**.
4. Name it `CyberLab-VCN`, accept the default CIDR blocks (`10.0.0.0/16` for the VCN, `10.0.0.0/24` for the Public Subnet), and click **Create**.

### 2. Launch the Compute Instance
1. Navigate to **Compute → Instances** and click **Create Instance**.
2. **Name:** `baker-street-lab`
3. **Image and Shape:**
   * Click **Change Image**, select **Ubuntu**, and choose **Ubuntu 24.04 LTS**.
   * Click **Change Shape**, select **Ampere**, check `VM.Standard.A1.Flex`, and drag the sliders to **4 OCPUs** and **24 GB RAM**. *(Note: Ensure the "Always Free-eligible" badge remains visible).*
4. **Primary VNIC / Networking:**
   * Select your `CyberLab-VCN` and the **Public Subnet**.
   * Ensure **Assign a public IPv4 address** is selected.
5. **Add SSH Keys:**
   * Select **Generate a key pair for me**.
   * Click **Save Private Key** (e.g., `oci-cyberlab.key`) and **Save Public Key**. Guard that private key as Watson guards his service revolver.
6. **Boot Volume (Critical Step!):**
   * Check **Specify a custom boot volume size**.
   * Increase the size from the default ~47 GB to **120 GB** (well within your 200 GB Always Free allowance). Kasm’s container images for Kali and Nessus are hefty; skipping this step will leave you out of disk space mid-install.
7. Click **Create** and wait for the instance state to turn **RUNNING**, then copy its **Public IPv4 Address**.

![oracle]({{site.baseurl}}/assets/img/oracle-cloud-image-and-shape.gif)

### 3. Verify Initial VCN Security List Rules
By default, the VCN Wizard creates a **Default Security List** on your public subnet allowing inbound `TCP/22` from `0.0.0.0/0`. We will keep this temporarily for our initial SSH handshake, and sever it completely once Tailscale is online.

---

## Phase II: First Contact & SSH Key Hygiene

Before connecting, we must enforce strict file permissions on our private SSH key. OpenSSH adheres to the **Principle of Least Privilege**: if other local users on your machine can read your private key, the SSH client will flatly refuse to use it.

### On Linux or macOS
Move your key to `~/.ssh/` and lock down its permissions to read-only for the owner (`400`):

{% highlight bash %}
mkdir -p ~/.ssh
mv ~/Downloads/oci-cyberlab.key ~/.ssh/
chmod 400 ~/.ssh/oci-cyberlab.key
{% endhighlight %}

### On Windows (PowerShell)
Strip inherited permissions and grant read access solely to your user account:

{% highlight powershell %}
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.ssh"
Move-Item "$env:USERPROFILE\Downloads\oci-cyberlab.key" "$env:USERPROFILE\.ssh\oci-cyberlab.key"
icacls "$env:USERPROFILE\.ssh\oci-cyberlab.key" /inheritance:r
icacls "$env:USERPROFILE\.ssh\oci-cyberlab.key" /grant:r "$($env:USERNAME):(R)"
{% endhighlight %}

### Connect & Patch the Base OS
SSH into your instance using the default `ubuntu` user (replace `<PUBLIC_IP>` with your instance's IP):

{% highlight bash %}
ssh -i ~/.ssh/oci-cyberlab.key ubuntu@<PUBLIC_IP>
{% endhighlight %}

Once inside, update the package index, upgrade installed packages, and verify that Ubuntu sees your full 120 GB boot volume:

{% highlight bash %}
sudo apt update && sudo apt upgrade -y
df -h /
{% endhighlight %}

*(Tip: OCI Ubuntu images automatically grow the root partition on first boot. If `df -h /` still reports ~45 GB, run `sudo growpart /dev/sda 1 && sudo resize2fs /dev/sda1` to claim the rest of your storage).*

---

## Phase III: Zero-Trust Mesh & Closing the Gates (Tailscale + UFW)

Now we establish our encrypted tunnel. Assuming you already have **Tailscale** configured on your home **OPNsense** or **pfSense** firewall (advertising your home LAN subnet, such as `192.168.1.0/24`), connecting this cloud node to your tailnet allows your cloud Kali or Nessus containers to reach authorized home lab targets without opening a single port on your home router.

### 1. Install and Authenticate Tailscale
Run Tailscale’s official installation script and bring the interface up with `--accept-routes` so the Ubuntu host learns the routes advertised by your home firewall:

{% highlight bash %}
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up --accept-routes
{% endhighlight %}

Copy the authentication URL printed in your terminal, paste it into your browser, and log into your Tailscale account.

> **Detective's Tip — Disable Key Expiry:**  
> By default, Tailscale node keys expire every 180 days. Open the [Tailscale Admin Console](https://login.tailscale.com/admin/machines), click the **`...`** menu next to `baker-street-lab`, and select **Disable key expiry** so your remote lab never locks you out. Also note the instance's **`100.x.y.z`** Tailscale IPv4 address.

### 2. Configure UFW & Sever Public Port 22
Oracle’s Ubuntu images include pre-populated `iptables` rules alongside Ubuntu’s Uncomplicated Firewall (`ufw`). Let’s configure `ufw` to allow traffic **only** over the `tailscale0` interface, test our Tailscale SSH connection, and permanently close public port 22:

{% highlight bash %}
# Set default deny incoming, allow outgoing
sudo ufw default deny incoming
sudo ufw default allow outgoing

# Allow all traffic arriving via the encrypted Tailscale interface
sudo ufw allow in on tailscale0

# Allow Tailscale direct peer-to-peer UDP traffic (optional, improves NAT traversal)
sudo ufw allow 41641/udp

# Enable UFW
sudo ufw --force enable
sudo ufw status verbose
{% endhighlight %}

**Hold your breath and verify before closing the door!** Open a **new** local terminal window and SSH into the instance using its **Tailscale IP (`100.x.y.z`)**:

{% highlight bash %}
ssh -i ~/.ssh/oci-cyberlab.key ubuntu@100.x.y.z
{% endhighlight %}

Once you are staring at a shell prompt over the `100.x.y.z` tunnel:
1. Return to the **Oracle Cloud Console → Networking → Virtual Cloud Networks → CyberLab-VCN → Security Lists → Default Security List**.
2. Select the **Ingress Rule** for `TCP Port 22` (`0.0.0.0/0`) and click **Remove**.
3. On your Ubuntu server, flush any legacy OCI public SSH `iptables` rules if present and confirm `ufw` has no public rules:

{% highlight bash %}
sudo ufw status numbered
{% endhighlight %}

Port 22 is now completely dark to the public internet. Even if an adversary scans your OCI public IP, every port drops packets into the void.

![oracle]({{site.baseurl}}/assets/img/oracle-cloud-open-port.gif)

---

## Phase IV: Deploying Kasm Workspaces

With our perimeter sealed, let’s install **Kasm**. Kasm orchestrates Docker containers and streams their graphical interfaces via WebRTC/KasmVNC directly to your browser over HTTPS.

### 1. Add a 4 GB Swap File (Recommended Best Practice)
Even with 24 GB of RAM, creating a swap file ensures smooth memory management when running heavy vulnerability scans alongside full desktop containers:

{% highlight bash %}
sudo fallocate -l 4G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
{% endhighlight %}

### 2. Download, Verify, and Install Kasm Workspaces
Kasm’s installer automatically detects our `aarch64` (ARM64) architecture and installs Docker and all required dependencies. Always verify the SHA-256 checksum before executing installation scripts—a foundational **CompTIA software integrity** habit:

{% highlight bash %}
cd /tmp
curl --fail-early \
  -fO https://kasm-static-content.s3.amazonaws.com/kasm_release_1.19.0.tar.gz \
  -fO https://kasm-static-content.s3.amazonaws.com/kasm_release_1.19.0.tar.gz.sha256sum

sha256sum --check kasm_release_1.19.0.tar.gz.sha256sum
tar -xf kasm_release_1.19.0.tar.gz
sudo bash kasm_release/install.sh
{% endhighlight %}

Accept the EULA (`y`) when prompted. The installation takes roughly 5–10 minutes. When it finishes, **copy and save the auto-generated `admin@kasm.local` password** displayed in your terminal output.

### 3. Access Kasm & Enable Your Arsenal (Browser, Kali, Nessus)
Because Kasm listens on `TCP/443` and we kept `TCP/443` closed on the OCI Security List, **only devices on your Tailscale network can reach the Kasm web portal**.

1. Open your browser and navigate to `https://100.x.y.z` (accept the initial self-signed TLS certificate warning).
2. Log in with `admin@kasm.local` and your generated password.
3. In the left sidebar, navigate to **Workspaces → Registry** (or **Workspaces → Workspaces**).
4. Locate and enable the following ARM64-compatible images:
   * **Chrome** (or **Brave**): Your disposable web isolation browser.
   * **Kali Linux** (`kasmweb/kali-rolling-desktop:1.19.0`): Full Kali Linux desktop environment ready for reconnaissance and exploitation labs.
   * **Nessus** (`kasmweb/nessus:1.19.0`): Containerized Tenable Nessus vulnerability scanner. *(Note: You will need a free Tenable Nessus Essentials activation code to register the scanner inside the container).*

*(Optional Root Access in Kali: By default, Kali launches as a standard user. If you want root privileges inside your ephemeral Kali sessions, edit the Kali workspace in Kasm Admin, scroll to **Docker Run Config Override (JSON)**, and enter `{"user": "root"}`).*

---

<div style="margin: 30px 0; text-align: center;">
    <div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden; max-width: 100%; border-radius: 8px; border: 1px solid #333;">
        <iframe 
            style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;"
            src="https://www.youtube.com/embed/U7e-mcJdZok?si=-GWZ66CxLnVTMU5h&amp;start=55" 
            title="create the ULTIMATE hacking lab in 5min!! (Docker Containers STREAMING Kali Linux to your browser)" 
            referrerpolicy="strict-origin-when-cross-origin" 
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

## Bonus Trick: "Kasm - Open in Isolation" Browser Extension

Suppose you are investigating a suspicious link from a phishing report or a threat-intelligence feed. Instead of copying and pasting the URL manually, you can right-click any link in your local browser and detonate it directly inside a disposable Kasm Chrome container.

1. **Set Your Default Workspace in Kasm:**
   * Click your profile icon in the top-right corner of Kasm Workspaces and select **Edit Profile**.
   * Set **Default Workspace Image** to **Chrome** (or **Brave**) and save.
2. **Install the Extension:**
   * Install **Kasm - Open in Isolation** from the [Chrome Web Store](https://chromewebstore.google.com/detail/kasm-open-in-isolation/pamimfbchojeflegdjgijcgnoghgfemn) or [Firefox Add-ons](https://addons.mozilla.org/en-US/firefox/addon/kasm-open-in-isolation/).
3. **Configure Extension Settings:**
   * Open the extension’s **Options / Preferences**.
   * Set **Kasm URL** to `https://100.x.y.z` (your Tailscale IP).
   * Set **Open Method** to `Use Go`.
   * **Pro-Tip — Automatic Indicator Refanging:** Under **Replace Text**, add rules to automatically convert defanged IOCs (`hxxp` → `http` and `/\[\.\]/g` → `.`). Now you can highlight a defanged malicious URL in a threat report, right-click, and select **Open Selection in Kasm** without ever touching it on your host machine!

---

## Case Closed (For Now)

You now possess an isolated, zero-trust cybersecurity laboratory running on Always Free cloud hardware, tethered invisibly to your home network via Tailscale and armed with disposable browsers, Kali Linux, and Nessus. 

In upcoming dispatches from Baker Street, we will put this sandbox to work—running authenticated Nessus scans across our Tailscale subnet and dissecting live web payloads in complete isolation. Until then, keep your logs clean and your attack surface smaller than a London fog.
