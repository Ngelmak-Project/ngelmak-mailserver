# Self‑Hosted Mail Server with Docker Mailserver + Cloudflare  
A complete, production‑oriented setup for running a self‑hosted mail server using **Docker Mailserver**, **Cloudflare DNS**, **Cloudflare Origin Certificates**, and proper email authentication (SPF, DKIM, DMARC, PTR).  
This guide documents the full process from DNS to deliverability, including common pitfalls and validation steps.

---

## ✨ Overview

This configuration provides:

- SMTP submission for applications (port 587)  
- SMTP reception from external servers (port 25)  
- IMAP/IMAPS access (143/993)  
- DKIM signing  
- SPF, DKIM, DMARC authentication  
- Cloudflare DNS management  
- Cloudflare Origin Certificates for TLS  
- PTR (reverse DNS) alignment  
- Anti‑spam and anti‑virus filtering  
- Verified deliverability through MXToolbox and Gmail  

The setup is suitable for transactional email, personal hosting, and controlled inbound/outbound traffic.

---

## 📦 Requirements

- A domain managed by Cloudflare  
- A server with Docker + Docker Compose  
- A public static IP address  
- Ability to configure PTR (reverse DNS) with the ISP  
- Open ports: **25**, **587**, **143**, **993**, **110**, **995**  
- Cloudflare DNS set to **DNS‑only** (no proxy) for mail records  
- Cloudflare Tunnel may be used for the main domain, but **mail subdomain must not be proxied**  
- Basic familiarity with SSH and Docker  

---

## 🌐 DNS Configuration (Cloudflare)

All mail‑related DNS records must be **DNS‑only** (grey cloud).  
Cloudflare proxying (orange cloud) breaks SMTP.

### Required records

| Type | Name | Value | Notes |
|------|------|--------|-------|
| A | `mail` | `<server-public-ip>` | Must not be proxied |
| MX | `@` | `mail.<domain>` | Priority 10 |
| TXT | `@` | `v=spf1 ip4:<server-ip> mx -all` | SPF |
| TXT | `mail._domainkey` | DKIM public key | Added after DKIM generation |
| TXT | `_dmarc` | `v=DMARC1; p=none; rua=mailto:postmaster@<domain>` | DMARC |

### Reverse DNS (PTR)

PTR must be configured at the ISP level:

```
<server-ip> → mail.<domain>
```

This must match the A record for proper authentication.  
Gmail rejects mail without PTR.

---

## 🔐 Cloudflare Origin Certificate

Cloudflare Origin Certificates provide TLS for the admin.

### Steps

1. Cloudflare Dashboard → **SSL/TLS** → **Origin Server**  
2. Create certificate for:
  - `mail.<domain>`
  - `<domain>`
3. Save:
  - Origin Certificate → `origin_certificate.pem`
  - Private Key → `private_key.pem`

### Upload to server

```bash
mkdir -p ./data/config/ssl
```

Place both files in:

```
./data/config/ssl/
```

Set permissions:

```bash
chmod 600 ./data/config/ssl/*
```

---

## 🐳 docker‑compose Configuration

Example `docker-compose.yml`:

```yaml
version: '3.8'

services:
  admin:
    image: ghcr.io/docker-admin/docker-admin:latest
    container_name: admin
    hostname: mail.<domain>
    domainname: <domain>
    ports:
      - "25:25"
      - "143:143"
      - "587:587"
      - "993:993"
      - "110:110"
      - "995:995"
    environment:
      OVERRIDE_HOSTNAME: mail.<domain>
      DMS_DEBUG: 0
      ONE_DIR: 1
      ENABLE_SPAMASSASSIN: 1
      ENABLE_CLAMAV: 1
      ENABLE_FAIL2BAN: 1
      ENABLE_POSTGREY: 1
      POSTMASTER_ADDRESS: postmaster@<domain>
      SSL_TYPE: manual
      SSL_CERT_PATH: /tmp/docker-admin/ssl/origin_certificate.pem
      SSL_KEY_PATH: /tmp/docker-admin/ssl/private_key.pem
    volumes:
      - ./data/mail-data/:/var/mail/
      - ./data/mail-state/:/var/mail-state/
      - ./data/config/:/tmp/docker-admin/
    restart: always
    networks:
      - admin-network

networks:
  admin-network:
    driver: bridge
```

