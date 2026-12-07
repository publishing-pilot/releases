# Publishing Pilot

Cited answers from your own reporting, on your own site. This repo holds the releases; the latest is **0.1.10**.

## Requirements

- A GitHub repo you're an admin of: your site's own, or a new one
- A Cloudflare account on Workers Paid, holding your site's domain
- An Anthropic API key and a Cloudflare API token
- Python 3.12, git, `tar`, `shasum` (or `sha256sum`), and `gh` logged in to GitHub

## Install

**1a. Set your values.** Copy this block, change the four values to your own, and paste it into your terminal. Steps 1b, 1c and 2 use them, in the same terminal:

- `REPO`: the GitHub repo to install into, as `ORG/NAME`, the part of its address after `github.com/`. An organisation's repo is the organisation's name, not your login.
- `DOMAIN`: your site's domain, without `https://`.
- `FEED`: your site's RSS or JSON feed.
- `EDITOR_GITHUB_USERNAME`: the GitHub username of the editor who approves editorial changes, without `@`. If that's you, it's your own.

```bash
REPO=example-news/site
DOMAIN=news.example.com
FEED=https://news.example.com/feed.xml
EDITOR_GITHUB_USERNAME=your-github-username
```

**1b. Download the release and check it.** Paste this as it is:

```bash
rm -rf ~/publishing-pilot-install && mkdir ~/publishing-pilot-install && cd ~/publishing-pilot-install
gh release download --clobber --repo publishing-pilot/releases --pattern 'publishing-pilot-home-*'
shasum -a 256 -c publishing-pilot-home-*.tar.gz.sha256
tar -xzf publishing-pilot-home-*.tar.gz
```

1b replaces that folder each time, the clone 1c makes in it included: nothing in it is yours to keep. `shasum` prints `publishing-pilot-home-<version>.tar.gz: OK` (on Linux without `shasum`, `sha256sum -c` reads the same file). Anything else, stop: the download is not the release.

**1c. Install.** Paste this as it is, in the same terminal:

```bash
python3 publishing-pilot-home-*/publishing-pilot/.pp/tools/deploy.py "$REPO" \
    --release publishing-pilot-home-*.tar.gz --domain "$DOMAIN" \
    --feed "$FEED" --owning-editor "$EDITOR_GITHUB_USERNAME"
```

It opens one pull request on your repo, prints its address and what's next, and exits 1 until step 2 is done: that's expected. Nothing changes until you merge it.

## Next

Follow the guide the pull request adds, `publishing-pilot/.pp/vendor/publishing-pilot-core/docs/getting-started.md`, from step 2: your model key, merging, and connecting the repo on the Desk.
