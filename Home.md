# Debian/Ubuntu
### GRUB Legacy: Support over 2 TiB disk and GPT
* Debian 13 "trixie" _(not followed the latest updates yet)_

[How to patch and build grub package](https://gist.github.com/h-yamamo/3556e57415541235f9c7c37a90642079)

### json-c: Improve performance and robustness include CVE-2020-12762
* Debian 9 "stretch" - Debian 13 "trixie" and Ubuntu 16.04 LTS "xenial" - Ubuntu 26.04 LTS "resolute"

[How to patch and build json-c package](https://gist.github.com/h-yamamo/61161ea78f3bb7761e508ca531c7ffff)

### GnuTLS: support TLS 1.3 Camellia-GCM cipher suites (private)
* Debian 10 "buster" - Debian 13 "trixie" and Ubuntu 20.04 LTS "focal" - Ubuntu 26.04 LTS "resolute"

[How to patch and build gnutls28 package](https://gist.github.com/h-yamamo/c087742f8ee0a39096a0bfb62a4a5abe)

### rsh-redone: Support encryption with X25519 and ChaCha20-Poly1305
Easier cryptographic communication than ssh.
* Debian 9 "stretch" - Debian 12 "bookworm" and Ubuntu 16.04 LTS "xenial" - Ubuntu 24.04 LTS "noble" : [how to build](https://gist.github.com/h-yamamo/e4abe8d81f996960b77fcf5a966742b0)

### OpenSSL: X509: support CA alternate chains _(obsolete)_
You can stop using weak 1024bit RSA root CAs.
* Debian 8 "jessie": [ca-alt-chains.patch](https://gist.github.com/h-yamamo/adf44638a1a04b8e86ea) ***
* Ubuntu 14.04 LTS "trusty": [ca-alt-chains.patch](https://gist.github.com/h-yamamo/8f17f3a5a62b083bf3c8) **

References: [Debian openssl-devel ML 1](https://lists.alioth.debian.org/pipermail/pkg-openssl-devel/2015-July/004537.html)
, [2](https://lists.alioth.debian.org/pipermail/pkg-openssl-devel/2016-February/004696.html)

*** Fixed with openssl 1.0.1t-1+deb8u2, so no longer needed.

** Fixed in Ubuntu 14.04 LTS and Ubuntu 12.04 LTS, so no longer needed.

### OpenSSL: support Camellia-GCM cipher suites (RFC 6367)
* Debian 8 "jessie": [camellia-gcm.patch](https://gist.github.com/h-yamamo/bd9a09aee70b693f7c2d)
(for openssl 1.0.1k), [camellia-gcm.patch](https://gist.github.com/h-yamamo/c852914a95556e784ced1d56c7b8cb2c) (for openssl 1.0.1t), [camellia-gcm.patch](https://gist.github.com/h-yamamo/27241d8d96966317adce6b83e6a3bdfd) (for openssl 1.0.2j) _(not maintained)_
* Ubuntu 14.04 LTS "trusty": [camellia-gcm.patch](https://gist.github.com/h-yamamo/e11645ab9698f976c0b6) _(not maintained)_
* Ubuntu 16.04 LTS "xenial": [camellia-gcm.patch](https://gist.github.com/h-yamamo/7a9d34b7152883711b4cefb6dd43f916) _(not maintained)_

These patches require the preceding openssl-chacha20poly1305 patches. See comments of the link destination.

In order to easily build, packing of patches (chacha20-poly1305, camellia-gcm, curve25519, curve448, equal-preference-group, EVP_AEAD API) are provided.
* Debian 8 "jessie": [for openssl 1.0.2 package](https://gist.github.com/h-yamamo/474f5cb1e0d93638027785f57b4b7ea1) _(not maintained)_
* Debian 9 "stretch": [for openssl1.0 package](https://gist.github.com/h-yamamo/474f5cb1e0d93638027785f57b4b7ea1)
/ [(included X448)](https://gist.github.com/h-yamamo/aea11d6cdcb0bb93a499d4846d2dd202) _(not maintained)_
* Ubuntu 16.04 LTS "xenial": [for openssl 1.0.2 package](https://gist.github.com/h-yamamo/474f5cb1e0d93638027785f57b4b7ea1) / [(included X448)](https://gist.github.com/h-yamamo/aea11d6cdcb0bb93a499d4846d2dd202) _(not maintained)_
* Ubuntu 18.04 LTS "bionic": [for openssl1.0 package (included X448)](https://gist.github.com/h-yamamo/aea11d6cdcb0bb93a499d4846d2dd202) _(not maintained)_

The following gist for OpenSSL 1.1.x include camellia-gcm, EVP_AEAD API and curve25519, curve448 bare functions.
And TLS 1.3 camellia-gcm ciphersuites are supported for private use in OpenSSL 1.1.1 and later version.
* Debian 9 "stretch": [for openssl 1.1.0 package](https://gist.github.com/h-yamamo/157804dc9011a33afb99a3324114ee23) _(not maintained)_
* Debian 10 "buster": [for openssl 1.1.1 package](https://gist.github.com/h-yamamo/157804dc9011a33afb99a3324114ee23#debian-10-buster) _(not maintained)_
* Debian 11 "bullseye": [for openssl 1.1.1 package](https://gist.github.com/h-yamamo/157804dc9011a33afb99a3324114ee23#debian-11-bullseye)
* Debian 12 "bookworm": [for openssl 3.0 package](https://gist.github.com/h-yamamo/157804dc9011a33afb99a3324114ee23#debian-12-bookworm)
* Debian 13 "trixie": [for openssl 3.5 package](https://gist.github.com/h-yamamo/157804dc9011a33afb99a3324114ee23#debian-13-trixie)
* Ubuntu 18.04 LTS "bionic": [for openssl 1.1.1 package](https://gist.github.com/h-yamamo/157804dc9011a33afb99a3324114ee23#ubuntu-1804-lts-bionic) _(not maintained)_
* Ubuntu 20.04 LTS "focal": [for openssl 1.1.1 package](https://gist.github.com/h-yamamo/157804dc9011a33afb99a3324114ee23#ubuntu-2004-lts-focal) _(not maintained)_
* Ubuntu 22.04 LTS "jammy": [for openssl 3.0 package](https://gist.github.com/h-yamamo/157804dc9011a33afb99a3324114ee23#ubuntu-2204-lts-jammy)
* Ubuntu 24.04 LTS "noble": [for openssl 3.0 package](https://gist.github.com/h-yamamo/157804dc9011a33afb99a3324114ee23#ubuntu-2404-lts-noble)
* Ubuntu 26.04 LTS "resolute": [for openssl 3.5 package](https://gist.github.com/h-yamamo/157804dc9011a33afb99a3324114ee23#ubuntu-2604-lts-resolute)

### OpenSSL: Fix downgrade hash algorithm to SHA1 via SNI _(obsolete)_
On web server working apache2 or nginx, even though client access with TLS1.2,
the server returns SHA1 signature algorithm in ServerKeyExchange.
* Debian 8 "jessie": [tlsext-signhashalgs.patch](https://gist.github.com/h-yamamo/1273d8b957473567bfe8) (for openssl 1.0.1k) ***
* Ubuntu 14.04 LTS "trusty": [tlsext-signhashalgs.patch](https://gist.github.com/h-yamamo/b8d92f00b168e21bb661) **

References:
[openssl commit: Move signing digest out of CERT.](https://github.com/openssl/openssl/commit/d376e57d6826e56f4c922806e088a111c52f9e92)
, [RFC 5246](https://tools.ietf.org/html/rfc5246#section-7.4.1.4.1)
, [SLOTH (CVE-2015-7575)](https://www.mitls.org/pages/attacks/SLOTH)

*** Fixed with openssl 1.0.1t-1+deb8u2, so no longer needed.

** Fixed in Ubuntu 14.04 LTS and Ubuntu 12.04 LTS, so no longer needed.

### OpenSSL: support equal preference cipher suites group
* Ubuntu 16.04 LTS "xenial": [equal-preference-group.patch](https://gist.github.com/h-yamamo/62c1fc1783b74d820b1c225e7acda258) _(not maintained)_

This patch requires the preceding openssl-chacha20poly1305 patch. See comments of the link destination.
This patch is also available for Debian jessie-backports.

References:
[BoringSSL: Equal preference cipher groups](https://boringssl.googlesource.com/boringssl/+/858a88daf27975f67d9f63e18f95645be2886bfb), https://github.com/openssl/openssl/issues/541

### OpenSSL: support EVP_AEAD API
* Debian 9 "stretch": [for openssl 1.1.0 package](https://gist.github.com/h-yamamo/eb84154b24ba798b474a219027908cfc) _(not maintained)_

### OpenSSL: support X25519
* Ubuntu 16.04 LTS "xenial" and Debian 8 "jessie-backports":
[for openssl 1.0.2 package](https://gist.github.com/h-yamamo/753465ebba4f82fef17d5b41d31cc387) _(not maintained)_
* Debian 9 "stretch": [for openssl1.0 package](https://gist.github.com/h-yamamo/474f5cb1e0d93638027785f57b4b7ea1)
/ [(included X448)](https://gist.github.com/h-yamamo/aea11d6cdcb0bb93a499d4846d2dd202) _(not maintained)_
* Ubuntu 18.04 LTS "bionic": [for openssl1.0 package (included X448)](https://gist.github.com/h-yamamo/aea11d6cdcb0bb93a499d4846d2dd202) _(not maintained)_

### OpenVPN: support TLS_ECDHE_* cipher suites _(obsolete)_
* Ubuntu 16.04 LTS "xenial": [ecdh.patch](https://gist.github.com/h-yamamo/b732d808bec8f4f912d4abe7713a9a0d)

# Linux
### Improvement of sound module for Allwinner SoCs
Support SoCs are A10, A10s, A13, R8 and A20.
* linux-4.4 : [sun4i-codec.c](https://gist.github.com/h-yamamo/72ef520058b7971ff02d)
* linux-4.9 : [sun4i-codec.c](https://gist.github.com/h-yamamo/1aa5967557836e489e37c2c22c300f43)

For details, see comments of the link destination.

### Display block count of eMMC/SD card for linux 4.x
Official kernel does not display accurate block count - only GB/MB size.
This patch display block count like HDD or USB storage.
* linux-4.4 : [mmc-blockcount.patch](https://gist.github.com/h-yamamo/ae8aad83cad2f8b6e119) (available until linux 4.9.x)
* linux-4.10 : [mmc-blockcount.patch](https://gist.github.com/h-yamamo/e0f7e2d0e94337d5c30cf62cc29e9f3e)
