# SMTP Mail Server Documentation

Production mail server setup using Postfix, Dovecot, and Amazon SES for outbound relay.

## Table of Contents

- [Overview](#overview)
- [System Information](#system-information)
- [Architecture](#architecture)
- [Network Configuration](#network-configuration)
- [Component Configuration](#component-configuration)
	- [Postfix MTA](#postfix-mta)
	- [Dovecot IMAP/POP3](#dovecot-imappop3)
	- [Amazon SES Integration](#amazon-ses-integration)
- [TLS/SSL Certificates](#tlsssl-certificates)
- [DNS Configuration](#dns-configuration)
- [Security](#security)
- [Firewall Configuration](#firewall-configuration)
- [Operational Procedures](#operational-procedures)
- [Troubleshooting](#troubleshooting)
- [File Inventory](#file-inventory)
- [Monitoring and Maintenance](#monitoring-and-maintenance)

---

## Overview

This repository documents a production SMTP mail server configuration running on AWS EC2. The system provides:

- **Outbound Email Relay**: All external email is relayed through Amazon SES (Simple Email Service)
- **Local Mail Delivery**: Postfix delivers to per-user Maildir directories
- **IMAP/POP3 Access**: Dovecot provides secure mailbox access with TLS encryption
- **SMTP Submission**: Authenticated users can send email via ports 587 and 465
- **System Integration**: Uses system user accounts (PAM/passwd) for authentication

### Key Features

- TLS encryption enforced for all connections
- Let's Encrypt SSL/TLS certificates with automatic renewal
- AWS SES integration for reliable outbound delivery
- Maildir format for efficient mail storage
- System user authentication via Dovecot SASL
- Comprehensive mail hygiene and anti-spam measures

---

## System Information

### Host Environment

- **Platform**: Amazon EC2 (AWS)
- **Operating System**: Ubuntu 24.04.3 LTS (Noble Numbat)
- **Architecture**: ARM64 (aarch64)
- **Kernel**: Linux 6.14.0-1014-aws
- **Region**: us-east-2 (Ohio)

### Software Versions

| Component | Version | Status |
|-----------|---------|--------|
| Postfix | 3.8.6 | Active (exited) - Normal on Ubuntu |
| Dovecot | 2.3.21 (47349e2482) | Active (running) |
| Certbot | 2.9.0-1 | Enabled (auto-renew) |
| Python | 3.12.3 | - |
| OpenSSL | 3.0.13 | - |

### Domain Configuration

- **Primary Domain**: euem.net
- **Mail Hostname**: mail.euem.net
- **Mail Origin**: euem.net

---

## Architecture

### Mail Flow Diagram

```
                    OUTBOUND MAIL FLOW
┌─────────────────────────────────────────────────────────────┐
│                                                               │
│  Mail Client (Thunderbird, etc.)                             │
│      │                                                        │
│      │ SMTP AUTH (587 STARTTLS or 465 TLS)                   │
│      ▼                                                        │
│  ┌──────────────────┐                                        │
│  │  Postfix MTA     │                                        │
│  │  (mail.euem.net) │                                        │
│  └────────┬─────────┘                                        │
│           │                                                   │
│           │ Relay with SASL AUTH                             │
│           ▼                                                   │
│  ┌──────────────────────────────────────┐                    │
│  │  Amazon SES SMTP Endpoint            │                    │
│  │  email-smtp.us-east-2.amazonaws.com  │                    │
│  │  Port 587 (STARTTLS)                 │                    │
│  └────────┬─────────────────────────────┘                    │
│           │                                                   │
│           ▼                                                   │
│     Internet Mail Servers                                    │
│                                                               │
└─────────────────────────────────────────────────────────────┘

                    INBOUND MAIL FLOW
┌─────────────────────────────────────────────────────────────┐
│                                                               │
│  Local Mail / System Messages                                │
│           │                                                   │
│           │ Port 25                                           │
│           ▼                                                   │
│  ┌──────────────────┐                                        │
│  │  Postfix MTA     │                                        │
│  │  Local Delivery  │                                        │
│  └────────┬─────────┘                                        │
│           │                                                   │
│           │ Maildir Format                                   │
│           ▼                                                   │
│  ┌──────────────────┐                                        │
│  │  ~/Maildir/      │                                        │
│  │  (User Mailbox)  │                                        │
│  └────────┬─────────┘                                        │
│           │                                                   │
│           │ IMAP/POP3 (993/995 TLS)                          │
│           ▼                                                   │
│  ┌──────────────────┐                                        │
│  │  Dovecot         │                                        │
│  │  IMAP/POP3       │                                        │
│  └────────┬─────────┘                                        │
│           │                                                   │
│           ▼                                                   │
│     Mail Client                                              │
│                                                               │
└─────────────────────────────────────────────────────────────┘

                    AUTHENTICATION FLOW
┌─────────────────────────────────────────────────────────────┐
│                                                               │
│  Postfix SMTP AUTH (submission)                              │
│           │                                                   │
│           │ SASL request via UNIX socket                     │
│           ▼                                                   │
│  ┌──────────────────────────────────────────┐                │
│  │  Dovecot SASL                            │                │
│  │  /var/spool/postfix/private/auth         │                │
│  └────────┬─────────────────────────────────┘                │
│           │                                                   │
│           │ Authenticate against                             │
│           ▼                                                   │
│  ┌──────────────────┐                                        │
│  │  PAM / /etc/passwd                                        │
│  │  (System Users)  │                                        │
│  └──────────────────┘                                        │
│                                                               │
└─────────────────────────────────────────────────────────────┘
```

### Component Responsibilities

#### Postfix MTA
- Accepts outbound mail from authenticated users on ports 587/465
- Accepts local mail on port 25
- Relays all external mail through Amazon SES
- Delivers local mail to ~/Maildir/ directories
- Uses Dovecot for SMTP AUTH

#### Dovecot
- Provides IMAP service (ports 143, 993)
- Provides POP3 service (ports 110, 995)
- Provides SASL authentication for Postfix SMTP submission
- Authenticates against system users (PAM/passwd)

#### Amazon SES
- Handles all outbound email delivery to external domains
- Provides DKIM signing
- Manages sender reputation and deliverability
- Offers detailed sending statistics and bounce handling

---

## Network Configuration

### Listening Services

| Port | Protocol | Service | Purpose |
|------|----------|---------|---------|
| 22 | TCP | SSH | Remote administration |
| 25 | TCP | Postfix | SMTP (local/inbound) |
| 80 | TCP | Nginx | HTTP (certbot challenges) |
| 143 | TCP | Dovecot | IMAP (STARTTLS) |
| 443 | TCP | Nginx | HTTPS |
| 465 | TCP | Postfix | SMTPS (TLS wrapper) |
| 587 | TCP | Postfix | Submission (STARTTLS) |
| 993 | TCP | Dovecot | IMAPS (TLS) |
| 995 | TCP | Dovecot | POP3S (TLS) |

### Network Policies

- **Interface Binding**: All mail services listen on all interfaces (`inet_interfaces = all`)
- **IP Protocol**: IPv4 only (`inet_protocols = ipv4`)
- **Trusted Networks**: Only 127.0.0.0/8 (localhost) is trusted by default
- **Relay Policy**: Only authenticated users and localhost can relay

---

## Component Configuration

### Postfix MTA

#### Main Configuration Parameters

**Identity and Domains** (`/etc/postfix/main.cf`):

```ini
myhostname = mail.euem.net
mydomain = euem.net
myorigin = $mydomain
mydestination = localhost, localhost.$mydomain, $myhostname, $mydomain
```

**Relay and Network**:

```ini
inet_interfaces = all
inet_protocols = ipv4
mynetworks = 127.0.0.0/8
relayhost = [email-smtp.us-east-2.amazonaws.com]:587
relay_domains =
```

**TLS Configuration (Server-side)**:

```ini
# For incoming SMTP connections
smtpd_use_tls = yes
smtpd_tls_security_level = encrypt
smtpd_tls_auth_only = yes
smtpd_tls_cert_file = /etc/letsencrypt/live/mail.euem.net/fullchain.pem
smtpd_tls_key_file = /etc/letsencrypt/live/mail.euem.net/privkey.pem
smtpd_tls_loglevel = 1
smtpd_tls_received_header = yes
```

**TLS Configuration (Client-side, for SES)**:

```ini
# For outbound connections to SES
smtp_use_tls = yes
smtp_tls_security_level = may
smtp_tls_CAfile = /etc/ssl/certs/ca-certificates.crt
smtp_tls_loglevel = 1
smtp_tls_policy_maps = hash:/etc/postfix/tls_policy
```

**SASL Authentication**:

```ini
# SMTP AUTH for submission (uses Dovecot)
smtpd_sasl_type = dovecot
smtpd_sasl_path = private/auth
smtpd_sasl_auth_enable = yes
smtpd_sasl_security_options = noanonymous

# SASL for outbound to SES
smtp_sasl_auth_enable = yes
smtp_sasl_password_maps = hash:/etc/postfix/sasl_passwd
smtp_sasl_security_options = noanonymous
```

**Mail Storage**:

```ini
home_mailbox = Maildir/
```

**Message Limits**:

```ini
message_size_limit = 26214400    # ~25 MB
bounce_queue_lifetime = 1d
maximal_queue_lifetime = 1d
default_process_limit = 50
recipient_delimiter = +
```

**Security Restrictions**:

```ini
smtpd_helo_required = yes
smtpd_helo_restrictions =
	permit_mynetworks,
	reject_invalid_helo_hostname,
	reject_non_fqdn_helo_hostname

smtpd_sender_restrictions =
	reject_non_fqdn_sender,
	reject_unknown_sender_domain

smtpd_recipient_restrictions =
	permit_sasl_authenticated,
	permit_mynetworks,
	reject_non_fqdn_recipient,
	reject_unknown_recipient_domain,
	reject_unauth_destination

smtpd_relay_restrictions =
	permit_sasl_authenticated,
	permit_mynetworks,
	reject_unauth_destination
```

#### Master Configuration (`/etc/postfix/master.cf`)

**SMTP (Port 25)**: Local delivery and inbound

```
smtp      inet  n       -       y       -       -       smtpd
  -o smtpd_sasl_auth_enable=no
  -o smtpd_tls_security_level=may
```

**Submission (Port 587)**: Authenticated submission with STARTTLS

```
submission inet n       -       y       -       -       smtpd
  -o syslog_name=postfix/submission
  -o smtpd_tls_security_level=encrypt
  -o smtpd_sasl_auth_enable=yes
  -o smtpd_sasl_type=dovecot
  -o smtpd_sasl_path=private/auth
  -o smtpd_client_restrictions=permit_sasl_authenticated,reject
  -o smtpd_relay_restrictions=permit_sasl_authenticated,defer_unauth_destination
```

**SMTPS (Port 465)**: Authenticated submission with TLS wrapper

```
smtps     inet  n       -       y       -       -       smtpd
  -o syslog_name=postfix/smtps
  -o smtpd_tls_wrappermode=yes
  -o smtpd_sasl_auth_enable=yes
  -o smtpd_client_restrictions=permit_sasl_authenticated,reject
```

#### Required Map Files

These files must exist and be processed with `postmap`:

1. **`/etc/postfix/sasl_passwd`**: SES SMTP credentials
	```
	[email-smtp.us-east-2.amazonaws.com]:587 AKIA...:...
	```
	Process: `sudo postmap /etc/postfix/sasl_passwd`
	Permissions: `chmod 600 /etc/postfix/sasl_passwd*`

2. **`/etc/postfix/tls_policy`**: TLS policy enforcement (optional)
	```
	email-smtp.us-east-2.amazonaws.com encrypt
	```
	Process: `sudo postmap /etc/postfix/tls_policy`

3. **`/etc/postfix/generic`**: Address rewriting (optional)
	```
	user@mail.euem.net    user@euem.net
	```
	Process: `sudo postmap /etc/postfix/generic`

---

### Dovecot IMAP/POP3

#### Core Configuration

**Protocols and Authentication** (`dovecot -n` output):

```ini
protocols = imap lmtp pop3
auth_mechanisms = plain login
disable_plaintext_auth = yes
```

**Mail Storage**:

```ini
mail_location = maildir:~/Maildir
mail_privileged_group = mail
```

**SSL/TLS Configuration**:

```ini
ssl = required
ssl_cert = </etc/letsencrypt/live/mail.euem.net/fullchain.pem
ssl_key = </etc/letsencrypt/live/mail.euem.net/privkey.pem
ssl_client_ca_dir = /etc/ssl/certs
ssl_dh = </usr/share/dovecot/dh.pem
```

**Mailbox Format**:

```ini
namespace inbox {
	inbox = yes
	mailbox Drafts { special_use = \Drafts }
	mailbox Junk { special_use = \Junk }
	mailbox Sent { special_use = \Sent }
	mailbox "Sent Messages" { special_use = \Sent }
	mailbox Trash { special_use = \Trash }
}
```

**Authentication Backends**:

```ini
passdb {
	driver = pam
}
userdb {
	driver = passwd
}
```

**Service Configuration**:

**IMAP Listeners**:
```ini
service imap-login {
	inet_listener imap {
		port = 143
	}
	inet_listener imaps {
		port = 993
		ssl = yes
	}
}
```

**POP3 Listeners** (enabled but optional):
```ini
service pop3-login {
	inet_listener pop3 {
		port = 110
	}
	inet_listener pop3s {
		port = 995
		ssl = yes
	}
}
```

**Postfix SASL Authentication Socket**:
```ini
service auth {
	unix_listener /var/spool/postfix/private/auth {
		mode = 0660
		user = postfix
		group = postfix
	}
	unix_listener auth-userdb {
		mode = 0666
		user = dovecot
		group = dovecot
	}
}
```

#### Important Notes

- Dovecot uses **system user accounts** for authentication (PAM/passwd)
- All users need a valid system account with home directory
- Maildir must be created: `mkdir -p ~/Maildir/{cur,new,tmp}`
- TLS is **required** for all IMAP/POP3 connections
- Plaintext auth is disabled unless using TLS

---

### Amazon SES Integration

#### Configuration

- **Region**: us-east-2 (Ohio)
- **SMTP Endpoint**: email-smtp.us-east-2.amazonaws.com
- **Port**: 587 (STARTTLS)
- **Authentication**: IAM-generated SMTP credentials

#### SES SMTP Credentials

Credentials are stored in `/etc/postfix/sasl_passwd` (NOT in git):

```
[email-smtp.us-east-2.amazonaws.com]:587 AKIA****************:****************
```

**CRITICAL**: These credentials must NEVER be committed to version control.

#### Setup Steps

1. Generate SMTP credentials in AWS Console:
	- Go to SES Console
	- Navigate to SMTP Settings
	- Create SMTP Credentials
	- Note down the username (AKIA...) and password

2. Update Postfix configuration:
	```bash
	sudo nano /etc/postfix/sasl_passwd
	# Add: [email-smtp.us-east-2.amazonaws.com]:587 USERNAME:PASSWORD
	sudo postmap /etc/postfix/sasl_passwd
	sudo chmod 600 /etc/postfix/sasl_passwd*
	sudo systemctl reload postfix
	```

3. Verify sender identity in SES:
	- Verify your domain (euem.net)
	- Complete DKIM setup
	- Move out of SES sandbox if needed

#### SES Limitations and Considerations

- **Sandbox Mode**: Limited to verified addresses only (max 200 emails/day)
- **Production Mode**: Request increase for higher sending limits
- **Bounce Handling**: Configure SNS notifications for bounces and complaints
- **Rate Limits**: Default 14 emails/second in production
- **DKIM**: Automatically signs emails when domain is verified

---

## TLS/SSL Certificates

### Let's Encrypt Configuration

**Certificate Location**:
```
/etc/letsencrypt/live/mail.euem.net/
├── fullchain.pem (certificate + intermediate CA)
├── privkey.pem (private key)
├── cert.pem (certificate only)
└── chain.pem (intermediate CA only)
```

**Used By**:
- Postfix: `smtpd_tls_cert_file` and `smtpd_tls_key_file`
- Dovecot: `ssl_cert` and `ssl_key`
- Nginx: SSL configuration (if applicable)

### Certificate Renewal

**Automatic Renewal**:
- Certbot timer runs twice daily
- Check status: `systemctl status certbot.timer`
- Manually renew: `sudo certbot renew`
- Test renewal: `sudo certbot renew --dry-run`

**Post-Renewal Hooks**:

After renewal, services must be reloaded:

```bash
sudo systemctl reload postfix
sudo systemctl reload dovecot
sudo systemctl reload nginx  # if applicable
```

**Certificate Validity**:
- Issued for 90 days
- Auto-renews at 30 days before expiry
- Monitor expiry: `sudo certbot certificates`

---

## DNS Configuration

### Required DNS Records

For proper email functionality, configure these DNS records:

#### MX Record

```
euem.net.    IN    MX    10 mail.euem.net.
```

#### A Record

```
mail.euem.net.    IN    A    <YOUR_PUBLIC_IP>
```

#### SPF Record

Authorize SES to send on your behalf:

```
euem.net.    IN    TXT    "v=spf1 include:amazonses.com ~all"
```

#### DKIM Records

Get these from AWS SES Console after domain verification:

```
<selector1>._domainkey.euem.net.    IN    CNAME    <selector1>.dkim.amazonses.com.
<selector2>._domainkey.euem.net.    IN    CNAME    <selector2>.dkim.amazonses.com.
<selector3>._domainkey.euem.net.    IN    CNAME    <selector3>.dkim.amazonses.com.
```

#### DMARC Record

Policy for handling failed authentication:

```
_dmarc.euem.net.    IN    TXT    "v=DMARC1; p=quarantine; rua=mailto:dmarc@euem.net; fo=1"
```

**DMARC Policy Options**:
- `p=none`: Monitor only
- `p=quarantine`: Mark as spam
- `p=reject`: Reject the email

#### PTR Record (Reverse DNS)

Configure through AWS EC2 (requires request):
```
<YOUR_PUBLIC_IP>.in-addr.arpa.    IN    PTR    mail.euem.net.
```

**Important**: PTR record significantly improves deliverability.

### Verification

Check DNS propagation:

```bash
# MX record
dig euem.net MX +short

# SPF record
dig euem.net TXT +short | grep spf

# DKIM records
dig <selector>._domainkey.euem.net CNAME +short

# DMARC record
dig _dmarc.euem.net TXT +short

# PTR record
dig -x <YOUR_PUBLIC_IP> +short
```

---

## Security

### Security Features Implemented

#### Mail Transport Security

1. **TLS Encryption**:
	- SMTP submission requires TLS (`smtpd_tls_auth_only = yes`)
	- IMAP/POP3 requires TLS (`ssl = required`)
	- Opportunistic TLS for outbound mail (`smtp_tls_security_level = may`)

2. **Authentication**:
	- SASL authentication required for sending mail
	- System user authentication via PAM
	- No anonymous relay permitted

3. **Access Control**:
	- Only localhost and authenticated users can relay
	- HELO hostname validation
	- FQDN checks for sender/recipient addresses
	- Unknown domain rejection

#### Certificate Security

- Let's Encrypt certificates with automatic renewal
- Strong cipher suites (system defaults)
- TLS 1.2+ preferred

#### File Permissions

Critical security-sensitive files:

```bash
# SES credentials
-rw------- root:root /etc/postfix/sasl_passwd
-rw------- root:root /etc/postfix/sasl_passwd.db

# SSL private keys
-rw-r--r-- root:root /etc/letsencrypt/live/mail.euem.net/fullchain.pem
-rw------- root:root /etc/letsencrypt/live/mail.euem.net/privkey.pem

# Dovecot auth socket
srw-rw---- postfix:postfix /var/spool/postfix/private/auth
```

### Security Best Practices

#### Immediate Actions Required

1. **Rotate SES Credentials**: 
	- The README mentioned exposed credentials during troubleshooting
	- Generate new SMTP credentials in AWS SES
	- Update `/etc/postfix/sasl_passwd` and run `postmap`
	- Delete old credentials from AWS

2. **Restrict IAM Permissions**:
	- SES IAM user should only have `ses:SendRawEmail` permission
	- No other AWS permissions needed

#### Ongoing Security Measures

1. **Firewall Configuration**:
	- Only expose necessary ports (see Firewall section)
	- Consider restricting IMAP/POP3 to known IP ranges
	- Use fail2ban for brute-force protection

2. **User Account Security**:
	- System users can authenticate for mail
	- Audit `/etc/passwd` regularly
	- Enforce strong passwords
	- Disable unused accounts

3. **Monitoring**:
	- Review `/var/log/mail.log` regularly
	- Monitor for authentication failures
	- Check SES sending statistics for abuse
	- Monitor bounce and complaint rates

4. **Update Policy**:
	- Keep system packages updated: `sudo apt update && sudo apt upgrade`
	- Monitor security advisories for Postfix, Dovecot
	- Test updates in staging before production

5. **Backup Strategy**:
	- Backup mail directories: `/home/*/Maildir/`
	- Backup configuration: `/etc/postfix/`, `/etc/dovecot/`
	- Backup SSL certificates: `/etc/letsencrypt/`
	- Store encrypted backups off-site

---

## Firewall Configuration

### UFW (Uncomplicated Firewall) Status

Current configuration allows:

```
To                         Action      From
--                         ------      ----
22/tcp (OpenSSH)           ALLOW IN    Anywhere
25                         ALLOW IN    Anywhere
80                         ALLOW IN    Anywhere
143                        ALLOW IN    Anywhere
443                        ALLOW IN    Anywhere
465                        ALLOW IN    Anywhere
587                        ALLOW IN    Anywhere
993                        ALLOW IN    Anywhere
```

### Recommended Firewall Rules

#### Essential Mail Ports

```bash
# SMTP (local/inbound)
sudo ufw allow 25/tcp comment 'SMTP'

# SMTP Submission (authenticated)
sudo ufw allow 587/tcp comment 'SMTP Submission'
sudo ufw allow 465/tcp comment 'SMTPS'

# IMAP
sudo ufw allow 993/tcp comment 'IMAPS'

# POP3 (if needed)
sudo ufw allow 995/tcp comment 'POP3S'

# HTTP/HTTPS (for Let's Encrypt)
sudo ufw allow 80/tcp comment 'HTTP (certbot)'
sudo ufw allow 443/tcp comment 'HTTPS'

# SSH
sudo ufw allow 22/tcp comment 'SSH'

# Enable firewall
sudo ufw enable
```

#### Restrict IMAP/POP3 by IP (Optional)

If you have fixed IP addresses:

```bash
# Delete default rule
sudo ufw delete allow 993/tcp

# Allow from specific IPs only
sudo ufw allow from YOUR.IP.ADDRESS to any port 993 proto tcp
sudo ufw allow from ANOTHER.IP.ADDRESS to any port 993 proto tcp
```

### Fail2Ban Configuration

Install and configure fail2ban for brute-force protection:

```bash
sudo apt install fail2ban

# Configure Postfix jail
sudo nano /etc/fail2ban/jail.local
```

Add:
```ini
[postfix]
enabled = true
port = smtp,465,587
filter = postfix
logpath = /var/log/mail.log

[dovecot]
enabled = true
port = pop3,pop3s,imap,imaps
filter = dovecot
logpath = /var/log/mail.log
```

Restart fail2ban:
```bash
sudo systemctl restart fail2ban
sudo fail2ban-client status
```

---

## Operational Procedures

### Service Management

#### Check Service Status

```bash
# Postfix status
sudo systemctl status postfix
sudo postfix status

# Dovecot status
sudo systemctl status dovecot
sudo doveadm who

# Certbot renewal timer
sudo systemctl status certbot.timer
```

#### Start/Stop/Restart Services

```bash
# Postfix
sudo systemctl start postfix
sudo systemctl stop postfix
sudo systemctl restart postfix
sudo systemctl reload postfix   # Reload config without dropping connections

# Dovecot
sudo systemctl start dovecot
sudo systemctl stop dovecot
sudo systemctl restart dovecot
sudo systemctl reload dovecot   # Reload config
```

#### Service Logs

```bash
# View recent mail logs
sudo tail -f /var/log/mail.log

# Postfix logs (systemd)
sudo journalctl -u postfix -f

# Dovecot logs (systemd)
sudo journalctl -u dovecot -f

# Last 100 lines
sudo journalctl -u postfix -n 100
sudo journalctl -u dovecot -n 100
```

### Configuration Changes

#### Postfix Configuration

1. Edit configuration:
	```bash
	sudo nano /etc/postfix/main.cf
	# or
	sudo nano /etc/postfix/master.cf
	```

2. Check configuration syntax:
	```bash
	sudo postfix check
	```

3. Apply changes:
	```bash
	sudo systemctl reload postfix
	```

4. Update map files (if modified):
	```bash
	sudo postmap /etc/postfix/sasl_passwd
	sudo postmap /etc/postfix/generic
	sudo postmap /etc/postfix/tls_policy
	sudo systemctl reload postfix
	```

#### Dovecot Configuration

1. Edit configuration:
	```bash
	sudo nano /etc/dovecot/dovecot.conf
	# or
	sudo nano /etc/dovecot/conf.d/10-mail.conf
	```

2. Check configuration syntax:
	```bash
	sudo doveconf -n
	```

3. Apply changes:
	```bash
	sudo systemctl reload dovecot
	```

### Mail Queue Management

#### View Queue

```bash
# Show queue summary
sudo postqueue -p

# Show queue details
sudo mailq

# Count messages in queue
sudo postqueue -p | tail -n 1
```

#### Flush Queue

```bash
# Attempt to deliver all queued mail
sudo postqueue -f

# Flush mail for specific domain
sudo postsuper -r ALL
```

#### Remove Mail from Queue

```bash
# Delete specific message
sudo postsuper -d QUEUE_ID

# Delete all mail in queue (USE WITH CAUTION)
sudo postsuper -d ALL

# Delete deferred mail only
sudo postsuper -d ALL deferred
```

#### Inspect Queue Messages

```bash
# View message headers
sudo postcat -q QUEUE_ID | less

# View full message
sudo postcat -vq QUEUE_ID | less
```

### Testing Email Functionality

#### Test Outbound Email (via SES)

```bash
# Using sendmail
echo -e "Subject: Test Email\nFrom: your-user@euem.net\nTo: recipient@example.com\n\nThis is a test." | sendmail -v recipient@example.com

# Using mail command
echo "Test email body" | mail -s "Test Subject" recipient@example.com

# Check logs
sudo tail -f /var/log/mail.log
```

Look for in logs:
```
postfix/smtp[PID]: Trusted TLS connection established to email-smtp.us-east-2.amazonaws.com:587
postfix/smtp[PID]: ... status=sent (250 Ok ...)
```

#### Test SMTP Submission (Port 587)

```bash
# Test STARTTLS
openssl s_client -starttls smtp -connect mail.euem.net:587 -quiet

# Commands to test:
EHLO test.example.com
AUTH PLAIN
# Base64 encoded: \0username\0password
# Generate: printf '\0username\0password' | base64

MAIL FROM:<sender@euem.net>
RCPT TO:<recipient@example.com>
DATA
Subject: Test
From: sender@euem.net
To: recipient@example.com

Test message body.
.
QUIT
```

#### Test SMTPS (Port 465)

```bash
openssl s_client -connect mail.euem.net:465 -quiet
```

#### Test IMAPS (Port 993)

```bash
openssl s_client -connect mail.euem.net:993 -quiet

# Commands:
a001 LOGIN username password
a002 LIST "" "*"
a003 SELECT INBOX
a004 FETCH 1 BODY[]
a005 LOGOUT
```

#### Test Dovecot Authentication

```bash
# Test user authentication
sudo doveadm auth test username password

# List logged-in users
sudo doveadm who

# Reload Dovecot
sudo doveadm reload
```

### User Mailbox Management

#### Add a New Mail User

Follow these steps to provision a mailbox-backed SMTP/IMAP account such as `donotreply@euem.net`. Replace `donotreply` with the desired local-part.

1. Create the system account with a home directory and no shell access:

```bash
sudo useradd -m -s /usr/sbin/nologin donotreply
```

2. Set the password that mail clients will use:

```bash
sudo passwd donotreply
```

3. Ensure the Maildir structure exists (the automation creates it, but re-running is safe):

```bash
sudo -u donotreply mkdir -p /home/donotreply/Maildir/{cur,new,tmp}
sudo chmod 700 /home/donotreply/Maildir
sudo chown -R donotreply:donotreply /home/donotreply
```

4. Test authentication through Dovecot:

```bash
sudo doveadm auth test donotreply 'password'
```

5. Test SMTP submission via Postfix/SES (domain suffix optional):

```bash
swaks --to test@example.com \
	--from donotreply@euem.net \
	--server mail.euem.net \
	--port 587 \
	--auth LOGIN \
	--auth-user donotreply \
	--auth-password 'password' \
	--tls
```

> Note: Postfix delegates SMTP AUTH to Dovecot's system user database, so clients can authenticate with the bare username (`donotreply`). Appending `@euem.net` is optional for this stack.

#### Deliver Test Mail Locally

```bash
# Deliver to local user
echo "Test local delivery" | mail -s "Local Test" username

# Check new mail
ls -lh /home/username/Maildir/new/

# Read mail
cat /home/username/Maildir/new/*
```

### Certificate Management

#### Check Certificate Status

```bash
# List all certificates
sudo certbot certificates

# Check expiry
sudo openssl x509 -in /etc/letsencrypt/live/mail.euem.net/cert.pem -noout -dates

# Test renewal (dry-run)
sudo certbot renew --dry-run
```

#### Force Certificate Renewal

```bash
# Renew if within 30 days of expiry
sudo certbot renew

# Force renewal regardless of expiry
sudo certbot renew --force-renewal

# Reload services after renewal
sudo systemctl reload postfix dovecot nginx
```

#### Renew Certificate for Specific Domain

```bash
sudo certbot renew --cert-name mail.euem.net
```

### Configuration Backup

#### Export Current Configuration

```bash
# Postfix configuration
sudo postconf -n > ~/postfix-config-$(date +%Y%m%d).txt

# Dovecot configuration
sudo doveconf -n > ~/dovecot-config-$(date +%Y%m%d).txt

# Backup entire config directories
sudo tar -czf ~/mail-config-backup-$(date +%Y%m%d).tar.gz \
	/etc/postfix/ \
	/etc/dovecot/ \
	/etc/letsencrypt/
```

#### Restore Configuration

```bash
# Extract backup
sudo tar -xzf mail-config-backup-YYYYMMDD.tar.gz -C /

# Reload services
sudo systemctl reload postfix dovecot
```

---

## Troubleshooting

### Common Issues and Solutions

#### Postfix Shows "Active (exited)" Status

**Symptom**: `systemctl status postfix` shows "active (exited)"

**Explanation**: This is **NORMAL** on Ubuntu/Debian. The master process is managed separately.

**Verification**:
```bash
# Check if master process is running
pgrep -a master

# Check listening ports
sudo ss -ltnp | grep master

# Check Postfix status
sudo postfix status
```

#### Messages Not Relaying Through SES

**Symptoms**:
- Mail stuck in queue
- Log shows "authentication failed" or "connection refused"

**Troubleshooting**:

1. Verify SES credentials:
	```bash
	sudo cat /etc/postfix/sasl_passwd
	# Ensure credentials are correct
	```

2. Test SES endpoint connectivity:
	```bash
	telnet email-smtp.us-east-2.amazonaws.com 587
	# Should connect successfully
	```

3. Check SES sandbox mode:
	- Log into AWS SES Console
	- Verify your sending domain
	- Request production access if in sandbox

4. Check TLS connection:
	```bash
	openssl s_client -starttls smtp -connect email-smtp.us-east-2.amazonaws.com:587
	```

5. Check logs for specific errors:
	```bash
	sudo grep "email-smtp" /var/log/mail.log | tail -20
	```

#### IMAP/POP3 Connection Refused

**Symptoms**:
- Mail clients cannot connect
- "Connection refused" or timeout errors

**Troubleshooting**:

1. Check Dovecot is running:
	```bash
	sudo systemctl status dovecot
	```

2. Check ports are listening:
	```bash
	sudo ss -ltnp | grep dovecot
	# Should show ports 143, 993, 995
	```

3. Check firewall:
	```bash
	sudo ufw status | grep -E '993|995|143'
	```

4. Test locally:
	```bash
	openssl s_client -connect localhost:993
	```

5. Check authentication:
	```bash
	sudo doveadm auth test username password
	```

#### TLS Handshake Errors

**Symptoms**:
- "no shared cipher" errors in logs
- Old mail clients cannot connect

**Troubleshooting**:

1. Check client TLS version:
	```bash
	# Dovecot logs show:
	# SSL_accept() failed: error:0A0000C1:SSL routines::no shared cipher
	```

2. Update client to support modern TLS (1.2+)

3. Temporarily allow weaker ciphers (NOT RECOMMENDED):
	```bash
	# In /etc/dovecot/conf.d/10-ssl.conf
	ssl_min_protocol = TLSv1
	```

#### Authentication Failures

**Symptoms**:
- "authentication failed" in logs
- Clients cannot send mail via SMTP

**Troubleshooting**:

1. Test Dovecot authentication:
	```bash
	sudo doveadm auth test username password
	```

2. Check PAM configuration:
	```bash
	# User should exist
	id username
	
	# User should have valid password
	sudo passwd username
	```

3. Check Dovecot auth socket:
	```bash
	ls -l /var/spool/postfix/private/auth
	# Should show: srw-rw---- postfix postfix
	```

4. Check Postfix SASL configuration:
	```bash
	sudo postconf | grep sasl
	# Verify:
	# smtpd_sasl_type = dovecot
	# smtpd_sasl_path = private/auth
	```

#### Mail Stuck in Queue

**Symptoms**:
- `postqueue -p` shows many deferred messages
- Mail not being delivered

**Troubleshooting**:

1. Check queue:
	```bash
	sudo postqueue -p
	```

2. Check specific message:
	```bash
	sudo postcat -vq QUEUE_ID | less
	```

3. Check for SES issues:
	```bash
	sudo grep "email-smtp" /var/log/mail.log | tail -50
	```

4. Flush queue:
	```bash
	sudo postqueue -f
	```

5. If issues persist, remove bad messages:
	```bash
	sudo postsuper -d QUEUE_ID
	```

#### Certificate Renewal Failures

**Symptoms**:
- Certbot renewal fails
- Certificate expired

**Troubleshooting**:

1. Check certbot logs:
	```bash
	sudo tail -f /var/log/letsencrypt/letsencrypt.log
	```

2. Test renewal:
	```bash
	sudo certbot renew --dry-run
	```

3. Common causes:
	- Port 80 not accessible (check firewall)
	- DNS not pointing to server
	- Nginx/Apache misconfiguration

4. Manual renewal:
	```bash
	sudo certbot certonly --standalone -d mail.euem.net
	# OR
	sudo certbot certonly --webroot -w /var/www/html -d mail.euem.net
	```

#### Local Delivery Failures

**Symptoms**:
- Mail to local users bounces
- "user unknown" errors

**Troubleshooting**:

1. Verify user exists:
	```bash
	id username
	```

2. Check Maildir exists:
	```bash
	ls -ld /home/username/Maildir
	```

3. Create Maildir if missing:
	```bash
	sudo -u username mkdir -p /home/username/Maildir/{cur,new,tmp}
	```

4. Check permissions:
	```bash
	sudo chown -R username:username /home/username/Maildir
	sudo chmod -R 700 /home/username/Maildir
	```

5. Test delivery:
	```bash
	echo "test" | mail -s "test" username
	ls /home/username/Maildir/new/
	```

### Log Analysis

#### Important Log Locations

```bash
# Main mail log (Postfix + Dovecot)
/var/log/mail.log
/var/log/mail.err
/var/log/mail.warn

# Systemd journal
journalctl -u postfix
journalctl -u dovecot

# Let's Encrypt
/var/log/letsencrypt/letsencrypt.log
```

#### Useful Log Commands

```bash
# Tail mail log
sudo tail -f /var/log/mail.log

# Show only errors
sudo grep -i error /var/log/mail.log

# Show authentication attempts
sudo grep -i "sasl login" /var/log/mail.log

# Show TLS handshakes
sudo grep -i "TLS connection established" /var/log/mail.log

# Show rejected mail
sudo grep -i reject /var/log/mail.log

# Show mail from specific user
sudo grep "from=<user@euem.net>" /var/log/mail.log

# Show delivery status
sudo grep "status=sent" /var/log/mail.log
sudo grep "status=deferred" /var/log/mail.log
sudo grep "status=bounced" /var/log/mail.log
```

---

## File Inventory

### Postfix Files

```
/etc/postfix/
├── main.cf                  # Main configuration
├── master.cf                # Service definitions
├── sasl_passwd              # SES SMTP credentials (SENSITIVE)
├── sasl_passwd.db           # Berkeley DB map (auto-generated)
├── generic                  # Address rewriting rules (optional)
├── generic.db               # Berkeley DB map (auto-generated)
├── tls_policy               # Per-destination TLS policy (optional)
└── tls_policy.db            # Berkeley DB map (auto-generated)
```

### Dovecot Files

```
/etc/dovecot/
├── dovecot.conf             # Main configuration file
└── conf.d/                  # Configuration snippets
	├── 10-auth.conf        # Authentication settings
	├── 10-mail.conf        # Mail location and mailbox settings
	├── 10-master.conf      # Service and listener configuration
	├── 10-ssl.conf         # SSL/TLS settings
	├── 15-mailboxes.conf   # Special mailbox definitions
	├── 20-imap.conf        # IMAP protocol settings
	├── 20-pop3.conf        # POP3 protocol settings
	├── auth-system.conf.ext # System auth (PAM/passwd)
	└── ...                  # Additional config files
```

### SSL/TLS Certificates

```
/etc/letsencrypt/
├── live/
│   └── mail.euem.net/
│       ├── fullchain.pem   # Certificate + intermediate CA
│       ├── privkey.pem     # Private key (SENSITIVE)
│       ├── cert.pem        # Certificate only
│       └── chain.pem       # Intermediate CA only
├── archive/                # Historical certificates
└── renewal/                # Renewal configuration
	└── mail.euem.net.conf
```

### Mail Storage

```
/home/<username>/Maildir/
├── cur/                    # Current messages (read)
├── new/                    # New messages (unread)
├── tmp/                    # Temporary files
└── .INBOX.{Drafts,Sent,Trash}/  # Special folders
```

### Log Files

```
/var/log/
├── mail.log                # Main mail log
├── mail.err                # Mail errors
├── mail.warn               # Mail warnings
└── syslog                  # System log (includes mail)
```

### System Files

```
/var/spool/postfix/         # Postfix queue and runtime data
├── private/auth            # Dovecot SASL auth socket
├── active/                 # Active queue
├── deferred/               # Deferred queue
├── hold/                   # Hold queue
└── incoming/               # Incoming mail

/var/run/dovecot/           # Dovecot runtime files
```

---

## Monitoring and Maintenance

### Regular Maintenance Tasks

#### Daily

- Monitor `/var/log/mail.log` for errors
- Check mail queue: `sudo postqueue -p`
- Monitor authentication failures

#### Weekly

- Review disk space: `df -h`
- Check certificate expiry: `sudo certbot certificates`
- Review firewall logs: `sudo ufw status verbose`

#### Monthly

- Update system packages: `sudo apt update && sudo apt upgrade`
- Review user accounts: `cat /etc/passwd`
- Backup configurations and mail data
- Review SES sending statistics in AWS Console

#### Quarterly

- Audit security settings
- Review and update documentation
- Test disaster recovery procedures
- Rotate SES SMTP credentials (if applicable)

### Monitoring Commands

#### System Health

```bash
# Disk space
df -h

# Memory usage
free -h

# CPU load
uptime

# Process list
ps aux | grep -E 'postfix|dovecot'
```

#### Mail Statistics

```bash
# Messages sent today
sudo grep "status=sent" /var/log/mail.log | grep "$(date +%b\ %e)" | wc -l

# Authentication failures
sudo grep "authentication failed" /var/log/mail.log | tail -20

# Connection attempts
sudo grep "connect from" /var/log/mail.log | tail -20

# TLS connections
sudo grep "TLS connection established" /var/log/mail.log | tail -20
```

#### SES Monitoring

- Log into AWS SES Console
- Check Sending Statistics (daily)
- Review Reputation Dashboard
- Monitor bounce and complaint rates
- Set up CloudWatch alarms for:
	- High bounce rate
	- High complaint rate
	- Sending quota approaching limits

### Performance Tuning

#### Postfix Performance

Adjust in `/etc/postfix/main.cf`:

```ini
# Connection limits
default_process_limit = 100
smtpd_client_connection_count_limit = 50
smtpd_client_connection_rate_limit = 100

# Delivery concurrency
smtp_destination_concurrency_limit = 20
```

#### Dovecot Performance

Adjust in `/etc/dovecot/dovecot.conf`:

```ini
# Process limits
service imap-login {
	service_count = 0
	process_min_avail = 4
	vsz_limit = 256M
}

# Enable mail indexing
mailbox_list_index = yes
```

### Backup Procedures

#### What to Backup

1. **Configuration Files**:
	- `/etc/postfix/`
	- `/etc/dovecot/`
	- `/etc/letsencrypt/`

2. **Mail Data**:
	- `/home/*/Maildir/`

3. **Credentials**:
	- `/etc/postfix/sasl_passwd` (encrypted backup)

#### Backup Script Example

```bash
#!/bin/bash
BACKUP_DIR="/backup/mail-$(date +%Y%m%d)"
mkdir -p "$BACKUP_DIR"

# Backup configurations
tar -czf "$BACKUP_DIR/postfix-config.tar.gz" /etc/postfix/
tar -czf "$BACKUP_DIR/dovecot-config.tar.gz" /etc/dovecot/
tar -czf "$BACKUP_DIR/letsencrypt.tar.gz" /etc/letsencrypt/

# Backup mail data
for user in /home/*; do
	if [ -d "$user/Maildir" ]; then
		tar -czf "$BACKUP_DIR/$(basename $user)-mail.tar.gz" "$user/Maildir/"
	fi
done

# Remove backups older than 30 days
find /backup/ -type f -mtime +30 -delete
```

#### Restore Procedure

```bash
# Stop services
sudo systemctl stop postfix dovecot

# Restore configurations
sudo tar -xzf postfix-config.tar.gz -C /
sudo tar -xzf dovecot-config.tar.gz -C /

# Restore mail data
sudo tar -xzf username-mail.tar.gz -C /home/username/

# Fix permissions
sudo chown -R username:username /home/username/Maildir
sudo chmod 600 /etc/postfix/sasl_passwd*

# Rebuild maps
sudo postmap /etc/postfix/sasl_passwd

# Start services
sudo systemctl start postfix dovecot

# Verify
sudo postfix check
sudo doveconf -n
```

---

## Additional Resources

### Documentation

- **Postfix**: http://www.postfix.org/documentation.html
- **Dovecot**: https://doc.dovecot.org/
- **Amazon SES**: https://docs.aws.amazon.com/ses/
- **Let's Encrypt**: https://letsencrypt.org/docs/

### RFCs (Standards)

- RFC 5321: Simple Mail Transfer Protocol (SMTP)
- RFC 5322: Internet Message Format
- RFC 3501: IMAP4rev1
- RFC 1939: POP3
- RFC 5246: TLS 1.2
- RFC 7208: SPF
- RFC 6376: DKIM
- RFC 7489: DMARC

### Tools

- **Mail Testing**: https://www.mail-tester.com/
- **MX Toolbox**: https://mxtoolbox.com/
- **SSL Test**: https://www.ssllabs.com/ssltest/
- **SPF/DKIM Check**: https://dmarcian.com/

---

## Change Log

### Initial Setup (2025-10-04)

- Installed Postfix 3.8.6
- Configured Amazon SES relay
- Installed Let's Encrypt certificates
- Configured Maildir delivery

### Dovecot Installation (2025-10-11)

- Installed Dovecot 2.3.21
- Configured IMAP/POP3 services
- Integrated Dovecot SASL with Postfix
- Enabled TLS for all services

---

## License and Attribution

This configuration is documented for internal use. Configuration examples are based on official Postfix and Dovecot documentation.

**Domain**: euem.net
**Documentation Date**: October 2025
**Maintained By**: System Administrator

---

## Notes and Warnings

### Critical Security Reminders

1. **NEVER commit credentials to git**: `/etc/postfix/sasl_passwd` must remain on server only
2. **Rotate credentials immediately if exposed**: Generate new SES SMTP credentials in AWS
3. **Protect private keys**: SSL private keys should be readable only by root
4. **Keep system updated**: Run `apt update && apt upgrade` regularly
5. **Monitor logs**: Watch for authentication failures and abuse

### Known Limitations

- **System user requirement**: All mail users must have Linux system accounts
- **SES sandbox**: Limited to verified addresses until production access granted
- **No webmail**: This setup does not include webmail interface
- **Single server**: No high-availability or load balancing configured
- **IPv4 only**: IPv6 is disabled in current configuration

### Future Enhancements

Potential improvements:
- Virtual user support (SQL/LDAP backend)
- Webmail interface (Roundcube or Rainloop)
- Spam filtering (SpamAssassin, Rspamd)
- Antivirus scanning (ClamAV)
- Enhanced monitoring (Munin, Grafana)
- High availability setup (multiple servers)
- IPv6 support
- DKIM signing on mail server (alternative to SES DKIM)

---
