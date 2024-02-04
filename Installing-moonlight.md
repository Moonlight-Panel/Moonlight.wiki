## Requirements

There are two ways how you can install moonlight. One way is through the official installer, the other way is doing it manually.
Before you go and start installing moonlight please make sure to meet following requirements.

* Ubuntu/Debian Linux Server
* 2 Cores
* Minimum 1GB of RAM
* Minimum 20GB of Diskspace
* Virtualisation support (with supports docker) (p.e KVM)

## Installation method: Installer

In order to use the installer make sure that basic packages like `curl` and `bash` are installed.
So start the installer just execute the following command:

```bash
curl https://install.moonlightpanel.xyz/installer > install.sh; bash install.sh
```

The installer will guide you through the installation. Please keep in mind following points:

* If docker is not found, let the installer install it. It is required. The option to deny this is only for advanced use
* If you want to install the panel, select moonlight panel not something else
* The app url is the url through which the your panel instance will be accessible from the internet. If you have a domain, enter it here. If not just press enter to use the ip. Do **not** use https in the app url unless you know what you are doing. Moonlight needs some extra steps to setup https so for the first run its better to go with http. You are able change the app url later on
* If you dont have a mysql database, use moonlights integrated one by selecting it in the installer
* Do **not** just exit the installation while its running, this may result in bugged states of moonlight
* If the installer exists with "Saving config." the installer has finished and your instance should be ready in a few seconds
* Select canary if you want to use https

## Installation method: Manual


**THIS SECTION IS INCOMPLETE**


To install moonlight manually, follow all steps listed below and read the description for the commands.

1. Installing docker

First, you need to install docker, as moonlight needs docker to deploy itself. For most systems the following install script will work:
```bash
curl -sSL https://get.docker.com/ | CHANNEL=stable bash
```

2. Creating the volume

In order for moonlight to save data persistent, you need to create a volume. You can do that using the following command

```bash
docker volume create moonlight
```

3. Integrated mysql (optional)

If you want to use your own mysql server, skip this step.
If you dont want to setup a mysql server for yourself, you can use a mysql container
