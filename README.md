# NewsBlur Bangla — নিজের নিউজ রিডার, বাংলা ফিডসহ

Bangla-ready NewsBlur setup, built on **samuelclay/NewsBlur**.

- **Original repo:** https://github.com/samuelclay/NewsBlur (নিজের সার্ভারে চালানোর মতো personal news reader — Google Reader-এর মতো)

## কী আছে / What is inside

- `docker-compose.yml` — NewsBlur-এর পুরো stack (web, node, nginx, postgres, mongo, redis, elasticsearch, celery) — upstream compose থেকেই নেওয়া।
- `bangla-feeds.opml` — যাচাই করা ৫টি বাংলা নিউজ ফিড (Prothom Alo, BBC Bengali, bdnews24 Bangla, Daily Star, Channel i Online) — ২০২৬-১১-২৫-এ আবার HTTP 200 যাচাই করা।
- `setup-bangla.md` — ধাপে ধাপে বাংলা সেটআপ গাইড।

## যা ঠিক করা হয়েছে / What was fixed

- Upstream-এর সেটআপ `make`-এর ভেতরে লুকানো — কী কী সার্ভিস চলে, কোন পোর্টে, বোঝা কঠিন। এই repo-তে পুরো stack-টা compose ফাইল হিসেবে খুলে দেওয়া হয়েছে, প্রতিটা সার্ভিসের image আর পোর্টসহ।
- Upstream compose-এ ডিফল্ট ডাটাবেস পাসওয়ার্ড লেখা থাকে — এখানে সেটা কপি করা হয়নি; `POSTGRES_PASSWORD` environment variable দিয়ে নিজের পাসওয়ার্ড দিতে হয়।
- বাংলা ফিড খুঁজে বেড়াতে হবে না — ৫টি ফিড OPML-এ রেডি, এক ক্লিকে import করা যায়।

## ব্যবহার / How to use

```bash
git clone https://github.com/samuelclay/NewsBlur.git
cd NewsBlur
make
# তারপর ব্রাউজারে: https://localhost (সতর্কবার্তায় thisisunsafe টাইপ করুন)
```

বিস্তারিত `setup-bangla.md`-এ। ফিড import করতে `bangla-feeds.opml` ব্যবহার করুন।
