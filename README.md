# ReelSave Studio

**Save videos. Keep the moments.**

ReelSave Studio is a browser-based video utility with a premium black-and-gold interface. It is designed for saving local video files and attempting direct video-file URLs when browser and source-host permissions allow.

## Cloudflare Pages

This is a static HTML/CSS/JavaScript project. `index.html` is at the project root.

Recommended Cloudflare Pages Git settings:

| Setting | Value |
|---|---|
| Framework preset | None / Static HTML |
| Root directory | **Leave empty** |
| Build command | Empty, or `exit 0` if required |
| Build output directory | `.` |

Do not enter a phone's local storage path in Cloudflare Root directory. Do not use `npx wrangler deploy` for a normal Cloudflare Pages Git deployment. If the dashboard asks for a custom Worker deploy command, create a Pages project instead.

See [`DEPLOY-HI.txt`](DEPLOY-HI.txt) for detailed deployment steps.

## Project files

- `index.html` — main page
- `styles.css` — styling
- `app.js`, `core.js` — browser application logic
- `assets/logo.svg` — logo
- `about.html`, `privacy.html`, `terms.html`, `contact.html`, `copyright.html` — information and policy pages

## Limitations

This static site cannot download arbitrary videos from every website. A direct video URL may fail if the host blocks browser access (for example, through CORS). A normal social-media post/Reel URL is not the same as a direct MP4 URL. The website does not guarantee 1080p/4K downloads or bypass DRM, login restrictions, or access controls.

Only download content you own or have permission to save.

## AdSense

Configure AdSense using the publisher code and `ads.txt` seller line provided in your own AdSense account. Never publish another publisher's credentials. Ad approval is not guaranteed.

## License

Check the repository's license before reusing or redistributing this project.
