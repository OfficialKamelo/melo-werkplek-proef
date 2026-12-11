# Melo Werkplek proof

A small test by Kamelo. It checks that a [Tinfoil Container](https://docs.tinfoil.sh/containers/overview) can reach the outside world (mail and web hosts) from inside a secure enclave.

- `GET /gezond` returns `{"ok": true}`.
- `GET /proef` tries a few public hosts and reports which ones it reaches, the CPU count, the memory and the country of the outgoing address.

There are no secrets and no user data in this container. The full code is in `tinfoil-config.yml`.
