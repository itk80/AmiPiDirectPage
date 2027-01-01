# AmiPi Direct website

Static English landing page for AmiPi Direct. The intended custom domain is
`amipi.direct` (see CNAME). The repository can be previewed without enabling Pages.

Run `python3 -m http.server 8000 --bind 127.0.0.1` and open http://127.0.0.1:8000/.
The HTML includes the complete board table and works without JavaScript.

## Updating the site

1. Check the tagged release, current product README, installation guide and NOTICE.
2. Update the copy, release links and storage table in `index.html`. Identify private downloads clearly.
3. Refresh `versions.json` with the same version, board profiles and release assets.
   Check SHA-256 against GitHub release digests. The download files are shared across
   boards and listed under `assets`. This file is site metadata, not a DirectUpdate feed.
4. Test narrow and wide layouts, both colour schemes, anchors, downloads and guide links.
5. Check Pages settings, DNS and TLS separately before announcing a live URL.
   A private source repository does not guarantee a private website.

The local Figtree font is distributed under the [SIL Open Font License 1.1](figtree-OFL.txt).
