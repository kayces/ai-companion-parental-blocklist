# AI Companion Parental Blocklist

Verified DNS blocklists covering **35 AI companion, roleplay chatbot, and unmoderated generative platforms (63 live primary & mirror domains)**, packaged for **NextDNS**, **Pi-hole**, **AdGuard Home**, **OS hosts files**, and **AVM FRITZ!Box** routers.

> **Non-technical parent or looking for step-by-step screenshots?**
> Use the free browser-based **[KidsAIBlocker Interactive Blocklist Generator & Loophole Checker](https://kids-ai-blocker.web-tools-box.com/)** — pick specific platforms, audit 5 common bypass loopholes, and follow localized router/phone guides in 6 languages:
> [English](https://kids-ai-blocker.web-tools-box.com/) · [German (`/de/`)](https://kids-ai-blocker.web-tools-box.com/de/) · [French (`/fr/`)](https://kids-ai-blocker.web-tools-box.com/fr/) · [Spanish (`/es/`)](https://kids-ai-blocker.web-tools-box.com/es/) · [Dutch (`/nl/`)](https://kids-ai-blocker.web-tools-box.com/nl/) · [Japanese (`/ja/`)](https://kids-ai-blocker.web-tools-box.com/ja/)

## Ready-to-Use Filter Files

| File | Format | Best For |
|---|---|---|
| [`adguard-pihole.txt`](./adguard-pihole.txt) | `\|\|domain^` (Adblock DNS syntax) | **AdGuard Home** & **Pi-hole** (subscribe via raw GitHub URL) |
| [`hosts.txt`](./hosts.txt) | `0.0.0.0 domain` | **Pi-hole**, Windows/macOS/Linux `/etc/hosts`, OpenWrt |
| [`nextdns-denylist.txt`](./nextdns-denylist.txt) | Plain domains with comments | **NextDNS** Denylist manual/script import |
| [`domains.txt`](./domains.txt) | Pure sorted domains (1 per line) | Custom firewalls, Unbound, pfBlockerNG, MikroTik |
| [`fritzbox-blacklist.txt`](./fritzbox-blacklist.txt) | Pure domain list (paste-ready) | **AVM FRITZ!Box** Filter Lists (Internet → Filters → Lists) |
| [`fritzbox-priority-25.txt`](./fritzbox-priority-25.txt) | Top 48 high-frequency domains | Legacy ISP routers with tight entry limits |
| [`apps-metadata.json`](./apps-metadata.json) | Structured JSON (35 platforms) | Automation, school IT audits, custom tooling |

## Quick Subscribe URLs (Pi-hole / AdGuard Home)

Add this raw URL directly under **AdGuard Home → Filters → DNS blocklists → Add blocklist** or **Pi-hole → Adlists**:

```text
https://raw.githubusercontent.com/kayces/ai-companion-parental-blocklist/main/adguard-pihole.txt
```

For `hosts`-format tools (Pi-hole standard hosts list):

```text
https://raw.githubusercontent.com/kayces/ai-companion-parental-blocklist/main/hosts.txt
```

## Why Home Router DNS Blocking Alone Can Be Bypassed

Home Wi-Fi DNS filtering is a strong baseline, but teens routinely bypass router-only rules through four technical vectors:

1. **5G / LTE Cellular Fallback**: Disabling Wi-Fi on a smartphone switches traffic directly to the mobile carrier DNS, completely bypassing Pi-hole, AdGuard Home, or FRITZ!Box rules. See [Router DNS vs. Parental Control Apps (The Cellular Loophole)](https://kids-ai-blocker.web-tools-box.com/guides/router-dns-vs-parental-control-apps-cellular-loophole/).
2. **Encrypted DNS (DoH / DoT) & Apple Private Relay**: Chrome, Firefox, and iCloud Private Relay can resolve domains over HTTPS (port 443), bypassing local port-53 DNS filters unless DoH bootstrap domains and canary domains are blocked. See [How to Block DNS-over-HTTPS (DoH) and VPN Bypasses](https://kids-ai-blocker.web-tools-box.com/guides/how-to-block-dns-over-https-doh-and-vpn-bypasses/).
3. **iOS Screen Time In-App WebViews**: Blocking a domain in Safari or removing an app does not always block links opened inside TikTok, Discord, or messaging in-app browsers. See [iOS Screen Time WebView Loopholes & Fixes](https://kids-ai-blocker.web-tools-box.com/guides/ios-screen-time-webview-loopholes-and-fixes/).
4. **Short-Link & Mirror Domains**: Blocking only `character.ai` misses `c.ai`, `beta.character.ai`, and companion mirrors. All 63 verified active domains are included in this repository and documented in [Complete List of AI Companion Domains to Block](https://kids-ai-blocker.web-tools-box.com/guides/complete-list-of-ai-companion-domains-to-block/).

## Device & Router Setup Guides

- [iPhone & iPad Screen Time](https://kids-ai-blocker.web-tools-box.com/devices/iphone-ipad-screen-time/) · [Android Family Link](https://kids-ai-blocker.web-tools-box.com/devices/android-family-link/) · [School Chromebooks](https://kids-ai-blocker.web-tools-box.com/devices/school-chromebook/)
- [NextDNS](https://kids-ai-blocker.web-tools-box.com/devices/nextdns/) · [Cloudflare for Families](https://kids-ai-blocker.web-tools-box.com/devices/cloudflare-for-families/) · [AdGuard Home & Pi-hole](https://kids-ai-blocker.web-tools-box.com/devices/adguard-home-pihole/)
- [All 13 Device & ISP Router Guides](https://kids-ai-blocker.web-tools-box.com/devices/) · [All 8 Family Safety Guides](https://kids-ai-blocker.web-tools-box.com/guides/)

## Covered Platforms (35)

| Platform | Category | Bypass Risk | Verified Domains |
|---|---|---|---|
| [Character.AI](https://kids-ai-blocker.web-tools-box.com/block/character-ai/) | `companion` | Critical | `beta.character.ai`, `c.ai`, `character.ai`, `old.character.ai` |
| [Janitor AI](https://kids-ai-blocker.web-tools-box.com/block/janitor-ai/) | `companion` | Critical | `janitorai.com`, `janitorai.io` |
| [PolyBuzz (formerly Poly.AI)](https://kids-ai-blocker.web-tools-box.com/block/polybuzz/) | `companion` | Critical | `polyai.ai`, `polybuzz.ai`, `polybuzz.com` |
| [SpicyChat AI](https://kids-ai-blocker.web-tools-box.com/block/spicychat/) | `companion` | Critical | `spicychat.ai` |
| [CrushOn.AI](https://kids-ai-blocker.web-tools-box.com/block/crushon-ai/) | `companion` | Critical | `crushon.ai` |
| [Chai](https://kids-ai-blocker.web-tools-box.com/block/chai-app/) | `companion` | Critical | `chai-ai.com`, `chai-research.com`, `chai.ml`, `web.chai-research.com` |
| [Talkie](https://kids-ai-blocker.web-tools-box.com/block/talkie-ai/) | `companion` | High | `talkie-ai.com`, `talkielab.com` |
| [Dopple.AI](https://kids-ai-blocker.web-tools-box.com/block/dopple-ai/) | `companion` | High | `dopple.ai` |
| [Sakura.fm](https://kids-ai-blocker.web-tools-box.com/block/sakura-fm/) | `companion` | High | `sakura.fm` |
| [Chub AI](https://kids-ai-blocker.web-tools-box.com/block/chub-ai/) | `companion` | Critical | `chub.ai`, `venus.chub.ai` |
| [Joyland.ai](https://kids-ai-blocker.web-tools-box.com/block/joyland-ai/) | `companion` | High | `joyland.ai` |
| [Yodayo / Moescape](https://kids-ai-blocker.web-tools-box.com/block/yodayo-moescape/) | `companion` | High | `moescape.ai`, `yodayo.com` |
| [Candy.ai](https://kids-ai-blocker.web-tools-box.com/block/candy-ai/) | `companion` | Critical | `candy.ai` |
| [Kindroid](https://kids-ai-blocker.web-tools-box.com/block/kindroid/) | `roleplay` | High | `kindroid.ai`, `kindroid.org` |
| [Nomi.ai](https://kids-ai-blocker.web-tools-box.com/block/nomi-ai/) | `roleplay` | High | `beta.nomi.ai`, `nomi.ai` |
| [Replika](https://kids-ai-blocker.web-tools-box.com/block/replika/) | `roleplay` | High | `my.replika.com`, `replika.ai`, `replika.com` |
| [Botify AI](https://kids-ai-blocker.web-tools-box.com/block/botify-ai/) | `roleplay` | High | `botify.ai` |
| [Linky AI](https://kids-ai-blocker.web-tools-box.com/block/linky-ai/) | `roleplay` | High | `linke.ai`, `linky.ai` |
| [Dippy AI](https://kids-ai-blocker.web-tools-box.com/block/dippy-ai/) | `roleplay` | High | `dippy.ai` |
| [Emochi & FlowGPT](https://kids-ai-blocker.web-tools-box.com/block/emochi-flowgpt/) | `roleplay` | High | `emochi.ai`, `emochi.com`, `flowgpt.com` |
| [AI Dungeon](https://kids-ai-blocker.web-tools-box.com/block/ai-dungeon/) | `roleplay` | Moderate | `aidungeon.com`, `play.aidungeon.com` |
| [NovelAI](https://kids-ai-blocker.web-tools-box.com/block/novelai/) | `roleplay` | Moderate | `novelai.net` |
| [ChatGPT (OpenAI)](https://kids-ai-blocker.web-tools-box.com/block/chatgpt/) | `homework` | High | `chat.openai.com`, `chatgpt.com`, `openai.com` |
| [Grok (xAI)](https://kids-ai-blocker.web-tools-box.com/block/grok/) | `homework` | Critical | `grok.com`, `x.ai` |
| [Claude (Anthropic)](https://kids-ai-blocker.web-tools-box.com/block/claude/) | `homework` | Moderate | `anthropic.com`, `claude.ai` |
| [DeepSeek](https://kids-ai-blocker.web-tools-box.com/block/deepseek/) | `homework` | High | `chat.deepseek.com`, `deepseek.com` |
| [Perplexity AI](https://kids-ai-blocker.web-tools-box.com/block/perplexity/) | `homework` | Moderate | `perplexity.ai` |
| [Google Gemini](https://kids-ai-blocker.web-tools-box.com/block/gemini/) | `homework` | High | `aistudio.google.com`, `bard.google.com`, `gemini.google.com` |
| [Microsoft Copilot](https://kids-ai-blocker.web-tools-box.com/block/copilot/) | `homework` | Moderate | `copilot.microsoft.com` |
| [Meta AI](https://kids-ai-blocker.web-tools-box.com/block/meta-ai/) | `homework` | High | `meta.ai` |
| [Poe (Quora AI Aggregator)](https://kids-ai-blocker.web-tools-box.com/block/poe/) | `homework` | Critical | `poe.com` |
| [Civitai](https://kids-ai-blocker.web-tools-box.com/block/civitai/) | `image` | Critical | `civitai.com` |
| [Midjourney](https://kids-ai-blocker.web-tools-box.com/block/midjourney/) | `image` | Moderate | `midjourney.com` |
| [Leonardo.ai](https://kids-ai-blocker.web-tools-box.com/block/leonardo-ai/) | `image` | Moderate | `app.leonardo.ai`, `leonardo.ai` |
| [Ideogram](https://kids-ai-blocker.web-tools-box.com/block/ideogram/) | `image` | Moderate | `ideogram.ai` |

## Scope & Safety Policy

This repository contains strictly technical domain lists and family digital-wellbeing references. It contains no user-generated content and links to official safety resources where applicable (see [2026 Official Child Online Safety Reporting Guide: Ofcom, eSafety & FTC](https://kids-ai-blocker.web-tools-box.com/guides/2026-child-online-safety-laws-official-reporting-ofcom-esafety-ftc/)).

## License

MIT License. Last synced: `2026-12-22`.
