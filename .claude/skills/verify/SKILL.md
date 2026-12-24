---
name: verify
description: Checks a Musaarr change in the running app, against the repo's fake Lidarr and fake Plex, not only with the tests. Use before every code commit, before opening or pushing a PR, and whenever someone asks to verify a change, try it for real or confirm that it works.
---

# Verify a Musaarr change

The point is to see the change work. The repo can serve the whole app against a fake Lidarr, a fake Plex and a fake plex.tv, so nothing here needs a real server. Never verify against someone's own Lidarr, Plex or Prowlarr: a request there starts a real download.

## 1. Quick checks (under 30 s, run them in parallel)

```sh
go vet ./...
go test ./...                                    # CI adds -race
node --test test/shop3d/*.test.mjs
for f in web/*.js; do node --check "$f"; done    # no Go test runs these files
```

**On Windows, `go test` fails by the dozen** ("sync …: Access is denied"): Musaarr syncs its data folder, which Windows refuses, so the app cannot save there either. Build for Linux and run in WSL, which needs no Go of its own:

```sh
GOOS=linux GOARCH=amd64 CGO_ENABLED=0 go test -c -o musaarr.test .
wsl -- ./musaarr.test -test.timeout 3m
```

## 2. The first run, in Chromium

```sh
npm install --no-save --no-package-lock playwright@1.63.0 && npx playwright install chromium
E2E_SHOTS=shots node --test test/e2e/*.test.mjs
```

It walks from the sign-up to the app, in English on a computer and in French on a dark phone. Look at the screenshots in `shots/`. This script does not run on Windows; use step 3 there.

## 3. Drive the app yourself

```sh
go test -c -o musaarr.test .    # on Windows, the Linux build above
MUSAARR_E2E_ADDR=127.0.0.1:18190 ./musaarr.test -test.run '^TestWizardServer$' -test.v -test.timeout 6m
```

On Windows, start it with `wsl -- bash -c "MUSAARR_E2E_ADDR=127.0.0.1:18190 ./musaarr.test -test.run '^TestWizardServer\$' -test.v -test.timeout 6m"`; a Windows browser reaches the same address.

It prints `e2e lidarr=… plex=… control=…` and serves a fresh install for five minutes. In a browser at `http://127.0.0.1:18190`:

1. Create the admin account (any name, a password of 8 characters or more).
2. Give the printed Lidarr address and the key `secret-key`, press Test, then save the choices.
3. Open `/`: the search, the record shop and the library are there. The fake Lidarr answers only the setup calls: a search says that Lidarr's metadata server does not answer, and that is expected here.

`curl -X POST <control>/stop` ends it.

## 4. Look at what changed

| Change | Check |
|---|---|
| A screen or a style | The page at 390 and 1440 px, light and dark, with no console error; `DESIGN.md` for the rules |
| A text | `web/i18n/fr.json` and `web/i18n/en.json`, both on screen |
| The 3D shop | Enter the shop, then "browse the racks without 3D" |
| A Lidarr, Plex or Prowlarr call | A Go test that uses `newFake` (`fake_test.go`) with the real answer's shape |
| The image or the release | `docker build -t musaarr .` |

## 5. Report

Say what you ran and saw, with a screenshot, then what you could not check and why. Do not commit `musaarr.test` or `shots/`. If a command here no longer works, fix this file in the same PR.
