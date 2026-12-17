# Deployment

## Target

| | |
| --- | --- |
| Server | Metanet (Plesk) |
| Checkout | `$DEPLOY_PATH` on the server (Plesk chroot, `~` is `/`) |
| Document root | `<domain>/public` |
| PHP | shell binary from `DEPLOY_PHP` in `.env.deploy` (PHP 8.4, e.g. `/opt/php84/bin/php`; plain `php` there is 8.2) |

Values (host, port, path): ask the maintainer.

## Deploy

```bash
cp .env.deploy.example .env.deploy   # once, fill in the values
./deploy.sh          # newest release tag (v*)
./deploy.sh v1.2.0   # a given release tag
```

What happens: `deploy.sh` takes the newest `v*` tag (or the one given),
checks that it exists on `origin`, builds `public/build` from that tag (not
from the working tree) and uploads it with rsync, then connects to the server
over SSH. `_deploy.sh` checks for a clean working tree, fetches the tags,
checks the tag out (detached), and runs Composer, migrations and
`optimize:clear`. `main` is never deployed: what is not released does not go
live.

## Rollback

Deploy the older release tag: `./deploy.sh <older tag>`. Never change files
on the server: the next deploy aborts on a dirty working tree.

A rollback does not undo migrations. If the older release does not work with
the newer database schema, fix forward with a new patch release. If a
migration really has to be undone, do it deliberately and before you deploy
the older tag: `migrate:rollback` needs the migration files of the newer
release.

## When the deploy aborts

- "no release tag (v*) found": make a release first (e.g. `v0.1.0`) and push
  the tag.
- "tag … not found on origin": the tag is missing on GitHub or misspelt; push
  it or check `git tag --list 'v*'`.
- "… is PHP x.y, composer.json needs ^8.4": `DEPLOY_PHP` in `.env.deploy` points to
  an older PHP; set it to the 8.4 binary of the shell.
- "uncommitted changes …": on the server run `git status`, find out where the
  change came from, then `git checkout -- <file>`.
- Permission denied (publickey) towards GitHub: run `ssh -T git@github-<alias>`
  on the server; is the deploy key still on GitHub?
