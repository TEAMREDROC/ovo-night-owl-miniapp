# OVO Night Owl - permanent web hosting (GitHub Pages)

Live URLs (never expire):
- Mini App: https://teamredroc.github.io/ovo-night-owl-miniapp/
- Owner panel: PRIVATE - never hosted here. The panel is owner-only and
  lives in the bot's /panel link (private hosted copy) + the Spaces tab.
  Do NOT push panel.html to this public repo.

Source files (edit these, then copy here and push):
- Mini App source: ~/workspace/bots/ovo-night-owl-trader-v2-live/nightowl_webapp.html
- Panel source: ~/workspace/bots/ovo-night-owl-trader-v2-live/nightowl_owner_panel.html
  (re-bake analytics first: python3 build_panel_analytics.py) - private,
  never copied into this directory.

Update procedure: copy the changed file(s) into this directory, then push
with the GitHub connector (push-files) to TEAMREDROC/ovo-night-owl-miniapp,
branch main. The bot reads its URLs from state/webapp_url.txt and
state/panel_url.txt; the Telegram menu button points at the Mini App URL.

WalletConnect note: the Reown project "REDROC Ownership Signature" must
allow-list https://teamredroc.github.io or the WalletConnect modal will
refuse connections from this origin (paste-address fallback still works).
