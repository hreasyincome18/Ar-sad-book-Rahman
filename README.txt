দুটি আলাদা অ্যাপ:
  reader/  -> পাঠকের অ্যাপ (শুধু পড়া যায়, অ্যাডমিনের কোনো কোড নেই)
  admin/   -> অ্যাডমিন অ্যাপ (ইমেইল-পাসওয়ার্ড দিয়ে ঢুকতে হয়)

দুটোই একই Firebase ডাটাবেসের boi/main জায়গায় লেখে/পড়ে।

ধাপ:
1) Firebase কনসোল > Authentication > Email/Password চালু করে নিজের অ্যাকাউন্ট বানান, UID কপি করুন।
2) database.rules.json এর boi অংশ আপনার Realtime Database Rules এ যোগ করুন (UID বসিয়ে)।
3) হোস্টিং (ফ্রি): Firebase কনসোল > Hosting > "Add another site" দিয়ে দুটি সাইট বানান (যেমন mybook ও mybook-admin)।
   তারপর টার্মিনালে:
     firebase target:apply hosting reader mybook
     firebase target:apply hosting admin mybook-admin
     firebase deploy --only hosting
   অথবা GitHub Pages এ reader ও admin ফোল্ডার আলাদা রিপোতে তুলুন।
4) APK: শুধু reader সাইটের লিংক pwabuilder.com এ দিন। admin লিংক কাউকে দেবেন না।

APK বানানো ও সবার জন্য ডাউনলোড (ফ্রি):
 1) pwabuilder.com এ reader সাইটের লিংক দিন > Package For Stores > Android > Generate/Download।
 2) জিপের ভেতরের .apk ফাইলের নাম boi.apk করে reader/ ফোল্ডারে (index.html এর পাশে) রাখুন।
    (সাথের signing key ফাইল ও পাসওয়ার্ড নিরাপদে রাখুন, আপডেটে লাগবে)
 3) আবার deploy করুন। পাঠকের সাইটের প্রচ্ছদে "APK ডাউনলোড" বোতাম কাজ করবে।
