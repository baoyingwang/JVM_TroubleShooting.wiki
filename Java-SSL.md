# Status - under construction

# Introduction

This page will provide
1. an introduction on certificates
2. how to setup the certificate for java server, and java client
3. trouble shooting for SSL related issue

# what's cert, and how can I use it?

TLS(previously SSL) is used to encrypt the message transmission. See:  https://en.wikipedia.org/wiki/Transport_Layer_Security
If you don't anyone else to see your traffic, TLS is required.

Several roles
1. CA - who issue the certificate
2. The application server(who listen) - setup: own the key, send cert request to CA and get signed certificate(with specific FQDN list as [SAN](https://www.digicert.com/subject-alternative-name.htm)) from CA; runtime: send the signed cert to client for identify verification.
3. The application client - add CA's certificate to trust list, and then when the server sends the signed cert to client, the client will verify that with the trust list.

See [X509 certificate](https://en.wikipedia.org/wiki/X.509) to know more about certificates

note: for client, JRE has embedded many known CA. You can check the JRE_HOME/lib/security/cacerts file with keytool ( keytool -list -v -keystore cacerts and default pwd:changeit)

The TLS handshake with diagram

(![TLS handshake - one way](http://docs.oracle.com/cd/E25054_01/core.1111/e10105/img/ssl_hello.gif)
Linked from http://docs.oracle.com/cd/E25054_01/core.1111/e10105/img/ssl_hello.gif directly.
See explanation: https://en.wikipedia.org/wiki/Transport_Layer_Security#Basic_TLS_handshake

note: as an extension, it support two way authentication, see https://en.wikipedia.org/wiki/Transport_Layer_Security#Client-authenticated_TLS_handshake


# Practice

## prepare some self-signed cert for practice
1. openssl is a good tool for that. It can generate key/cert request/cert/etc.refer - http://www.tldp.org/HOWTO/SSL-Certificates-HOWTO/
1. java keytool could also be used.

I personally prefer the openssl(maybe cause I am more familiar with it), although I have to import the generated file to java keystore.
With openssl output, you can setup the files to Apache easily. The java keystore files is only for Java.

Anyway, the openssl output, and the java keystore(keytool output_ can be translated each other.  Pls refer the related command usage. 

For simplicity, we will only setup one way, authentication.  Once you are familiar with one-way, the two way is straight forward.
You will get below files
1. CA files - CA cert, CA key(no such key in real life, since you will ask 3rd party vendor, e.g. Symantec, to sign that).
2. server side: serverkey, server cert signed by CA
3. client side: nothing, but client side will ad the CA cert to client trust list.

## how to setup for a general java app
with the prepared key/cert, you can easily setup you java client with below system env(-Denv=value)
1. javax.net.ssl.keyStore - keystore file which includes client own cert and key
1. javax.net.ssl.keyStorePassword - password of the key
1. javax.net.ssl.trustStore - keystore file which includes CA cert

See: http://stackoverflow.com/questions/5871279/java-ssl-and-cert-keystore


Java server app (-Djavax.net.ssl.trustStore is not required since not verify client with one way)
java -Djavax.net.ssl.keyStore=you_key_store -Djavax.net.ssl.keyStorePassword=key_store_pwd  yourServerMainClass

Java client app(only trustStore required for one way)
java -Djavax.net.ssl.trustStore=key_store_with_CA_cert_who_sign_svr_cert yourClientMainClass

how to generate these key store file?
1. refer the keytool command, and openssl command
1. TODO I will add some examples here.

BTW: you have to setup SSL Socket Server, and SSL Socket Client. I would strong recommend you to use vertx, which simplify our programming greatly. See next sectino about vertx ssl, and see the https://github.com/baoyingwang/LibrariesEvaluation/wiki/Vertx-TCP-saves-your-effort-greatly-to-write-a-TCP-application
http://www.java2s.com/Tutorial/Java/0490__Security/SSLSimpleServer.htm

## how to setup vertx tcp SSL http://vertx.io/docs/vertx-core/java/#ssl
* how to setup QuickFixJ SSL - see https://github.com/baoyingwang/QuickFixJTutorial/wiki/QFJ-SSL


# Us Stunnel as relay, to avoid SSL complexity in Java

```
     The stunnel program is designed to work as an SSL encryption
     wrapper between remote client and local (inetd-startable) or
     remote servers. The goal is to facilitate SSL encryption and
     authentication for non-SSL-aware programs.
```

See my another wiki for Stunnel: https://github.com/baoyingwang/LibrariesEvaluation/wiki/Tool-:-Stunnel-as-SSL-relay

# Trouble Shooting

Enable the logging, by setup -Djavax.net.debug=all or ssl
* all ： turn on all debugging
* ssl ： turn on ssl debugging
http://docs.oracle.com/javase/1.5.0/docs/guide/security/jsse/ReadDebug.html

I prefer the 'all' option. It tells everything.

# In-depth

* Which pki/3rd party should be used? Symantec?
* Limit the access privilege of the key file
* TLS(SSL) should only be used for the public network communication. Don't use that at trusted network.  So, as Server, the key/cert will be deployed at the first contact point of the service, e.g. the Apache, or the hardware switch.
* If there is problem on the TLS, get the network packets will always help. Of course, get the application log, too.
 


# Appendix - setup Apache SSL
https://www.sslshopper.com/apache-server-ssl-installation-instructions.html
```
<VirtualHost 192.168.0.1:443>
DocumentRoot /var/www/website
ServerName www.domain.com
SSLEngine on
SSLCertificateFile /etc/ssl/crt/primary.crt
SSLCertificateKeyFile /etc/ssl/crt/private.key
SSLCertificateChainFile /etc/ssl/crt/intermediate.crt
</VirtualHost> 
```

# Appendix - useful keytool commands

https://www.sslshopper.com/article-most-common-java-keytool-keystore-commands.html

# Appendix - useful openssl commands

verify whether your cert can work to connect with remote server
openssl s_client -connect <remote_ip:port>  -cert  your_cert -key your_key -CAfile  CA_which_trust_remote_server_cert.pem
https://wiki.openssl.org/index.php/Manual:S_client(1)

# Appnedix - useful tool - sslyze to check the server ciphers

use sslyze to analyze the related ciphers etc.
* sslyze_cli.exe --regular remote_ip:port
* see: https://github.com/nabla-c0d3/sslyze new repo
* see: https://github.com/iSECPartners/sslyze orignal repo.