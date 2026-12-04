# northwindvellichor.com

Public site and launcher manifests for [Northwind Vellichor Studios](https://northwindvellichor.com).

Hosted on GitHub Pages. The Everwild Closed Playtest has concluded; this site and the channel manifests (`/release/manifest.json`, `/playtest/manifest.json`, `/beta/manifest.json`, `/dev/manifest.json`) carry that notice.

Do not commit secrets or installers here.

## Publishing

The first GitHub Pages enablement has to be done once in the repo settings (Actions cannot create the Pages site by itself):

1. Open [Pages settings](https://github.com/Allen-Codes-Hub/northwindvellichor-site/settings/pages).
2. Set **Source** to **GitHub Actions**.
3. Re-run the **Deploy GitHub Pages** workflow.
4. After the first successful deploy, set the custom domain to `northwindvellichor.com` (a `CNAME` file is already in the repo) and enable HTTPS once DNS has propagated.

The Pages URL is `https://allen-codes-hub.github.io/northwindvellichor-site/`. After DNS, the site and manifests are served at `https://northwindvellichor.com`.

Porkbun DNS (replace the old `144.202.9.5` records):

- `A` records for `@`: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
- Optional `AAAA` records for `@`: `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`
- `CNAME` for `www`: `allen-codes-hub.github.io`
