আমার ওভার টাইম (MY OVERTIME)
===============================

ফাইলসমূহ:
- index.html: মূল অ্যাপ
- manifest.json: ইনস্টলযোগ্য অ্যাপের পরিচিতি
- sw.js: অফলাইন ক্যাশ
- icon-192.png / icon-512.png: অ্যাপ আইকন

গুরুত্বপূর্ণ:
এই সংস্করণে প্রতিটি ব্যবহারকারীর হিসাব তার নিজের ব্রাউজার/ডিভাইসে localStorage-এ থাকে।
কোনো অ্যাকাউন্ট বা ক্লাউড সিঙ্ক নেই। একই ডিভাইস/ব্রাউজারের ডেটা মুছে গেলে হিসাব হারাতে পারে।
ব্যবহারকারীদের হিসাব একে অপরের সঙ্গে শেয়ার হয় না।

সবার জন্য প্রকাশ ও ইনস্টল:
1. ZIP ফাইলটি Extract করুন।
2. GitHub-এ নতুন Public repository তৈরি করুন (যেমন my-overtime)।
3. এই ZIP-এর ভেতরের পাঁচটি ফাইল repository-র মূল জায়গায় Upload করুন।
4. Repository > Settings > Pages > Deploy from a branch নির্বাচন করুন।
5. Branch: main এবং folder: /(root) নির্বাচন করে Save করুন।
6. প্রকাশিত https://YOUR-USERNAME.github.io/my-overtime/ লিংক মোবাইলে খুলুন।
7. Chrome menu > Add to Home screen / Install app চাপুন।

নোট: GitHub Pages-এ HTTPS থাকায় PWA ইনস্টল ও অফলাইন ক্যাশ কাজ করতে পারে।
এটি সাধারণ ওয়েব অ্যাপ/PWA, Play Store-এ প্রকাশিত Android APK নয়।
