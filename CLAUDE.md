# Deploy script for mtg

Deploy script for [mtg](https://github.com/9seconds/mtg), an MTProto proxy for Telegram.

## Project structure

- `deploy` — bash script that pulls the mtg image on the server via SSH and starts the container
- `README.md` — usage instructions

## Commits

- Use one-line conventional commits (e.g. `feat: add deploy key setup docs`)

## Style

- Use tabs in shell scripts
- Indent heredoc body one level deeper than the opening line
- Align closing heredoc delimiter with the line that opens it

## Key details

- Uses the `nineseconds/mtg` Docker image
- mtg only supports fake-TLS mode (ee-prefixed secrets with an embedded domain)
