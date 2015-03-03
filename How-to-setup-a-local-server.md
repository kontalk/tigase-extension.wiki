**WARNING** this tutorial is NOT for newbies. Linux system administrator skills are required. Also, it takes for granted concepts like GPG keys and SSL certificates, which are assumed to be known by the reader.

## Introduction ##

This tutorial will help you setup a working instance of a Kontalk XMPP server. You can use it for your own purposes or you can link to the kontalk.net network (please refer to the [[Join]] page for that).

## Dependencies ##

* MySQL server >= 5.x
* GPGPME >= 1.4
* JDK >= 1.7
* everything else Tigase needs :)

## Download sources ##

You can download source code directly from git repository:

```shell
git clone https://github.com/kontalk/tigase-server.git
git clone https://github.com/kontalk/gnupg-for-java.git
git clone https://github.com/kontalk/tigase-extension.git
```

Run the following command for each one of the repository, respecting the above order:

```shell
mvn install
```

## Create database ##

The standard procedure for installing the Tigase database schema can be used, however you also have to run the scripts `data/registration.sql` if you plan to support registration and `data/push.sql` if you plan to support push notifications.

## Create GPG key ##

Create a GPG key for both signing and encrypting, and remove its passphrase after creating it. Take note of the key fingerprint, you will need it.
I strongly suggest to create a local keychain instead of using the one in your home directory. However, if you created a user just for Kontalk, you might want to use the user's default keychain in `~/.gnupg`.
The GNUPGHOME variable can be configured in a script later.

## Create SSL certificate ##

Create a SSL certificate which will be used for STARTTLS. You can generate a self-signed certificate or request one from a CA. Save the private key and certificate chain in PEM format and concatenate it together:

```shell
cat certificate.pem privatekey.pem >hostname.pem
```

The name of the file must match the host name you will use as the XMPP host for your server.

## Configuration ##

A default configuration file can be found in `etc/init.properties`. Things you need to modify:

* `sess-man/plugins-conf/fingerprint` - fingerprint of your newly created GPG key
* `sess-man/plugins-conf/network-domain` - your network name (WARNING: this is not the host name!)
* `sess-man/plugins-conf/kontalk\:jabber\:iq\:register/provider` - registration provider (see section *Registration*)
* `c2s/clientCertCA` - path to the PEM trusted certificate chain for client authentication
* `--virt-hosts` - host name of the XMPP service
* Various `db-uri` parameters all pointing to the same database

## Registration ##

Registration is already enabled in the configuration template, but you need to choose a provider. It can be configured in `sess-man/plugins-conf/kontalk\:jabber\:iq\:register/provider`. Available providers are:

* `NexmoSMSProvider` - uses [Nexmo](https://nexmo.com/) to manually send SMS messages
* `NexmoVerifyProvider.java` uses [Nexmo](https://nexmo.com/) verification API
* `AndroidEmulatorProvider` - uses adb to send SMS messages to an emulator

Configuration parameters for the Nexmo provider are already in the configuration template. For the Android emulator provider, you need to configure a new parameter `device` (you may rename the username parameter and remove the password) with the emulator device ID (e.g. device-5554).

To disable registration (which makes your server pretty much useless), remove:

```
+kontalk:jabber:iq:register
```

from the `--sm-plugins` directive.

## Push notifications ##

First of all, enable push support in the server by adding:

```
+kontalk:push:legacy
```

to `--sm-plugins` (it should already be there).

Edit the `push/gcm-projectid` parameter with the Google developer console project ID and `push/gcm-apikey` with the API key.

To disable GCM support, remove all `push/` lines, `--comp-name-1`, `--comp-class-1` and the push plugin in `--sm-plugins`.

## File upload support ##

The file upload component (already activated in the configuration template using `KontalkLegacyFileUploadComponent`) will be using the Fileserver component.

Clone the Fileserver repository:

```
git clone https://github.com/kontalk/fileserver.git
```

Edit fileserver.conf and set the `host` and `network` parameters with the same value of the domain name you chose as the virtual host for Tigase. Edit also the `fingerprint` parameters with the fingerprint of the server PGP key used in Tigase.
For more information on the other parameters, have a look at the [old wiki page](https://github.com/kontalk/xmppserver/wiki/How-to-setup-a-local-server#file-server).

## Before first start ##

The first start requires some manual operations, namely you need to create symlinks for some dependencies.

Starting from `tigase-server` working directory:

> **TODO** base everything on the stable releases now that 7.0.0 is out

```shell
cd jars
ln -s ~/.m2/repository/org/kontalk/tigase-extension/0.0.1-SNAPSHOT/tigase-extension-0.0.1-SNAPSHOT.jar
ln -s ~/.m2/repository/tigase/tigase-server/7.0.0-SNAPSHOT/tigase-server-7.0.0-SNAPSHOT.jar
ln -s ~/.m2/repository/tigase/tigase-utils/3.4.4-SNAPSHOT/tigase-utils-3.4.4-SNAPSHOT.jar
ln -s ~/.m2/repository/org/gnupg/gnupg-for-java/0.2-pre-SNAPSHOT/gnupg-for-java-0.2-pre-SNAPSHOT.jar
ln -s ../../tigase-extension/lib/nexmo-sdk.jar
ln -s ../../tigase-extension/lib/gcm-server.jar
```

The last two commands are needed only if you enabled registration with Nexmo and push notifications.

Edit JAVA_OPTIONS in `etc/tigase.conf` by adding this at the end:

```
-Djava.library.path=~/.m2/repository/org/gnupg/gnupg-for-java/0.2-pre-SNAPSHOT
```

If you chose not to use the standard GnuPG keychain path, you can configure it in the same file as well by adding a line for its environment variable `GNUPGHOME`.

For other environment variables needed to Tigase please refer to Tigase documentation.

## Running ##

Position your shell in the `tigase-server` directory and run:

```shell
scripts/tigase.sh start etc/tigase.conf
```

Tigase will fork in the background and start logging in the `logs` directory.