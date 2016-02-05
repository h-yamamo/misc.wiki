# Debian/Ubuntu
### OpenSSL: X509: support CA alternate chains
You can stop using weak 1024bit RSA root CAs.
* Debian 8 "jessie": [ca-alt-chains.patch](https://gist.github.com/h-yamamo/adf44638a1a04b8e86ea)
* Ubuntu 14.04 LTS "trusty": [ca-alt-chains.patch](https://gist.github.com/h-yamamo/8f17f3a5a62b083bf3c8)

Reference: [Debian openssl-devel ML](https://lists.alioth.debian.org/pipermail/pkg-openssl-devel/2015-July/004537.html)

### OpenSSL: support Camellia-GCM cipher suites (RFC 6367)
* Debian 8 "jessie": [camellia-gcm.patch](https://gist.github.com/h-yamamo/bd9a09aee70b693f7c2d)
* Ubuntu 14.04 LTS "trusty": [camellia-gcm.patch](https://gist.github.com/h-yamamo/e11645ab9698f976c0b6)

These patches require the preceding openssl-chacha20poly1305 patches. See comments of the link destination.

# Linux
### Improvement of sound module for Allwinner SoCs
Support SoCs are A10, A10s, A13, R8 and A20.
* linux-4.4 : [sun4i-codec.c](https://gist.github.com/h-yamamo/72ef520058b7971ff02d)

For details, see comments of the link destination.

### Display block count of eMMC/SD card for linux 4.x
Official kernel does not display accurate block count - only GB/MB size.
This patch display block count like HDD or USB storage.
* linux-4.4 : [mmc-blockcount.patch](https://gist.github.com/h-yamamo/ae8aad83cad2f8b6e119)
