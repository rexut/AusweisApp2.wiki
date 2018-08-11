# Welcome to my playground of the AusweisApp2!

**This is an unofficial fork** of the original source code as made and provided by _Governikus GmbH & Co. KG_ on its own major Git repository [[Governikus/AusweisApp2|https://github.com/Governikus/AusweisApp2]]. This (my) repository will be used to validate the source code for my own purposes and made changes and improvements on demand. If I feel it is necessary to send merge requests to the original authors I will do this only in conjunction with a new issue report at the original project.

# Experiences under Ubuntu 14.04.5 LTS (trusty)

## Install Qt 5.9

* https://askubuntu.com/a/657293
* https://launchpad.net/~beineri
  * https://launchpad.net/~beineri/+archive/ubuntu/opt-qt596-trusty

```
sudo add-apt-repository ppa:beineri/opt-qt596-trusty
sudo apt-get update
```
```
sudo apt-get install qt59-meta-minimal
sudo apt-get install qt59connectivity
sudo apt-get install qt59websockets
sudo apt-get install qt59svg
sudo apt-get install qt59doc
sudo apt-get install qt59creator
```

## Install OpenSSL 1.1.0

* https://talk.plesk.com/threads/upgrade-openssl-by-vendor.345412/#post-836523
* https://launchpad.net/~ondrej
  * https://launchpad.net/~ondrej/+archive/ubuntu/nginx

```
sudo add-apt-repository ppa:ondrej/nginx
sudo apt-get update
sudo apt-get upgrade
```
```
sudo apt-get install libssl-dev
sudo apt-get install libssl-doc
```
