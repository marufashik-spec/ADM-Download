<p align="center"><img src="images/logo.png" width="96" alt="ADM logo"></p>

<h1 align="center">ADM — AEverything Download Manager</h1>

<p align="center">Download videos and audio from YouTube, Facebook, Instagram, TikTok, X, Vimeo and 1,000+ more sites. Free.</p>

<p align="center"><a href="../../releases/latest"><b>⬇ Download the latest version</b></a></p>

<p align="center"><img src="images/screenshot.jpg" width="720" alt="ADM screenshot"></p>

> **Test version.** ADM is being tested by a small group. Please report anything odd to the person who sent you this link.

---

## বাংলা

### ইনস্টল
1. ওপরের **Download the latest version** লিংকে যান, তারপর **ADM-Setup-x.y.z.exe** নামান।
2. ফাইলটা চালান। Windows যদি নীল রঙের "Windows protected your PC" দেখায়, তাহলে **More info → Run anyway** চাপুন। (ADM এখনো পেইড ডিজিটাল সার্টিফিকেট দিয়ে সই করা নয়, তাই এমনটা দেখায়।)
3. ইনস্টল শেষ। ADM পিসি চালুর সাথে চুপচাপ ট্রেতে চালু থাকে।

### ব্রাউজার এক্সটেনশন (ভিডিওর ওপর Download বাটন)
1. Chrome-এ `chrome://extensions` খুলুন (Edge-এ `edge://extensions`)।
2. **Developer mode** চালু করুন।
3. **Load unpacked** চাপুন, তারপর এই ফোল্ডারটা বেছে নিন:
   `C:\Users\<আপনার নাম>\AppData\Local\Programs\ADM\extension`
4. যেকোনো ভিডিওর ওপর মাউস নিলে **Download** বাটন আসবে।

### আপডেট
ADM নিজেই দিনে একবার নতুন ভার্সন খোঁজে। পেলে ওপরে সবুজ **Update** বাটন আসে, চাপলেই হালনাগাদ হয়ে যায়। নতুন করে ডাউনলোড করতে হয় না। প্রতিটা আপডেট ডিজিটালি সই করা; সই না মিললে ADM সেটা বসায় না। এক্সটেনশনে নতুন কিছু এলে `chrome://extensions`-এ ADM-এর রিলোড (⟳) বাটনে একবার চাপ দিন।

### দরকারি কথা
- ADM বন্ধ করলে (×) সেটা ট্রেতে চলে যায়, ডাউনলোড চলতে থাকে। পুরো বন্ধ করতে ট্রে আইকনে রাইট-ক্লিক → **Quit ADM**।
- ফাইল যায় আপনার **Downloads** ফোল্ডারে। Settings থেকে বদলানো যায়।
- শুধু সেসব ভিডিও নামান যেগুলো নামানোর অধিকার আপনার আছে।

---

## English

### Install
1. Open **Download the latest version** above and get **ADM-Setup-x.y.z.exe**.
2. Run it. If Windows shows "Windows protected your PC", click **More info → Run anyway** (ADM is not signed with a paid certificate yet).
3. Done. ADM starts quietly in the tray when Windows starts.

### Browser extension (Download button on videos)
1. Open `chrome://extensions` (or `edge://extensions`).
2. Turn on **Developer mode**.
3. Click **Load unpacked** and pick:
   `C:\Users\<your name>\AppData\Local\Programs\ADM\extension`
4. Hover any video: a **Download** button appears.

### Updates
ADM checks once a day. When a new version is out, a green **Update** button appears; one click updates it, no new download needed. Every update is digitally signed, and ADM refuses one whose signature does not match. If the extension changed, press its reload (⟳) button on `chrome://extensions` once.

### Good to know
- Closing ADM (×) keeps it in the tray and downloads keep going. To quit: right-click the tray icon → **Quit ADM**.
- Files go to your **Downloads** folder; change it in Settings.
- Only download what you have the right to download.

---

ADM uses [yt-dlp](https://github.com/yt-dlp/yt-dlp) (Unlicense) and [FFmpeg](https://ffmpeg.org) (GPL, essentials build by gyan.dev). Their licenses are included in the installer. FFmpeg source code: <https://ffmpeg.org/download.html> (build used: <https://www.gyan.dev/ffmpeg/builds/>).

© AEverything. All rights reserved. The ADM app itself is not open source.