Start the service:

```bash
docker compose up -d
```

---

## 👤 Account Management

Create email accounts and aliases

docker‑mailserver uses the `setup` utility.

```bash
setup email add info@<domain> '<password>'
setup alias add admin@<domain> external-account@gmail.com
setup alias add info@<domain> external-account@gmail.com
setup email list
setup alias list
```

Aliases make sure that any email that comes to these accounts is forwarded to a third-party email address (external-account@gmail.com), where they are retrieved (eg: via third-party web or mobile app), instead of connecting directly to docker-mailserer with POP3 / IMAP.

---

## ✍️ DKIM Generation

Generate DKIM keys:

```bash
setup config dkim
```

The public key appears in:

```
./data/config/opendkim/keys/<domain>/mail.txt
```

### Important formatting rules

- Remove parentheses  
- Remove line breaks  
- Remove quotes  
- Produce a **single‑line** TXT value  

Example:

```
v=DKIM1; h=sha256; k=rsa; p=MIIBIjANBgkqh...rest_of_key
```

Add to Cloudflare:

- Name: `mail._domainkey`
- Value: the single‑line DKIM record

---

## 🧪 Testing & Diagnostics

### SMTP connectivity

```bash
nc -vz mail.<domain> 25
nc -vz mail.<domain> 587
```

### DNS checks

```bash
dig MX <domain>
dig TXT <domain>
dig mail._domainkey.<domain> TXT
```

### docker‑mailserver debug

```bash
setup debug
```

### Logs

```bash
docker compose logs -f admin
```

### External tools

- [MXToolbox](https://mxtoolbox.com/SuperTool.aspx) SMTP Test and Blacklist Check  
- Gmail “Show Original” for SPF/DKIM/DMARC results  
- Mail‑tester.com for spam score  

---

## 📬 Deliverability Expectations

A new domain + new IP + self‑hosted admin will **initially land in spam**.  
This is expected and normal.

### Reputation improves with:

- Consistent authentication (SPF/DKIM/DMARC/PTR)  
- Low‑volume, legitimate sending  
- Replies from recipients  
- Avoiding large attachments  
- Avoiding identical bulk messages  
- Avoiding URL shorteners  
- Warm‑up period (5–14 days)  

### Gmail behavior

Gmail may show:

```
SPF: PASS
DKIM: PASS
DMARC: PASS
```

and still place the message in spam until reputation improves.

---

## 🛠️ Common Issues & Solutions

### Email delivered to spam

- New domain or new IP  
- Missing PTR  
- Large attachments  
- Low reputation  
- Lack of sending history  

### SMTP connection fails

- Port 25 blocked by ISP  
- Firewall rules missing  
- Cloudflare proxy enabled  

### Cloudflare Tunnel conflicts

Cloudflare Tunnel cannot proxy SMTP.  
The mail subdomain must use a **direct A record**.

---

## 📑 Example: Expected MXToolbox Results

A correctly configured server should show:

- ✔ Reverse DNS matches SMTP banner  
- ✔ TLS supported  
- ✔ Not an open relay  
- ✔ SPF record valid  
- ✔ DKIM record valid  
- ✔ DMARC record valid  
- ⚠ DMARC policy not strict (expected during setup)  

---

## ✅ Summary

This setup provides a fully functional mail system with:

- docker‑mailserver for SMTP/IMAP  
- Cloudflare DNS for SPF/DKIM/DMARC  
- Cloudflare Origin Certificates for TLS  
- PTR alignment for deliverability  
- Application SMTP submission on port 587  
- Anti‑spam and anti‑virus filtering  
- Verified deliverability through MXToolbox and Gmail  

The configuration is suitable for transactional email, personal hosting, and controlled inbound/outbound traffic.