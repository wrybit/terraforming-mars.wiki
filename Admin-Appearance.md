# Admin: Appearance

How your server presents itself. Back to [[Admin pages\|Admin]].

![Appearance tab](https://raw.githubusercontent.com/wiki/wrybit/terraforming-mars/images/admin/appearance.png)

| Setting | `.env` key | What it does | Empty means |
|---|---|---|---|
| Server name | `SERVER_NAME` | Shown in white under the title on the start page. | Nothing shown |
| Logo name | `SERVER_LOGO_NAME` | Shown large next to the logo on the admin dashboard. | Server name, else host name |
| Logo image | `SERVER_LOGO_IMAGE` | Upload an image or enter its web address (PNG, JPEG, WebP; ideally transparent). | No image |
| Long tab title | `TITLE_LONG` | Browser tab of the start page. | `Terraforming Mars` |
| Short tab title | `TITLE_SHORT` | End of all other tab titles, e.g. "Cards List \| TM". | `TM` |
| Tab icon | `FAVICON_ICON` | Picture in the browser tab. | Mars |
| Tab icon color | `FAVICON_COLOR` | A color per server tells several servers apart at a glance. | Orange |

> Tip: running a test and a live server? Give them different tab icon colors.
