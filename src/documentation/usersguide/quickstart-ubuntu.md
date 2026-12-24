# Ubuntu Quickstart

## See Also
- [Quickstart Installation Guides](quickstart)
- [Security Considerations](security)


## Introduction

This guide is intended to provide you with simple instructions on how to install Naemon from packages on Ubuntu and have it monitoring your local machine within 10 minutes. No advanced installation options are discussed here - just the basics that will work for 95% of users who want to get started.

These instructions were written for:

* Ubuntu Server 26.04 Resolute Raccoon
* Ubuntu Server 24.04 Noble Numbat
* Ubuntu Server 22.04 Jammy Jellyfish
* Ubuntu Server 14.04 Trusty Tahr
* Ubuntu Server 12.04 Precise Pangolin
* Ubuntu Server 10.04 Lucid Lynx

## What You'll End Up With

If you follow these instructions, here's what you'll end up with:

 - Monitoring plugins will be installed underneath `/usr/lib/nagios/plugins/`
 - Naemon will be configured to monitor a few aspects of your local system (CPU load, disk usage, etc.)
 - The Naemon web interface will be accessible at `http://localhost/naemon/`


## Install instruction

> [!WARNING]
> Don't forget to change your password from default, instruction are found below version specific installation instructions [here](#change-default-password-for-thruk)

### Ubuntu Server 26.04 Resolute Raccoon

**Add Naemon Repository**

```bash
sudo curl -s -o /etc/apt/trusted.gpg.d/naemon.asc "https://build.opensuse.org/projects/home:naemon/signing_keys/download?kind=gpg"
echo "deb [signed-by=/etc/apt/trusted.gpg.d/naemon.asc] http://download.opensuse.org/repositories/home:/naemon/xUbuntu_$(lsb_release -rs)/ ./" | sudo tee /etc/apt/sources.list.d/naemon-stable.list
sudo apt-get update
```

**Install Naemon**

```bash
sudo apt-get install naemon
```

**Restart services**

```bash
sudo service naemon restart
sudo service apache2 restart
```

### Ubuntu Server 24.04 Noble Numbat

**Add Naemon Repository**

```bash
sudo curl -s -o /etc/apt/trusted.gpg.d/naemon.asc "https://build.opensuse.org/projects/home:naemon/signing_keys/download?kind=gpg"
echo "deb [signed-by=/etc/apt/trusted.gpg.d/naemon.asc] http://download.opensuse.org/repositories/home:/naemon/xUbuntu_$(lsb_release -rs)/ ./" | sudo tee /etc/apt/sources.list.d/naemon-stable.list
sudo apt-get update
```

**Install Naemon**

```bash
sudo apt-get install naemon
```

**Restart services**

```bash
sudo service naemon restart
sudo service apache2 restart
```

### Ubuntu Server 22.04 Jammy Jellyfish

**Add Naemon Repository**

```bash
sudo curl -s -o /etc/apt/trusted.gpg.d/naemon.asc "https://labs.consol.de/repo/stable/monitoring-repo-consol-de-gpg-2026.asc"
echo "deb [signed-by=/etc/apt/trusted.gpg.d/naemon.asc] https://labs.consol.de/repo/stable/ubuntu/ jammy main" | sudo tee /etc/apt/sources.list.d/naemon-stable.list
sudo apt-get update
```

**Install Naemon**

```bash
sudo apt-get install naemon
```

**Restart services**

```bash
sudo service naemon restart
sudo service apache2 restart
```

### Ubuntu Server 14.04 Trusty Tahr

> [!NOTE]
> The Naemon repositories for Ubuntu 14.04 are no longer maintained. The archive holds Naemon 1.0.8 as the last release for Ubuntu 14.04. Download the packages from the archive and install them manually.

**Install dependencies**

```bash
sudo apt-get install bsd-mailx apache2 apache2-utils libapache2-mod-fcgid libfontconfig1 libjpeg62 libgd3 libxpm4 xvfb libmysqlclient18
```

**Download Naemon 1.0.8**

```bash
cd ~/
mkdir naemon
cd naemon/
wget http://labs.consol.de/naemon/release/v1.0.8/ubuntu14.04/amd64/libnaemon_1.0.8.ubuntu14.04.amd64.deb
wget http://labs.consol.de/naemon/release/v1.0.8/ubuntu14.04/amd64/naemon-core-dbg_1.0.8.ubuntu14.04.amd64.deb
wget http://labs.consol.de/naemon/release/v1.0.8/ubuntu14.04/amd64/naemon-core_1.0.8.ubuntu14.04.amd64.deb
wget http://labs.consol.de/naemon/release/v1.0.8/ubuntu14.04/amd64/naemon-dev_1.0.8.ubuntu14.04.amd64.deb
wget http://labs.consol.de/naemon/release/v1.0.8/ubuntu14.04/amd64/naemon-livestatus_1.0.8.ubuntu14.04.amd64.deb
wget http://labs.consol.de/naemon/release/v1.0.8/ubuntu14.04/amd64/naemon-thruk_1.0.8.ubuntu14.04.amd64.deb
wget http://labs.consol.de/naemon/release/v1.0.8/ubuntu14.04/amd64/naemon_1.0.8.ubuntu14.04.amd64.deb
```

**Install Naemon**

```bash
sudo dpkg -i libnaemon*.deb naemon*.deb
```

**Install Nagios plugins**

```bash
sudo apt-get install nagios-plugins
```

**Change path to Nagios plugins**

```bash
sudo vi /etc/naemon/resource.cfg
```
find `$USER1$=/usr/lib/naemon/plugins`

replace with `$USER1$=/usr/lib/nagios/plugins`

**Restart services**

