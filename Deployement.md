# Prerequisites
* An Linux server setup, I'll take Ubuntu 18.04 in documentation.
    * Initial server setup tutorial : https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-18-04
    * Nginx setup tutorial : https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-ubuntu-18-04
* A domain name pointed at your server's public IP. I'll use the oSoc domain name `api.rmlio.osoc.be` in this documentation.

***

# 1. Installing Node.js
Let’s begin by installing the latest LTS release of Node.js, using the [NodeSource](https://github.com/nodesource/distributions) package archives.

```
# Using Ubuntu
curl -sL https://deb.nodesource.com/setup_12.x | sudo -E bash -
sudo apt-get install -y nodejs
```