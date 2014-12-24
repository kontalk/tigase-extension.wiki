> **This page is under construction.**

**WARNING** this tutorial is NOT for newbies. Linux system administrator skills are required. Also, it takes for granted concepts like GPG keys and SSL certificates, which are assumed to be known by the reader.

## Introduction ##

This tutorial will help you setup a working instance of a Kontalk XMPP server. You can use it for your own purposes or you can link to the kontalk.net network (please refer to the [[Join]] page for that).

## Dependencies ##

* MySQL server >= 5.x
* ...

## Download sources ##

You can download source code directly from git repository:
```
git clone https://github.com/kontalk/tigase-utils.git
git clone https://github.com/kontalk/tigase-server.git
git clone https://github.com/kontalk/gnupg-for-java.git
git clone https://github.com/kontalk/tigase-extension.git
```

Run the following command for each one of the repository, respecting the above order:

```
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

```
cat certificate.pem privatekey.pem >hostname.pem
```

The name of the file must match the host name you will use as the XMPP host for your server.


## Configuration ##

TODO