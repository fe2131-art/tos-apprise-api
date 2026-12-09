# Apprise API for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[Apprise API](https://github.com/caronc/apprise-api)
— a unified notification gateway with a web UI —
for TerraMaster NAS devices running TOS 7.0+.

Single container; saved configurations, attachments
and plugins stay in the app folder, no external
database. Authentication is enabled: sign in as
admin with the generated password in
`config/.password` in the data folder. Packaged from
the official Docker Hub image, `caronc/apprise:2.4.0`
(amd64 + arm64).

## License

Apprise API is released under the **MIT** license;
see `upstream-LICENSE.txt`.

## First run

WARNING: saved notification URLs contain tokens and
secrets, and it serves plain HTTP, so use it only on
a trusted LAN and never expose it to the internet.
The first download is about 102 MB.

## Package contents

The submitted package
(`apprise-api-fe2131art.tar.gz`, one per
architecture) contains `config.ini`,
`docker-compose.yml`,
`apprise-api-fe2131art.lang` and
`apprise-api-fe2131art.svg`. Run
`python3 build_packages.py` to rebuild both
architecture archives deterministically into
`dist/`; the rebuild is byte-identical to the
submitted packages.
