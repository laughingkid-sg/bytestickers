# Sticker Copy

A simple sticker gallery with search and favorites. Click a sticker to copy its
link, then paste it into Slack and send.

Slack doesn't support Lark (飞书)-style stickers directly. This workaround copies
a tiny link (`.`) to the sticker image URL. Paste it into Slack's message composer
and send; with link previews enabled, Slack can display the image like a sticker.

Sticker images are hosted separately and are not included in this repository.
The gallery loads them from the `sticker-list-url` meta tag in `index.html`.

## Run locally

No build step or dependencies are required. With Python 3 installed, run:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [localhost:8000](http://localhost:8000).

## Deploy

The site runs on cPanel from a clone in `~/repositories/stickers`, which has no
GitHub remote. To publish, update that clone on the server:

```sh
cd ~/repositories/stickers && git pull --ff-only https://github.com/laughingkid-sg/bytestickers.git main
```

Then choose **Deploy HEAD Commit** in cPanel's Git Version Control.
[`.cpanel.yml`](.cpanel.yml) copies the files into the web folder.

### Only through Cloudflare

The web folder refuses requests that did not come through Cloudflare. A
Cloudflare rule adds the `X-Origin-Secret` request header, and rules at the top
of `.htaccess` answer 403 without the right value.

Those rules hold a secret, so they are not in this repository. They are kept on
the server in `~/.cf-origin-block.htaccess`, and each deploy puts that file in
front of [`.htaccess`](.htaccess). Without the file, the deploy leaves the site
open to direct requests.

When you change things:

- Edit site rules in this repository, not in the web folder: a deploy replaces
  the web folder's `.htaccess`.
- For a new secret, update the Cloudflare rule and
  `~/.cf-origin-block.htaccess`, then deploy. Other sites that share the secret
  need the same change. The site answers 403 while the two differ.
- For a new host name, add it to the Cloudflare rule before serving it from
  this folder.