```bash
sudo service naemon restart
sudo service apache2 restart
```

### Ubuntu Server 12.04 Precise Pangolin

> [!NOTE]
> The Naemon repositories for Ubuntu 12.04 are no longer maintained. The archive holds Naemon 1.0.6 as the last release for Ubuntu 12.04. Download the packages from the archive and install them manually.

**Install dependencies**

```bash
sudo apt-get install bsd-mailx apache2 libmysqlclient18 libapache2-mod-fcgid libfontconfig1 libgd2-xpm libjpeg62 libxpm4 xvfb
```

**Download Naemon 1.0.6**

```bash
cd ~/
mkdir naemon
cd naemon/
wget http://labs.consol.de/naemon/release/v1.0.6/ubuntu12.04/amd64/libnaemon_1.0.6_ubuntu12.04_amd64.deb
wget http://labs.consol.de/naemon/release/v1.0.6/ubuntu12.04/amd64/naemon-core-dbg_1.0.6_ubuntu12.04_amd64.deb
wget http://labs.consol.de/naemon/release/v1.0.6/ubuntu12.04/amd64/naemon-core_1.0.6_ubuntu12.04_amd64.deb
wget http://labs.consol.de/naemon/release/v1.0.6/ubuntu12.04/amd64/naemon-dev_1.0.6_ubuntu12.04_amd64.deb
wget http://labs.consol.de/naemon/release/v1.0.6/ubuntu12.04/amd64/naemon-livestatus_1.0.6_ubuntu12.04_amd64.deb
wget http://labs.consol.de/naemon/release/v1.0.6/ubuntu12.04/amd64/naemon-thruk_1.0.6_ubuntu12.04_amd64.deb
wget http://labs.consol.de/naemon/release/v1.0.6/ubuntu12.04/amd64/naemon-tools_1.0.6_ubuntu12.04_amd64.deb
wget http://labs.consol.de/naemon/release/v1.0.6/ubuntu12.04/amd64/naemon_1.0.6_ubuntu12.04_amd64.deb
```

**Install Naemon**

```bash
sudo dpkg -i libnaemon*.deb naemon*.deb
```

**Install Nagios plugins**

```bash
sudo apt-get install nagios-plugins
```

**Change path to Nagios plugins**

```
sudo vi /etc/naemon/resource.cfg
```

find `$USER1$=/usr/lib/naemon/plugins`

replace with `$USER1$=/usr/lib/nagios/plugins`

**Restart services**

```bash
sudo service naemon restart
sudo service apache2 restart
```

### Ubuntu Server 10.04 Lucid Lynx

> [!NOTE]
> The Naemon repositories for Ubuntu 10.04 are no longer maintained. The archive holds Naemon 1.0.3 as the last release for Ubuntu 10.04. Download the packages from the archive and install them manually.

**Install dependencies**

```bash
sudo apt-get install bsd-mailx apache2 libapache2-mod-fcgid libfontconfig1 libgd2-xpm libjpeg62 libmysqlclient16 libxpm4 xvfb
```

**Download Naemon 1.0.3**

```bash
cd ~/
mkdir naemon
cd naemon/
wget http://labs.consol.de/naemon/release/v1.0.3/ubuntu10.04/amd64/libnaemon_1.0.3_ubuntu10.04_amd64.deb
wget http://labs.consol.de/naemon/release/v1.0.3/ubuntu10.04/amd64/naemon-core-dbg_1.0.3_ubuntu10.04_amd64.deb
wget http://labs.consol.de/naemon/release/v1.0.3/ubuntu10.04/amd64/naemon-core_1.0.3_ubuntu10.04_amd64.deb
wget http://labs.consol.de/naemon/release/v1.0.3/ubuntu10.04/amd64/naemon-dev_1.0.3_ubuntu10.04_amd64.deb
wget http://labs.consol.de/naemon/release/v1.0.3/ubuntu10.04/amd64/naemon-livestatus_1.0.3_ubuntu10.04_amd64.deb
wget http://labs.consol.de/naemon/release/v1.0.3/ubuntu10.04/amd64/naemon-thruk-libs_1.0.3_ubuntu10.04_amd64.deb
wget http://labs.consol.de/naemon/release/v1.0.3/ubuntu10.04/amd64/naemon-thruk-reporting_1.0.3_ubuntu10.04_amd64.deb
wget http://labs.consol.de/naemon/release/v1.0.3/ubuntu10.04/amd64/naemon-thruk_1.0.3_ubuntu10.04_amd64.deb
wget http://labs.consol.de/naemon/release/v1.0.3/ubuntu10.04/amd64/naemon-tools_1.0.3_ubuntu10.04_amd64.deb
wget http://labs.consol.de/naemon/release/v1.0.3/ubuntu10.04/amd64/naemon_1.0.3_ubuntu10.04_amd64.deb
```

**Install Naemon**

```bash
sudo dpkg -i libnaemon*.deb naemon*.deb
```

**Install Nagios plugins**

```bash
sudo apt-get install nagios-plugins
```

**Change path to Nagios plugins**

```bash
sudo vi /etc/naemon/resource.cfg
```

find `$USER1$=/usr/lib/naemon/plugins`

replace with `$USER1$=/usr/lib/nagios/plugins`

**Restart services**

```bash
sudo service naemon restart
sudo service apache2 restart
```

## Change default password for Thruk

It's most important to change your password to protect your site for unauthorized access

```
sudo htpasswd /etc/naemon/htpasswd admin
```

## Login to the Web Interface

You should now be able to access the Naemon web interface at the URL below.  You'll be prompted for the username admin and password you specified earlier or admin if you did not change your password.

```
http://localhost/naemon/
```
