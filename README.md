# Sticker Copy

A simple sticker gallery with search and favorites. Click a sticker to copy its
link, then paste it into Slack and send.

Sticker images are hosted separately and are not included in this repository.
The gallery loads them from the `sticker-list-url` meta tag in `index.html`.

## Run locally

No build step or dependencies are required. With Python 3 installed, run:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [localhost:8000](http://localhost:8000).
