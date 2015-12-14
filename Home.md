# Debian/Ubuntu
### OpenSSL: X509: support CA alternate chains
You can stop using weak 1024bit RSA root CAs.
* Debian 8 "jessie": [ca-alt-chains.patch](https://gist.github.com/h-yamamo/adf44638a1a04b8e86ea)
* Ubuntu 14.04 LTS "trusty": [ca-alt-chains.patch](https://gist.github.com/h-yamamo/8f17f3a5a62b083bf3c8)

Reference: [Debian openssl-devel ML](https://lists.alioth.debian.org/pipermail/pkg-openssl-devel/2015-July/004537.html)

# Linux
### Improvement of sound module for Allwinner SoCs
Support SoCs are A10, A10s, A13, R8 and A20.
* linux-4.4(rc) : [sun4i-codec.c](https://gist.github.com/h-yamamo/72ef520058b7971ff02d)

For details, see comments of the link destination.
