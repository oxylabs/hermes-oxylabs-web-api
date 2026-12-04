# Oxylabs Web API for Hermes Agent

[![Web API](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/banners/166-hermes-web-api.png)](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=hermes-oxylabs-web-api&utm_campaign=banner&groupid=877)

<p align="left">
  <a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=hermes-oxylabs-web-api&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%9A%80_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
  <a href="https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=hermes-oxylabs-web-api&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%9A_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
  <a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=hermes-oxylabs-web-api&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%8A_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
  <a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/%F0%9F%92%AC_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
  <a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>
</p>


A [Hermes Agent](https://hermes-agent.nousresearch.com/) plugin that adds the [Oxylabs Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=hermes-oxylabs-web-api&groupid=877) as a provider for Hermes's built-in `web_search` and `web_extract` tools.

- **web_search**: Google results with titles, URLs and a short outline of each page. Set a country to see results as users in that country do.
- **web_extract**: any page as Markdown, including JavaScript-heavy pages (turn on JavaScript rendering) and pages that block plain HTTP clients.

The agent keeps using the tools Hermes already has; you choose Oxylabs as the backend.

- [What does this plugin do?](#what-does-this-plugin-do)
- [Requirements](#requirements)
- [Set up](#set-up)
- [Settings](#settings)
- [Your data](#your-data)
- [Update or remove](#update-or-remove)
- [Troubleshooting](#troubleshooting)
- [Install from PyPI](#install-from-pypi)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)
- [Development](#development)
- [License](#license)

## What does this plugin do?

Hermes Agent ships with `web_search` and `web_extract`, and lets you pick which backend serves them.
This plugin registers Oxylabs as that backend.

Your agents and prompts stay the same: they keep calling those two tools. What changes is where the
request goes. Each search and each page read is made by the Oxylabs Web API, from a residential
proxy in the country you choose, with CAPTCHAs and JavaScript rendering handled, so pages that
return a block page or an empty shell to a plain HTTP client come back as Markdown.

## Requirements

- Hermes Agent 0.23.1 or later.
- An Oxylabs Web API key. Get one in the [Oxylabs dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=hermes-oxylabs-web-api&groupid=877).

## Set up

1. Install and enable the plugin:

   ```bash
   hermes plugins install oxylabs-web-api --enable
   ```

   The plugin is in the Hermes plugin catalog, so Hermes installs the reviewed version. It asks before installing the plugin's one dependency (`httpx`, which Hermes already uses). In scripts, add `--yes-deps`.

   To install the latest commit instead, run `hermes plugins install oxylabs/hermes-oxylabs-web-api --enable`. Hermes warns that this source is not from its reviewed catalog.

2. Add your key. The install asks for it; paste it there, or skip and add it later. To add it later, run `hermes tools`, open **Web Search & Extract**, select **Oxylabs Web API** and paste the key. Or add it to your profile's `.env` file (`~/.hermes/.env` for the default profile):

   ```bash
   OXYLABS_WEB_API_KEY=your-web-api-key
   ```

3. Select Oxylabs for search, extraction, or both:

   ```bash
   hermes config set web.search_backend oxylabs
   hermes config set web.extract_backend oxylabs
   ```

Start a new session after these steps.

## Settings

Both are optional:

```bash
hermes config set plugins.entries.oxylabs-web-api.settings.location US
hermes config set plugins.entries.oxylabs-web-api.settings.render_js true
```

| Setting | Default | What it does |
|---|---|---|
| `location` | none | Two-letter country code for searches, such as `US` or `DE`. |
| `render_js` | `false` | Load pages in a browser before extracting them. Slower and uses more credits; turn it on if pages come back nearly empty. |

The Hermes desktop app shows the same settings on the plugin's page under **Settings → Plugins**.

Slow pages are queued on the asynchronous Web API and polled, and each page gets up to 110 seconds, just inside Hermes's 120-second extract timeout.

## Your data

- The plugin sends your search queries and the URLs you ask Hermes to read to `https://webapi.oxylabs.io`, together with your API key. It contacts no other service. Requests are billed to your Oxylabs account.
- Oxylabs runs each search and loads each page, so the sites you read receive Oxylabs's request. Before a page is fetched, Hermes checks the address on your machine and blocks private and internal ones.
- Requests carry an `x-oxylabs-sdk: oxylabs-web-api-hermes/<version>` header so Oxylabs can count usage per integration. It holds the plugin and Python versions only.
- The plugin reads the key through Hermes and never includes it in results or error messages. It collects no telemetry, runs no shell commands or background processes, and reads none of your files.

## Update or remove

```bash
hermes plugins update oxylabs-web-api
hermes plugins remove oxylabs-web-api
hermes config unset web.search_backend
hermes config unset web.extract_backend
```

## Troubleshooting

| Problem | Fix |
|---|---|
| `OXYLABS_WEB_API_KEY is not set` | Add the key as in step 2, then start a new session. |
| `rejected the API key (401)` | The key is wrong or revoked. Check it in the Oxylabs dashboard. |
| `quota is used up (429 QUOTA_EXCEEDED)` | Top up the plan in the Oxylabs dashboard. |
| `web_search` uses another provider | Run the `hermes config set` commands from step 3. Check `hermes plugins list` shows `oxylabs-web-api` as enabled. |
| A page comes back nearly empty | Turn on `render_js`. |

## Install from PyPI

If you run Hermes from a Python environment you manage yourself, install the package into the interpreter that runs Hermes and enable it:

```bash
uv pip install --python /path/to/hermes/python hermes-oxylabs-web-api
hermes plugins enable oxylabs-web-api
```

`hermes plugins update` and `remove` don't manage a PyPI install; upgrade or uninstall it with the same tool.

## Practical use cases

| Use case | How the tools are used |
| --- | --- |
| Research agents with citations | `web_search` finds sources, `web_extract` reads them, and the agent answers with the URLs it used |
| Reading sites that block agents | `web_extract` returns Markdown from pages that refuse a plain HTTP client |
| JavaScript-heavy apps and docs | `render_js` loads the page in a browser first, so single-page sites return content |
| Localized market research | `location` makes the search return what users in that country see, not what your machine sees |
| Price and availability checks | Product pages read from the target market, with the prices shown there |
| Competitor and brand monitoring | A recurring session searches a brand or category and reads the pages that changed |
| Lead enrichment | The agent searches for a company, then reads its site for the details your CRM is missing |

## Why choose Oxylabs?

- **Gets through anti-bot defenses:** CAPTCHA handling, JavaScript rendering and AI-driven
  fingerprinting are included, so `web_extract` returns content instead of a block page.
- **Built-in proxy management:** a 177M+ rotating proxy pool across 195 countries, with no IPs for
  you to rotate or retire.
- **Agent-ready output:** Markdown that drops straight into the model's context.
- **No change to your agents:** Hermes's own `web_search` and `web_extract` keep working as they
  are; only the backend behind them changes.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see
  [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=hermes-oxylabs-web-api&groupid=877).
- **One key, many frameworks:** the same Web API key works in Hermes, MCP clients, LangChain, the
  Vercel AI SDK and plain HTTP.
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry.
Free trials are subject to approval and involve no upfront commitment.

## FAQ

### Do I have to change my agents or prompts?

No. The plugin sits behind Hermes's built-in `web_search` and `web_extract`, so agents call the same
tools. You switch backends with `hermes config set web.search_backend oxylabs`.

### Can I use Oxylabs for search only, or for extraction only?

Yes. The two settings are separate: set `web.search_backend`, `web.extract_backend`, or both.

### Where is the API key stored?

In Hermes — either entered during install, through `hermes tools`, or in your profile's `.env` file.
The plugin reads it through Hermes and never includes it in results or error messages.

### A page comes back nearly empty — what should I change?

Turn on `render_js`. The page is then loaded in a browser before it is extracted. It is slower and
uses more credits, so leave it off for pages that do not need it.

### Why do slow pages still return in time?

Slow pages are queued on the asynchronous Web API and polled. Each page gets up to 110 seconds, just
inside Hermes's 120-second extract timeout, so the tool answers rather than timing out.

### Can I install it without the Hermes catalog?

Yes. Install the latest commit with `hermes plugins install oxylabs/hermes-oxylabs-web-api --enable`,
or install the PyPI package into the interpreter that runs Hermes — see
[Install from PyPI](#install-from-pypi).

### Is web scraping legal?

Scraping publicly available data is generally allowed, but the answer depends on your jurisdiction,
the type of data you collect and how you use it. Respect each site's terms, avoid personal data and
get legal advice for your specific project.

## Learn more

- [Oxylabs Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=hermes-oxylabs-web-api&groupid=877) — all endpoints, parameters and request samples.
- [Web API pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=hermes-oxylabs-web-api&groupid=877)
- [hermes-oxylabs-web-api on PyPI](https://pypi.org/project/hermes-oxylabs-web-api/)
- [All Oxylabs integrations](https://oxylabs.io/resources/integrations?utm_source=github&utm_medium=referral&utm_content=hermes-oxylabs-web-api&groupid=877)

Other AI agent integrations: [Oxylabs MCP server](https://github.com/oxylabs/oxylabs-mcp), [Web API MCP server](https://github.com/oxylabs/web-api-mcp), [Oxylabs Web API for OpenClaw](https://github.com/oxylabs/openclaw-oxylabs-web-api), [Oxylabs Web API for Dify](https://github.com/oxylabs/dify-oxylabs-web-api), [Oxylabs tools for the Vercel AI SDK](https://github.com/oxylabs/oxylabs-ai-sdk), [Oxylabs for LangChain](https://github.com/oxylabs/langchain-oxylabs), [Oxylabs Agent Skills](https://github.com/oxylabs/agent-skills)

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io),
through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=hermes-oxylabs-web-api&groupid=877),
or join our [Discord community](https://discord.gg/Pds3gBmKMH). Bugs and feature requests for this
plugin belong in [GitHub issues](https://github.com/oxylabs/hermes-oxylabs-web-api/issues). You can
also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on
[GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account
manager.

## Development

```bash
uv sync --dev
uv run ruff check . && uv run ruff format --check .
uv run pytest                                       # unit tests
OXYLABS_WEB_API_KEY=... uv run pytest -m live       # calls the real API
hermes plugins validate .                           # the checks the Hermes catalog runs
```

The `Hermes end-to-end` workflow installs the latest stable Hermes, runs the catalog checks, installs the plugin from this repository (or by its catalog name, when started by hand with `source: catalog`) and calls `web_search` and `web_extract` against the live API.

Releases: bump the version in `pyproject.toml`, both `plugin.yaml` files and `src/hermes_oxylabs_web_api/__init__.py`, add a `CHANGELOG.md` entry, then push a `v<version>` tag. The `Publish` workflow publishes to PyPI with trusted publishing.

## License

MIT
