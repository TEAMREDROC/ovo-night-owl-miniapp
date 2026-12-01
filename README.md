# OVO Night Owl - permanent web hosting (GitHub Pages)

Live URLs (never expire):
- Mini App: https://teamredroc.github.io/ovo-night-owl-miniapp/
- Owner panel: https://teamredroc.github.io/ovo-night-owl-miniapp/panel.html

Source files (edit these, then copy here and push):
- Mini App source: ~/workspace/bots/ovo-night-owl-trader-v2-live/nightowl_webapp.html
- Panel source: ~/workspace/bots/ovo-night-owl-trader-v2-live/nightowl_owner_panel.html
  (re-bake analytics first: python3 build_panel_analytics.py)

Update procedure: copy the changed file(s) into this directory, then push
with the GitHub connector (push-files) to TEAMREDROC/ovo-night-owl-miniapp,
branch main. The bot reads its URLs from state/webapp_url.txt and
state/panel_url.txt; the Telegram menu button points at the Mini App URL.

WalletConnect note: the Reown project "REDROC Ownership Signature" must
allow-list https://teamredroc.github.io or the WalletConnect modal will
refuse connections from this origin (paste-address fallback still works).
