# Publishing Pilot

Cited answers from your own reporting, on your own site. This repo holds the releases; the latest is **0.1.6**.

## Requirements

- A GitHub repo you're an admin of: your site's own, or a new one
- A Cloudflare account on Workers Paid, holding your site's domain
- An Anthropic API key and a Cloudflare API token
- Python 3.12, git, `tar`, `shasum` (or `sha256sum`), and `gh` logged in to GitHub

## Install

Put in your own repo, your site's domain, its RSS or JSON feed, and your GitHub login as `<editor-login>`:

```bash
mkdir -p publishing-pilot-install && cd publishing-pilot-install
gh release download --repo publishing-pilot/releases --pattern 'publishing-pilot-home-*'
shasum -a 256 -c publishing-pilot-home-*.tar.gz.sha256
tar -xzf publishing-pilot-home-*.tar.gz
python3 publishing-pilot-home-*/publishing-pilot/.pp/tools/deploy.py <owner>/<repo> \
    --release publishing-pilot-home-*.tar.gz --domain news.example.com \
    --feed https://news.example.com/feed.json --owning-editor <editor-login>
```

This opens one pull request on your repo. Nothing changes until you merge it. Its last line, `check: failed`, is expected: the guide's step 2 sets the secrets it checks. (No `shasum`? `sha256sum -c` reads the same file.)

## Next

Merge the pull request, then follow the guide it adds, `publishing-pilot/.pp/vendor/publishing-pilot-core/docs/getting-started.md`, from step 2.
