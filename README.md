# Vikaa Core — GitHub Pages + Firebase (fixed)

Do alag pages: **index.html** (customer home page) aur **admin.html** (admin dashboard).

## 1. Admin Gmail (sirf 2 jagah)
1. `assets/config.js` mein `PUT_ADMIN_GMAIL_HERE` ki jagah apna Gmail likhein.
2. `firestore.rules` mein bhi `PUT_ADMIN_GMAIL_HERE` ki jagah wahi Gmail likhein.

## 2. Firebase setup (project: vikaa-82c18)
1. Authentication > Sign-in method > **Google** enable karein.
2. Authentication > Settings > Authorized domains > `AAPKA-USERNAME.github.io` add karein.
3. Firestore Database > Create database.
4. Firestore > Rules > `firestore.rules` ka poora content paste karke **Publish** karein.
5. Firebase Storage ki zarurat nahi hai (images ab Firestore mein save hoti hain).

## 3. GitHub Pages
Repository mein saari files upload karein (index.html root mein), Settings > Pages > Deploy from branch > main > /root.

## 4. Use
- Admin: `.../admin.html` par admin Gmail se login. Pehle "Default categories add karein" dabayein, phir software add karein.
- Customer: Google login, mobile number save, phir demo khulta hai.
- Dashboard: unique visitors, page visits, customers, demo clicks, sabse zyada dekha gaya demo.
- Contact button: `assets/config.js` mein `WHATSAPP_LINK`.
