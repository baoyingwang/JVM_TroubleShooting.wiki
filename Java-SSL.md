# Status - under construction
# Introduction

# prepare some self-signed cert for practice

# what's cert/pki/X509, and how can I use it?

TLS(previously SSL) is used to encrypt the message transmission. See:  https://en.wikipedia.org/wiki/Transport_Layer_Security
If you don't anyone else to see your traffic, you need TLS.

Several roles
1. CA - who issue the certificate
2. The application server(who listen) - setup: own the key, send cert request to CA and get signed certificate from CA; runtime: send the signed cert to client for identify verification.
3. The application client - add CA's certificate to trust list, and then when the server sends the signed cert to client, the client will verify that with the trust list.

See [X509 certificate](https://en.wikipedia.org/wiki/X.509) to know more about certificates

The TLS handshake with diagram

(![TLS handshake - one way](http://docs.oracle.com/cd/E25054_01/core.1111/e10105/img/ssl_hello.gif)
Linked from http://docs.oracle.com/cd/E25054_01/core.1111/e10105/img/ssl_hello.gif directly.
See explanation: https://en.wikipedia.org/wiki/Transport_Layer_Security#Basic_TLS_handshake

note: as an extension, it support two way authentication, see https://en.wikipedia.org/wiki/Transport_Layer_Security#Client-authenticated_TLS_handshake


# Practice
* how to setup for a general java app
* how to setup vertx tcp SSL http://vertx.io/docs/vertx-core/java/#ssl
* how to setup Apache, Tomcat, others?

# Trouble Shooting
- add logging

# Appendix - useful commands