# Millburn 周边华人商家目录 (Millburn Chinese Business Directory)

A local directory helping Chinese-speaking residents find businesses and services
that offer Chinese-language service around Millburn, Short Hills, Livingston,
Summit, and Springfield, New Jersey.

**Live site:** https://millburn.798899.xyz/

## What it does

- 30 listings across restaurants & tea shops, real estate agents, medical/dental,
  Chinese schools, grocery, nail and beauty services
- Search by name/keyword, filter by category and town
- Each listing: phone (tap to call), official website link, town, category
- Honest language labels: "已确认中文" (Chinese service confirmed from public
  sources, 12 of 30) vs "中文待确认" (Chinese-owned, staff language not yet
  verified) — no invented listings
- Free basic listings for businesses; optional $49/month promoted placement,
  clearly labeled "推广" (never disguised as ranking)
- One-tap copy of a WeChat-group share message
- FAQ section answering common local searches (Chinese-speaking real estate,
  Chinese schools, restaurants, doctors)

## Tech

- Single-file static site: HTML + CSS + vanilla JavaScript, no build step
- SEO/GEO: keyword title/description, canonical URL, Open Graph tags,
  JSON-LD structured data (WebSite + ItemList/LocalBusiness + FAQPage)
  so search engines and AI assistants can cite listings accurately
- Hosted on Cloudflare (static assets), custom domain via Cloudflare DNS
- Sister site: [羊毛情报站 Yangmao Deals](https://yangmao.798899.xyz/)

## Why I built it

Local Chinese-speaking residents kept asking the same questions in community
groups — where to find a Mandarin-speaking real estate agent, dentist, or
Chinese school — and the answers were scattered across chat threads. This
directory puts verified answers on one page, and gives small local businesses
a free way to be found, with an optional paid promotion tier.

## Roadmap

- Verify "中文待确认" listings by phone/visit and upgrade labels
- Add missing categories (accounting/tax, auto repair, home services, legal,
  insurance) only after verification
- Business-submitted corrections and photos for promoted listings
- Per-category landing pages for search

## Run locally

Open `index.html` in a browser. No dependencies, no build.

## Contact

Business listing / correction requests: hello@aiosloop.com
