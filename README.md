# zapp CLI

`zapp` installs and updates self-hosted Zapp on a Linux server. This repository holds the downloads.

## What the server needs

- Linux on x86_64 or aarch64
- Docker with the Compose plugin
- [Cosign](https://docs.sigstore.dev/) 2.6.1 on `PATH`
- A Zapp license key, your own S3-compatible bucket, and a domain with HTTPS in front of `127.0.0.1:8080`

## Install

```sh
VERSION=v0.1.1
FILE=zapp-$VERSION-$(uname -m)-unknown-linux-musl
URL=https://github.com/usezapp/zapp-cli-releases/releases/download/zapp-cli-$VERSION

curl -fsSLO $URL/$FILE.tar.gz
curl -fsSLO $URL/SHA256SUMS
curl -fsSLO $URL/SHA256SUMS.sig
curl -fsSLO https://raw.githubusercontent.com/usezapp/zapp-cli-releases/main/cosign.pub

cosign verify-blob --new-bundle-format=false --key cosign.pub --signature SHA256SUMS.sig SHA256SUMS
sha256sum -c --ignore-missing SHA256SUMS

tar xzf $FILE.tar.gz
sudo install -m 755 $FILE/zapp /usr/local/bin/zapp
zapp version
```

`cosign` must print `Verified OK` and `sha256sum` must print `OK`. If either fails, do not install the file.

## First install

```sh
zapp activate
zapp setup --up
```

`setup` asks for your web address, S3 bucket and sign-in method, checks the image signature, and starts Zapp on
`127.0.0.1:8080`. Point your HTTPS reverse proxy there. Keep the `./zapp` folder: its `.env` holds your secrets.

## Update

```sh
zapp update
```

This backs up the bundled database, checks the signature of the new image, and restarts Zapp. If the new version does
not become ready, the previous one is started again. With your own PostgreSQL, make the backup yourself first.
