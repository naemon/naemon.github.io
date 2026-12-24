# Debian Quickstart

## See Also
- [Quickstart Installation Guides](quickstart)
- [Security Considerations](security)

## Introduction

This guide is intended to provide you with simple instructions on how to install Naemon from packages on Debian and have it monitoring your local machine within 10 minutes. No advanced installation options are discussed here - just the basics that will work for 95% of users who want to get started.

These instructions were written for:

* Debian 13 trixie
* Debian 12 bookworm

## What You'll End Up With

If you follow these instructions, here's what you'll end up with:

 - Monitoring plugins will be installed underneath `/usr/lib/naemon/plugins/` (a symlink to `/usr/lib/nagios/plugins/`)
 - Naemon will be configured to monitor a few aspects of your local system (CPU load, disk usage, etc.)
 - The Naemon web interface will be accessible at `http://localhost/naemon/`


## Install instruction

> [!WARNING]
> Don't forget to change your password from default, instruction are found below version specific installation instructions [here](#change-default-password-for-thruk)

### Debian 13 trixie

**Add Naemon Repository**

```bash
curl -s -o /etc/apt/trusted.gpg.d/naemon.asc "https://build.opensuse.org/projects/home:naemon/signing_keys/download?kind=gpg"
echo "deb [signed-by=/etc/apt/trusted.gpg.d/naemon.asc] http://download.opensuse.org/repositories/home:/naemon/Debian_13/ ./" > /etc/apt/sources.list.d/naemon-stable.list
apt-get update
```

**Install Naemon**

```bash
apt-get install naemon
```

**Restart services**

```bash
service naemon restart
service apache2 restart
```

### Debian 12 bookworm

**Add Naemon Repository**

```bash
curl -s -o /etc/apt/trusted.gpg.d/naemon.asc "https://labs.consol.de/repo/stable/monitoring-repo-consol-de-gpg-2026.asc"
echo "deb [signed-by=/etc/apt/trusted.gpg.d/naemon.asc] https://labs.consol.de/repo/stable/debian/ bookworm main" > /etc/apt/sources.list.d/naemon-stable.list
apt-get update
```

**Install Naemon**

```bash
apt-get install naemon
```

**Restart services**

```bash
service naemon restart
service apache2 restart
```

## Change default password for Thruk

It's most important to change your password to protect your site for unauthorized access

```
htpasswd /etc/thruk/htpasswd thrukadmin
```

## Login to the Web Interface

You should now be able to access the Naemon web interface at the URL below.  You'll be prompted for the username admin and password you specified earlier or admin if you did not change your password.

```
http://localhost/naemon/
```
