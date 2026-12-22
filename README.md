# Minar Bot

একটাই ফাইলের (index.html) ওয়েব অ্যাপ। একই লিংক ব্রাউজারে ওয়েবসাইট হিসেবে খোলে, আবার ফোনের হোম স্ক্রিনে অ্যাপ হিসেবেও ইনস্টল করা যায়।

## GitHub Pages-এ চালু করার ধাপ
1. github.com এ নতুন রিপোজিটরি বানান (নাম যেমন `minar-bot`, Public)।
2. এই ফোল্ডারের সব ফাইল আপলোড করুন (index.html, sw.js, manifest.webmanifest, icon-*.png, .nojekyll, README.md)।
3. রিপোজিটরির Settings > Pages এ যান। Source: "Deploy from a branch", Branch: `main`, Folder: `/ (root)` বেছে Save করুন।
4. এক-দুই মিনিট পর লিংক পাবেন: `https://আপনার-ইউজারনেম.github.io/minar-bot/`। এটাই আপনার ওয়েবসাইট।

## অ্যাপ হিসেবে ইনস্টল
- অ্যান্ড্রয়েড (Chrome): লিংক খুলে মেনু > "Install app" বা "Add to Home screen"। অথবা অ্যাপের ভেতরে "i" বোতাম চেপে "অ্যাপ হিসেবে ইনস্টল করুন"।
- আইফোন (Safari): Share > "Add to Home Screen"।
- APK চাইলে লিংকটা pwabuilder.com এ দিয়ে Android প্যাকেজ বানানো যায়।

## আপডেট দেওয়ার নিয়ম
index.html বদলে রিপোজিটরিতে আবার আপলোড করুন। অ্যাপ পরের বার খোলার সময় নিজে নতুন ভার্সন নেবে। বড় পরিবর্তনে sw.js এর `minar-v2` কে `minar-v3` করে দিন।

## সেটিং (index.html এর উপরের দিকে, script এর শুরুতে)
- `ADMIN_PASS` : অ্যাডমিন পাসওয়ার্ড। মেম্বারদের ফাইলে/লিংকে অন্য কিছু নেই, তবে পাসওয়ার্ড বদলে রাখুন।
- `KEY_SECRET` : বদলালে আগের সব কী অচল হবে।
- `CLOUD_URL` : ফায়ারবেস Realtime Database লিংক। কী হিস্ট্রি, এক কী এক ডিভাইস, ব্যবহৃত/অব্যবহৃত, আইপি ও বটের নাম এখানে থাকে।
- `TELEGRAM_URL` : সাপোর্ট চ্যানেল।

## সতর্কতা
- সিগন্যাল র‍্যান্ডম গণনায় তৈরি, জেতার নিশ্চয়তা নেই।
- GitHub Pages সবার জন্য খোলা, আর index.html এর কোড যে কেউ দেখতে পারে। তাই `ADMIN_PASS` সহজ রাখবেন না।
- ফায়ারবেস Rules খোলা (read/write true) থাকলে ডেটাবেস লিংক জানা যে কেউ ডেটা বদলাতে পারে। লিংক গোপন রাখুন।

## নিরাপদ অ্যাডমিন সেটআপ (ফায়ারবেস Authentication)
1. Firebase Console > Build > Authentication > Sign-in method > Email/Password চালু করুন।
2. Users > Add user এ আপনার ইমেইল ও পাসওয়ার্ড দিয়ে অ্যাডমিন বানান। Settings > User actions এ "Enable create (sign-up)" বন্ধ করে দিন।
3. Project settings > General > Web API Key কপি করে index.html এ `var FIREBASE_API_KEY='';` এর ভেতরে বসান।
4. Build > Realtime Database > Rules এ `database.rules.json` এর লেখা বসান (ইমেইল আগে থেকেই shminar43@gmail.com বসানো আছে) এবং Publish করুন। (Cloud Firestore নয়, Realtime Database।)
5. লগইন পেজে "অ্যাডমিন লগইন" থেকে ইমেইল ও পাসওয়ার্ড দিয়ে ঢুকুন।


## আপডেট: Firebase Rules (জরুরি, একবার করতে হবে)
এই সংস্করণে সব ডিভাইস একই সিগন্যাল ও একই জমানো রেজাল্ট ব্যবহার করে। এজন্য Realtime Database Rules নতুন করে বসাতে হবে:
1. Firebase Console > Realtime Database > Rules
2. `database.rules.json` ফাইলের পুরো লেখা কপি করে বসান
3. Publish চাপুন
না করলে অ্যাপ আগের মতোই চলবে, তবে প্রতিটা ডিভাইস নিজের মতো সিগন্যাল বানাবে।
