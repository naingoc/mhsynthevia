# MH Synthevia

Website for MH Synthevia IT Solutions: custom software, cloud engineering and cybersecurity.

Live site: https://mhsynthevia.com

## Pages

| File | Page |
| --- | --- |
| `index.html` | Home |
| `services.html` | Services |
| `about.html` | About us |
| `blog.html` | Blog listing |
| `post-cybersecurity-2026.html`, `post-generative-ai.html`, `post-cloud-native.html`, `post-software-teams.html` | Blog posts |
| `careers.html` | Careers and open positions |
| `contact.html` | Contact form |
| `privacy.html` | Privacy policy |
| `terms.html` | Terms and conditions |
| `robots.txt`, `sitemap.xml` | Search engine files |
| `logo.png` | Company logo |

## How it is built

- Plain HTML, CSS and a little JavaScript. No build step or framework.
- Each page contains its own styles and scripts, so every file works on its own.
- Fonts (Bricolage Grotesque, DM Sans) load from Google Fonts. Blog images come from Unsplash.
- Light and dark mode follow the visitor's device setting.

## Contact form

The form on `contact.html` sends messages through [Web3Forms](https://web3forms.com) to the company inbox. The access key is in the form's code. That is normal for this service, but if the key is ever misused, create a new one in the Web3Forms dashboard and replace it in `contact.html`.

## Updating the site

1. Edit the HTML file you need.
2. Commit and push to the `main` branch.
3. Cloudflare Pages picks up the change and publishes it, usually within a minute or two.

When you add a page, also add it to `sitemap.xml` and to the menu and footer of the other pages.

## Hosting

The site is hosted on Cloudflare Pages and deploys automatically from this GitHub repository. The custom domain `mhsynthevia.com` is set up in the Cloudflare Pages project under Custom domains. Keep HTTPS enabled (it is on by default in Cloudflare).

## Contact

info@mhsynthevia.com
