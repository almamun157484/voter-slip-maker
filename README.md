# ভোটার স্লিপ মেকার

একটি সাধারণ স্ট্যাটিক ওয়েবসাইট (শুধু `index.html`)। কোনো বিল্ড বা সার্ভার লাগে না।

## ফাইল
- `index.html` — পুরো সাইট
- `vercel.json` — Vercel-এর সেটিং (ঐচ্ছিক)

## GitHub-এ আপলোড
1. github.com-এ লগইন করে **New repository** চাপুন, নাম দিন (যেমন `voter-slip-maker`), **Create repository** চাপুন।
2. **uploading an existing file** লিংকে চাপুন।
3. `index.html`, `vercel.json` ও `README.md` টেনে এনে ছেড়ে দিন, তারপর **Commit changes** চাপুন।

## Vercel-এ লাইভ
1. vercel.com-এ **Continue with GitHub** দিয়ে লগইন করুন।
2. **Add New → Project** চাপুন, `voter-slip-maker` রিপোজিটরি বেছে **Import** চাপুন।
3. Framework Preset: **Other** রাখুন, কিছু বদলাবেন না, **Deploy** চাপুন।
4. এক মিনিটের মধ্যে `https://আপনার-নাম.vercel.app` লিংক পাবেন।

## নিজের ডোমেইন
Vercel-এ Project → Settings → Domains থেকে ডোমেইন যুক্ত করুন এবং সেখানে দেখানো DNS রেকর্ড ডোমেইন প্রদানকারীর কাছে বসান।

## আপডেট করতে
GitHub-এ `index.html` খুলে পেন্সিল আইকনে এডিট করে Commit করুন। Vercel নিজে থেকে নতুন সংস্করণ লাইভ করে দেবে।

## জানা দরকার
- সাইট ইন্টারনেট থেকে ফন্ট, PDF ও PDF-তৈরির লাইব্রেরি (cdnjs, Google Fonts) লোড করে, তাই ভিজিটরের নেট লাগবে।
- সব তথ্য ও ছবি ভিজিটরের ব্রাউজারেই থাকে, কোনো সার্ভারে যায় না।
- ভোটার তালিকা: PDF (লেখা-যুক্ত), CSV বা পেস্ট। স্ক্যান করা ছবির মতো PDF পড়া যাবে না।
- বিজ্ঞাপনের কোড বসাতে `index.html`-এ `AD SLOT` লেখা মন্তব্যের জায়গা ব্যবহার করুন।
- গাইডলাইন ভিডিও দিতে `var GUIDE_VIDEO=""`-এ YouTube ভিডিওর ID বসান।
