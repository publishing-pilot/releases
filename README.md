# Publishing Pilot releases

Each Release here is a Publishing Pilot home release, `publishing-pilot-home-<version>.tar.gz`, with a `.sha256` beside it. The latest is **0.1.5**.

**Start here.** This page is "Before you start" and step 1 of the guide, `getting-started.md`, from the latest release. Step 1 opens a pull request on your repo; once it's merged, the whole guide is in your repo at `publishing-pilot/.pp/vendor/publishing-pilot-core/docs/getting-started.md`. Carry on there from step 2.

This page is written by each release, from that guide. Don't edit it here.

## Before you start

**(you) Accounts and keys, once.** Everything the person does by hand is here, in step 2 and in step 4, plus a few steps on Cloudflare (step 5) and the clock's one permission (step 9). The rest is the agent's, the Desk's or the workflow's.

- A GitHub account that is an admin of the repo you'll use: your site's own repo, or one you create for the publication under your own rules.
- A Cloudflare account on **Workers Paid** (US$5 a month), holding your site's zone, since Ask's route is on your site's host. Why not Free is in `publishing-pilot/.pp/docs/engine.md`, "1. Workers Paid". One Cloudflare account can hold several publications: each gets its own names (step 5).
- An Anthropic API key, for the routes in the shipped preset, and a Cloudflare API token, made as `publishing-pilot/.pp/docs/engine.md` §2 says. Keys only ever go into secret stores, by you: never into a file, a chat or a command line. Nobody needs the model key in a local shell: the first answer runs in Actions (step 3).
- A Desk sign-in, at `https://app.publishingpilot.com`, with your GitHub account.

**Where the steps run:** Python 3.12, git and `gh` for step 1; Node 22.18 or later for `pp check app` and `wrangler`; [uv](https://docs.astral.sh/uv/) 0.13.4 or later for the engine; `openssl` for the clock's key; `tar` and `shasum` (or `sha256sum`) to unpack and check the release. An agent can run step 1 with the person's `gh` login; an agent in a sandbox that refuses GitHub's GraphQL API can't (`deploy.py` names the access it needs and shows `gh`'s own error).

**The release:** the home release, `publishing-pilot-home-<version>.tar.gz`, from the latest Release on the public repo [`publishing-pilot/releases`](https://github.com/publishing-pilot/releases/releases/latest), with its `.sha256` beside it. Any `gh` login can download it; step 1 does. It carries every Publishing Pilot release a home repo needs (core, org-workflows, newsroom, adapters and the rest), each checked against its `SHA256SUMS`.

**What it costs:** Workers Paid, plus your own model calls. The first answer in step 3 runs onboarding and one test question: about US$0.60, at most US$2.50: onboarding is capped at US$0.50 (the `setup` task's `budget_micros`, or `pp setup --onboard-budget-micros`) and the question at US$2.00 (`publishing-pilot/mcp.toml`'s session budget). After that, each app spends at most its own day budget (step 7).

## Step 1. Install Publishing Pilot into your repo

Download the latest home release into a new, empty folder, check it and unpack it:

```bash
mkdir -p publishing-pilot-install && cd publishing-pilot-install
gh release download --repo publishing-pilot/releases --pattern 'publishing-pilot-home-*'
shasum -a 256 -c publishing-pilot-home-*.tar.gz.sha256
tar -xzf publishing-pilot-home-*.tar.gz
```

`shasum` prints `publishing-pilot-home-<version>.tar.gz: OK` (on Linux without `shasum`, `sha256sum -c` reads the same file). Anything else, stop: the download is not the release.

Then run the release's deploy step against the repo, from the same folder:

```bash
python3 publishing-pilot-home-*/publishing-pilot/.pp/tools/deploy.py <owner>/<repo> \
    --release publishing-pilot-home-*.tar.gz --domain news.example.com \
    --feed https://news.example.com/feed.json --owning-editor <editor-login> --dry-run
```

Use the site's host and its JSON Feed or RSS feed. Add `--wordpress` if the site is WordPress and you have access to it. Then run it again without `--dry-run`.

```text
repo: ok
branch: ok
install: ok
pr: ok
secrets: ok
check: failed
...
```

It prints one line per step, `<step>: <outcome>`, and exits 0 only when none failed. On this first run `check` fails, because the secrets aren't set yet: that's step 2. It never creates a repo, changes a repo's settings or overwrites a file. It puts the vendored releases in, runs `pp init`, which names your engine and apps from your domain (`news-example-com-engine`, publishing-pilot/core#327), and opens **one pull request** against your default branch. The tool's docstring, at the top of `publishing-pilot/.pp/tools/deploy.py`, lists each of its steps.
