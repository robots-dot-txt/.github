<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/robots-dot-txt/robots.txt/main/assets/logo-dark.svg">
  <img src="https://raw.githubusercontent.com/robots-dot-txt/robots.txt/main/assets/logo.svg" alt="robots-dot-txt logo" width="88" height="88">
</picture>

## robots-dot-txt

**Check, test and generate robots.txt files**

Find mistakes in any `robots.txt` with line numbers, test whether a crawler may visit a page,<br>
see which AI bots a site blocks, and block AI bots in one line. One tiny package, no dependencies.

**check** · **validate** · **test** · **generate** · **AI bots** · **RFC 9309** · **CLI** · **no dependencies**

[GitHub](https://github.com/robots-dot-txt/robots.txt) · [npm](https://www.npmjs.com/package/@robotstxt/robots.txt) · 🌐 [aibotsdb.com](https://aibotsdb.com)

</div>

### 🧰 Projects

**[robots.txt](https://github.com/robots-dot-txt/robots.txt)**<br>
The robots.txt toolkit: validate files with clear messages and line numbers, test any URL for any crawler using the official RFC 9309 rules, see which of 170+ AI bots a site blocks, and generate files that block AI bots by purpose. CLI and library for Node.js, Deno, Bun, browsers and edge runtimes.

**[ai-bots-db](https://github.com/ai-bots-db/ai-bots-db)**<br>
The open database of AI crawlers & bots: who runs each one, its official IP ranges, and how to block it.

**[llms-dot-txt](https://github.com/llms-dot-txt/llms-txt)**<br>
Generate, validate and parse llms.txt files: tell the AI bots you allow what to read.

**[user-agents.txt](https://github.com/user-agents-txt/user-agents.txt)**<br>
Plain-text lists of bot user-agents by purpose: AI bots, search engines, SEO tools, monitoring and more.

### 🚀 Use it in one minute

| You want | Run |
|---|---|
| Check a website's robots.txt | `npx @robotstxt/robots.txt check example.com` |
| See if a bot may visit a page | `npx @robotstxt/robots.txt test example.com GPTBot /blog/` |
| Find mistakes before you publish | `npx @robotstxt/robots.txt validate public/robots.txt` |
| Block AI training bots | `npx @robotstxt/robots.txt generate --block-ai training -o robots.txt` |
| Use it in JavaScript / TypeScript | `npm install @robotstxt/robots.txt` |

### 🤝 Contribute

Found a `robots.txt` that gets a wrong result? [Report it](https://github.com/robots-dot-txt/robots.txt/issues/new?template=bug.yml) with the URL, the crawler and the path. To add or fix an AI bot, contribute to [AI Bots DB](https://github.com/ai-bots-db/ai-bots-db); it flows in every week. See [CONTRIBUTING.md](https://github.com/robots-dot-txt/robots.txt/blob/main/CONTRIBUTING.md).

### 💖 Support

robots-dot-txt is free and always will be. ⭐ [Star the repo](https://github.com/robots-dot-txt/robots.txt) to follow updates, or [become a sponsor](https://aibotsdb.com/sponsors) to support the whole AI Bots DB family.

<sub>Code: MIT · Not affiliated with any of the companies whose crawlers are listed.</sub>
