# Deploy script for mtg

Simple deploy script for [mtg](https://github.com/9seconds/mtg), an MTProto proxy for Telegram.

## Server setup

```bash
apt-get install -y docker.io
```

## Deploy

Run everything below locally.
First, generate a secret and save it somewhere safe, like a password manager.
The secret encodes the fake-TLS domain that makes proxy traffic look like HTTPS to that domain:

```bash
docker run --rm nineseconds/mtg:2.2.8 generate-secret --hex dzen.ru
```

Then deploy. The script pulls the mtg image on the server and starts the container. It will prompt for the secret:

```bash
./deploy myserver.com:443
```
