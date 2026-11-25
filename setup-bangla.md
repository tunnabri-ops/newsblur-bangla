# NewsBlur বাংলা সেটআপ গাইড

নিজের কম্পিউটারে NewsBlur চালিয়ে বাংলা খবর পড়ুন — কোনো অ্যাকাউন্ট বা
সার্ভার ভাড়া ছাড়াই।

## যা লাগবে

- Docker আর Docker Compose
- কমপক্ষে ৪ GB RAM (Elasticsearch একাই ~১–২ GB নেয়)
- Git

## ১. ইনস্টল

```bash
git clone https://github.com/samuelclay/NewsBlur.git
cd NewsBlur
make
```

`make`-ই অফিসিয়াল উপায়: এটা docker-compose চালায়, migration করে,
সব সার্ভিস (web, node, postgres, mongo, redis, elasticsearch) চালু করে।

> এই repo-র `docker-compose.yml` upstream ফাইলেরই কপি (শুধু পাসওয়ার্ডের
> জায়গায় নিজের পাসওয়ার্ড বসানোর ব্যবস্থা আছে)। ক্লোন করা repo-র ভেতরে
> রেখে `docker compose up -d` দিলেও চলবে, তবে `make` করাই নিরাপদ —
> সেটা migration-ও করে দেয়।

## ২. খুলুন

ব্রাউজারে যান: **https://localhost**

নিজের সাইন করা সার্টিফিকেটের সতর্কবার্তা আসবে — `thisisunsafe` টাইপ করে
এগিয়ে যান (upstream docs-এর নির্দেশনা)।

## ৩. অ্যাকাউন্ট বানান

সাইটে Sign up করুন। নিজের সার্ভারে ডিফল্টভাবে নতুন ইউজার premium সুবিধা
পায় (`AUTO_PREMIUM=True`) আর অটো-অ্যাক্টিভ থাকে (`AUTO_ENABLE_NEW_USERS=True`)।

## ৪. বাংলা ফিড যোগ করুন

দুই উপায়:

**উপায় ১ — OPML import (সহজ):**
NewsBlur-এ গিয়ে Manage → Import OPML, তারপর এই repo-র
`bangla-feeds.opml` ফাইলটি দিন। ৫টি ফিড একসাথে যোগ হবে:
Prothom Alo, BBC Bengali, bdnews24 Bangla, Daily Star, Channel i Online।

**উপায় ২ — একটা একটা করে:**
Add Site-এ গিয়ে ফিডের ঠিকানা বসান, যেমন
`https://www.prothomalo.com/stories.rss`।

## ৫. দরকারি কমান্ড

```bash
make log       # web আর node-এর লগ দেখুন
make mongo     # MongoDB শেল
make redis     # Redis CLI
make postgres  # PostgreSQL শেল
docker compose ps   # কোন সার্ভিস চলছে দেখুন
docker compose down # সব বন্ধ করুন (ডেটা থেকে যাবে)
```

## সেটিংস বদলাতে চাইলে

`newsblur_web/local_settings.py` ফাইল বানিয়ে upstream-এর
`docker_local_settings.py`-র মান বদলাতে পারবেন। দরকারি কয়েকটা:

| সেটিং | কী করে |
|---|---|
| `NEWSBLUR_URL` | আপনার ডোমেইন (ডিফল্ট `https://localhost`) |
| `AUTO_PREMIUM` | নতুন ইউজারকে premium দেওয়া (ডিফল্ট `True`) |
| `DAYS_OF_UNREAD` | premium ইউজারের খবর কত দিন থাকবে (ডিফল্ট ৩০) |
| `DAYS_OF_UNREAD_FREE` | ফ্রি ইউজারের খবর কত দিন থাকবে (ডিফল্ট ১৪) |
| `OPENAI_API_KEY` | AI ফিচার (Ask AI, Daily Briefing) — নিজের key লাগবে |

## জানা সীমাবদ্ধতা

- প্রথমবার `make` চালাতে সময় লাগে (বড় image ডাউনলোড + build)।
- Elasticsearch ভারী — কম RAM-এর মেশিনে ধীর হতে পারে।
- bdnews24 আর Daily Star-এর ফিডে HTML entity থাকে বলে কঠোর XML parser-এ
  সেগুলো fail করে, কিন্তু NewsBlur সেগুলো ঠিকমতো পড়ে।
