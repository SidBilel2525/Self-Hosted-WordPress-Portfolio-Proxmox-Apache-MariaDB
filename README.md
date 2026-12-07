# Self-Hosted-WordPress-Portfolio-Proxmox-Apache-MariaDB

### Proxmox, Apache & MariaDB

🌐 **Language:** English | [Français](README.fr.md)

## Overview

This project involves hosting my WordPress portfolio on a personal server running Proxmox VE.

I deployed an Ubuntu Server virtual machine and configured the components needed to run the website: Apache2 to serve web requests, PHP to execute WordPress, and MariaDB to store its content and settings.

The website runs on my own hardware. I manage the operating system, web server configuration, database and supporting services.

The site is publicly accessible at **https://bilelssid.com** through Cloudflare Tunnel, without configuring router port forwarding.

## Objectives

- Host a website on my own infrastructure.
- Deploy and understand an Apache2, MariaDB and PHP web stack.
- Install and administer WordPress.
- Publish the website using a custom domain and HTTPS.
- Administer the VM through SSH using keys.
- Document the configuration and troubleshooting process.

## Technologies and tools

| Technology | Purpose |
| --- | --- |
| Proxmox VE | Host and manage the virtual machine |
| Ubuntu Server LTS | Web server operating system |
| Apache2 | Serve web requests |
| PHP | Execute WordPress |
| MariaDB | Store website content and settings |
| WordPress | Manage portfolio content and pages |
| Cloudflare DNS | Manage the domain’s DNS records |
| Cloudflare Tunnel / cloudflared | Connect Cloudflare to the local web server |
| HTTPS | Encrypt connections between visitors and Cloudflare |
| OpenSSH | Remote administration using SSH keys |
| systemd | Manage services and automatic startup |
| QEMU Guest Agent | Integrate the VM with Proxmox |

## How the hosting works

Visitors access **bilelssid.com** through Cloudflare. The tunnel establishes an outbound connection from my server and forwards web requests to Apache2 inside the VM.

Apache2 receives the requests. PHP executes WordPress, which queries MariaDB to retrieve pages, posts and website settings.

The WordPress files and database remain hosted in my homelab.

## Implementation

### 1. Prepare the virtual machine

- Created an Ubuntu Server VM in Proxmox.
- Configured a stable local IP address.
- Installed the QEMU Guest Agent.
- Enabled automatic VM startup.
- Configured SSH access using my public keys.

### 2. Install the web stack

- Installed Apache2, MariaDB and PHP.
- Installed the PHP extensions required by WordPress.
- Configured an Apache VirtualHost for the website.
- Assigned the necessary website file permissions.

### 3. Configure WordPress

- Created a dedicated database.
- Created a MariaDB user with permissions on that database.
- Installed WordPress and connected it to MariaDB.
- Created the administrator account.
- Configured pages, media and permalinks.

### 4. Publish the website

- Configured the domain in Cloudflare.
- Installed and configured cloudflared.
- Connected the domain to the local web service.
- Configured the tunnel as a systemd service.
- Checked public HTTPS access.

## Validation

Deployment checks cover:

- Website access from the local network and an external network.
- Correct loading of pages, images and links.
- Working WordPress permalinks.
- Access to the WordPress administration dashboard.
- Service startup after rebooting the VM.
- Apache log inspection to investigate requests and errors.

## Administration and troubleshooting

I use SSH to administer Ubuntu and systemd to check service status.

Apache access and error logs help identify loading problems, incorrect paths and server errors.

### HTTPS redirect loop

After publishing the website through Cloudflare Tunnel, the WordPress administration page entered a redirect loop.

Visitors connected to Cloudflare using HTTPS, but the tunnel forwarded requests to Apache over HTTP. WordPress did not recognize the original HTTPS connection and repeatedly redirected the browser.

I updated `wp-config.php` to recognize the `X-Forwarded-Proto` header. This allowed WordPress to identify HTTPS requests correctly and resolved the issue.

**Reference:** [WordPress documentation for is_ssl()](https://developer.wordpress.org/reference/functions/is_ssl/)

Maintenance also includes updates to Ubuntu, WordPress, themes and plugins.

Passwords, private keys, database credentials and Cloudflare tokens are excluded from this repository.

## Skills developed

- Linux server administration.
- Apache web server configuration.
- Database administration and access permissions.
- WordPress deployment and administration.
- DNS configuration and web service publishing.
- SSH administration.
- Log analysis and troubleshooting.

## Planned improvements

- Add monitoring with Uptime Kuma.
- Implement and test a backup and restoration procedure.
- Continue improving the portfolio’s content and accessibility.
