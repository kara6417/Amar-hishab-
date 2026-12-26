# Amar Hishab — Firebase Setup

UI ও Demo Mode আগের মতোই আছে। Demo data কখনো Firebase-এ যায় না।
নিজের হিসাব (Demo বন্ধ) Firebase Auth + Cloud Firestore-এ সেভ হয়।

## Data model

- `users/{uid}/parties/{partyId}` — কাস্টমার/সাপ্লায়ার (নাম, মোবাইল, ধরন, opening balance)
- `users/{uid}/transactions/{transactionId}` — সব লেনদেন; প্রতিটিতে `status: "active" | "void"`
  (void করলে doc মুছে যায় না, status বদলায়; restore করলে আবার `active`)
- `users/{uid}/settings/app` — দোকানের নাম, account তালিকা, পণ্য/stock

## তোমাকে যা করতে হবে (একবার)

1. [Firebase Console](https://console.firebase.google.com/)-এ নিজের project খোলো
   (না থাকলে নতুন project বানাও)।
2. **Authentication → Sign-in method → Email/Password** চালু করো।
3. **Firestore Database → Create database** (production mode) বানাও।
4. **Firestore → Rules**-এ গিয়ে `firestore.rules` ফাইলের লেখাটা পুরোটা বসিয়ে **Publish** করো।
5. **Project settings → Your apps → Web app (`</>`)** যোগ করে `firebaseConfig` কপি করো:
   `apiKey, authDomain, projectId, storageBucket, messagingSenderId, appId`
6. Amar Hishab-এ **Demo বন্ধ** করে Firebase setup ঘরে ওই config JSON বসাও।
7. Email ও password দিয়ে account বানাও / login করো।

এরপর থেকে নিজের হিসাব Firestore-এ সেভ হবে। অফলাইনে থাকলে cache থেকে
দেখাবে আর entry queue হয়ে থাকবে; online হলেই sync হয়ে যাবে।

## পুরনো localStorage data

আগের version-এ নিজের হিসাব থাকলে login-এর পর এক tap-এ সেটা
`users/{uid}/parties` ও `users/{uid}/transactions`-এ তোলার option আসবে।
Migration সফল না হওয়া পর্যন্ত local copy মুছবে না।

## ফাইল

- `amar-hishab-2.html` — পুরো prototype-এর এক ফাইলের code (download/copy করা যায়)
- `firestore.rules` — উপরের ধাপ ৪-এর rules
- `firebase-setup.md` — এই নির্দেশনা
