# NewsBlur Bangla — নিজের নিউজ রিডার, বাংলা ফিডসহ

Bangla-ready NewsBlur setup.

> English version first below the Bangla summary — the setup guide is in `setup-bangla.md`.

## কী আছে / What is inside

- `docker-compose.yml` — NewsBlur-এর পুরো stack (web, node, nginx, postgres, mongo, redis, elasticsearch, celery) — একটাই compose ফাইলে।
- `bangla-feeds.opml` — যাচাই করা ৫টি বাংলা নিউজ ফিড (Prothom Alo, BBC Bengali, bdnews24 Bangla, Daily Star, Channel i Online) — ২০২৬-১১-২৫-এ আবার HTTP 200
যাচাই করা।
- `setup-bangla.md` — ধাপে ধাপে বাংলা সেটআপ গাইড।

## যা ঠিক করা হয়েছে / What was fixed

- সেটআপ `make`-এর ভেতরে লুকানো — কী কী সার্ভিস চলে, কোন পোর্টে, বোঝা কঠিন। এই repo-তে পুরো stack-টা compose ফাইল হিসেবে খুলে দেওয়া হয়েছে, প্রতিটা সার্ভিসের
image আর পোর্টসহ।
- ডিফল্ট compose-এ ডাটাবেস পাসওয়ার্ড লেখা থাকে — এখানে সেটা কপি করা হয়নি; `POSTGRES_PASSWORD` environment variable দিয়ে নিজের পাসওয়ার্ড দিতে হয়।
- বাংলা ফিড খুঁজে বেড়াতে হবে না — ৫টি ফিড OPML-এ রেডি, এক ক্লিকে import করা যায়।

## ব্যবহার / How to use

```bash
git clone https://github.com/samuelclay/NewsBlur.git
cd NewsBlur

make

# তারপর ব্রাউজারে: https://localhost (সতর্কবার্তায় thisisunsafe টাইপ করুন)
```

বিস্তারিত `setup-bangla.md`-এ। ফিড import করতে `bangla-feeds.opml` ব্যবহার করুন।

## ⚠️ Honest limits

- NewsBlur is the heaviest reader in this cluster — the full stack (web, node, nginx, postgres, mongo, redis, elasticsearch, celery) needs a machine with enough memory to run all of it.
- Set your own `POSTGRES_PASSWORD` environment variable before starting — no database password is shipped in this repo.
- The 5 feeds were re-verified HTTP 200 on 2026-11-25; a feed can still break later if the site changes its URL.

## 🔗 Related repos

Part of the Bangla news/RSS cluster. **[newsnow-bangla](https://github.com/tunnabri-ops/newsnow-bangla) is the flagship** — the main reader of the cluster. The other repos are the self-hosted feed tools and bridges that supply feeds to a reader.

- [newsnow-bangla](https://github.com/tunnabri-ops/newsnow-bangla) — **flagship reader**: 4 Bangla news sources in one page
- [rss-bangla](https://github.com/tunnabri-ops/rss-bangla) — mobile-first RSS reader page with 5 feeds
- [miniflux-bangla](https://github.com/tunnabri-ops/miniflux-bangla) — self-hosted Miniflux reader with 5 verified Bangla feeds (Docker)
- [freshrss-bangla](https://github.com/tunnabri-ops/freshrss-bangla) — self-hosted FreshRSS reader with 5 verified Bangla feeds (Docker)
- [newsblur-bangla](https://github.com/tunnabri-ops/newsblur-bangla) — this repo: self-hosted NewsBlur reader with 5 verified Bangla feeds (Docker)
- [rsshub-bangla](https://github.com/tunnabri-ops/rsshub-bangla) — self-hosted RSSHub server that turns sites without RSS into feeds
- [rss-bridge-bangla](https://github.com/tunnabri-ops/rss-bridge-bangla) — self-hosted RSS-Bridge server that makes feeds for Bangla sites that publish none

How the cluster fits together: **newsnow-bangla** is the reader; **miniflux-bangla**, **freshrss-bangla** and **newsblur-bangla** are self-hosted readers you can run yourself; **rsshub-bangla** and **rss-bridge-bangla** create feeds for sites that don't publish RSS, and those feeds can be read in any of the readers above.
