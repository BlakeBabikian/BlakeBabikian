# blakebabikian.com

Static personal site. Plain HTML/CSS in `site/`, served by nginx in Docker on BlakeNAS and published through Cloudflare Tunnel.

## Deploy on the NAS

1. Copy this repo to `/volume1/docker/website` (or `git clone` it there).
2. Container Manager → Project → Create → path `/volume1/docker/website`, use the existing `docker-compose.yml`. It serves on port 8088.
3. Check it on the LAN: `http://10.0.0.133:8088`
4. Cloudflare Zero Trust → Networks → Tunnels → your tunnel → Public Hostname:
   - `blakebabikian.com` → `HTTP` → `10.0.0.133:8088`
   - `www.blakebabikian.com` → same
   Remove the old Heroku DNS records for those names first if Cloudflare complains.
5. Once it loads through the domain, delete the Heroku app.

## Updating

Edit files in `site/`, then on the NAS: `git pull`. nginx serves the new files right away, no restart needed.
