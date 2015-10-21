> This tutorial is deprecated and will be updated and moved into the kontalk-tigase repository soon.

**WARNING** this tutorial is NOT for newbies. Linux system administrator skills are required. Also, it takes for granted concepts like GPG keys and SSL certificates, which are assumed to be known by the reader.

## Introduction ##

This tutorial will help you setup a working instance of a Kontalk XMPP server. You can use it for your own purposes or you can link to the kontalk.net network (please refer to the [[Join]] page for that).

## Dependencies ##

* MySQL server >= 5.x
* GnuPG >= 2.1.5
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

Run the following commands first:

```shell
cd tigase-server/modules/master
mvn install
```

After successful execution of the above commands, go back up to the old path and run the following command for each one of the repositories (including tigase-server), respecting the above order:

```shell
mvn install
```

## Create database ##

The standard procedure for installing the Tigase database schema can be used, however you also have to run the script `data/network.sql` which will create a *servers* table that you will need to fill later.

There are other scripts to execute, such as `data/registration.sql` if you plan to support registration and `data/push.sql` if you plan to support push notifications.

## Create GPG key ##

Create a GPG key for both signing and encrypting, and remove its passphrase after creating it. Take note of the key fingerprint, you will need it.
I strongly suggest to create a local keychain instead of using the one in your home directory. However, if you created a user just for Kontalk, you might want to use the user's default keychain in `~/.gnupg`.
The GNUPGHOME variable can be configured in a script later.

Now go to the database and insert a row in the *servers* database with the fingerprint of the key you've just created and the XMPP service host name of your server, with the enabled field set to 1.

## Create SSL certificate ##

Create a SSL certificate which will be used for STARTTLS. You can generate a self-signed certificate or request one from a CA. Save the private key and certificate chain in PEM format and concatenate it together:

```shell
cat certificate.pem privatekey.pem >hostname.pem
```

The name of the file must match the host name you will use as the XMPP host for your server.

## Configuration ##

A default configuration file can be found in `etc/init.properties`. For general Tigase configuration, you can refer to its documentation. For Kontalk specific usage, here is a list of parameters you have to modify:

* `sess-man/plugins-conf/fingerprint` - fingerprint of your newly created GPG key
* `sess-man/plugins-conf/network-domain` - your network name (WARNING: this is not the host name!)
* `sess-man/plugins-conf/kontalk\:jabber\:iq\:register/provider` - registration provider (see section *Registration*)
* `c2s/clientCertCA` - path to the PEM trusted certificate chain for client authentication (dummy: won't be used, but it needs to be a valid list of concatenated certificate)
* Various `db-uri` parameters all pointing to the same database
* `upload/uri` - URL to your Fileserver component (see section *File upload support*)

## Registration ##

Registration is already enabled in default configuration, using the adb to send SMS messages to an Android emulator. If you want real SMS verification, you need to choose a provider. It can be configured in `sess-man/plugins-conf/kontalk\:jabber\:iq\:register/provider`. Available providers are:

* `NexmoSMSProvider` - uses [Nexmo](https://nexmo.com/) to manually send SMS messages
* `NexmoVerifyProvider.java` uses [Nexmo](https://nexmo.com/) verification API
* `AndroidEmulatorProvider` - uses adb to send SMS messages to an emulator

For providers backed by Nexmo, you need to configure two other additional parameters, namely `username` and `password` with Nexmo API key and API secret respectively.
For Nexmo verification API provider, one more parameter called `brand` should have value "Kontalk" (it will appear in the verification SMS text).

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

to `--sm-plugins`.

Then add these other parameters at the end:

```
--comp-name-2=push
--comp-class-2=org.kontalk.xmppserver.KontalkLegacyPushComponent
push/gcm-projectid=GCM-PROJECTID
push/gcm-apikey=GCM-API-KEY
push/db-uri=DB-URI
```

`push/db-uri` should be the same value as other parameters with the same name.

## File upload support ##

The file upload component (already activated in the configuration template using `KontalkLegacyFileUploadComponent`) will be using the Fileserver component.

Clone the Fileserver repository:

```
git clone https://github.com/kontalk/fileserver.git
```

The fileserver component is a very basic file uploader designed to work with a Kontalk server. Its configuration file fileserver.conf is a JSON file with C++ block comments allowed.

Edit fileserver.conf and set the `host` and `network` parameters with the same value of the domain name you chose as the virtual host for Tigase (`--virt-hosts` in Tigase configuration). Edit also the `fingerprint` parameters with the fingerprint of the PGP server key used for Tigase.

The `storage` section holds the configuration for the actual storage driver. The only available implementation is `DiskFileStorage`, accepting the path where to store uploaded files as the only parameter.

The `upload` section can be used to configure accepted MIME types (`accept_content`), max file size (`max_size`, in bytes), and the URL returned to the client after the upload. This must match an address visible to the client (`upload/uri` in Tigase configuration), because that URL will be used by clients to download the uploaded file later (that is, by the message recipient).


## Before first start ##

The first start requires some manual operations, namely you need to create symlinks for some dependencies.

Starting from `tigase-server` working directory:

```shell
cd jars
ln -s ../../tigase-extension/target/tigase-extension-1.0-alpha3-SNAPSHOT.jar
ln -s ../target/tigase-server.jar
ln -s ~/.m2/repository/tigase/tigase-utils/3.4.4/tigase-utils-3.4.4.jar
ln -s ~/.m2/repository/org/gnupg/gnupg-for-java/0.2-pre-SNAPSHOT/gnupg-for-java-0.2-pre-SNAPSHOT.jar
ln -s ~/.m2/repository/org/bouncycastle/bcpg-jdk15on/1.51/bcpg-jdk15on-1.51.jar
ln -s ~/.m2/repository/org/bouncycastle/bcpkix-jdk15on/1.51/bcpkix-jdk15on-1.51.jar
ln -s ~/.m2/repository/org/bouncycastle/bcprov-jdk15on/1.51/bcprov-jdk15on-1.51.jar
ln -s ../../tigase-extension/lib/nexmo-sdk.jar
ln -s ../../tigase-extension/lib/gcm-server.jar
```

The last two commands are needed only if you enabled registration with Nexmo and push notifications.

> **NOTE**: utf8mb4 MySQL encoding is not supported by the bundled MySQL connector in Tigase distribution. Please update it to the latest one from http://dev.mysql.com/downloads/connector/j/ and replace the current one in the jars folder.

Edit JAVA_OPTIONS in `etc/tigase.conf` by adding this at the end:

```
-Djava.library.path=~/.m2/repository/org/gnupg/gnupg-for-java/0.2-pre-SNAPSHOT
```

If you chose to not use the standard GnuPG keychain path, you can configure it in the same file as well by adding a line for its environment variable `GNUPGHOME`.

For other environment variables needed to Tigase please refer to Tigase documentation.

## Running ##

Position your shell in the `tigase-server` directory and run:

```shell
scripts/tigase.sh start etc/tigase.conf
```

Tigase will fork in the background and start logging in the `logs` directory.