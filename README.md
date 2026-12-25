# Sticker Copy

A static page at https://stickers.agentxlaunch.com. Click a sticker, then paste into
Slack's normal rich-text composer and send. The clipboard contains a link with `.` as
its text.

The stickers live in the `byte-stickers` folder in FileDrive. The page reads the list when it
opens, from the address in the `sticker-list-url` meta tag in `index.html`, so uploading
or deleting a sticker there needs no change here. The folder must have **Allow listing**
turned on.

## Deploy

The server has a cPanel Git repository for this project. Push to it, then deploy:
cPanel → **Git Version Control** → **Manage** → **Pull or Deploy** → **Deploy HEAD
Commit**. `.cpanel.yml` lists what gets published.

[Slack link preview help](https://slack.com/help/articles/204399343-Share-links-and-set-preview-preferences)
