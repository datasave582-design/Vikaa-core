# Vikaa Core - Final

Files: index.html (home), admin.html (admin dashboard), firestore.rules, .nojekyll
CSS aur JavaScript dono pages ke andar hain. assets folder ki zarurat nahi.

## 1. Apni details (index.html)
index.html kholkar CONTACT wali line mein apna PHONE, WHATSAPP aur EMAIL likhein.
WHATSAPP country code ke saath, + aur space ke bina (jaise 919876543210).
Isi se upar wala floating WhatsApp button aur Contact section bhi chalta hai.

## 2. Firebase (project: vikaa-82c18)
1. Authentication > Sign-in method > Google ON.
2. Authentication > Settings > Authorized domains > apna USERNAME.github.io add karein.
3. Firestore Database > Create database.
4. firestore.rules mein PUT_ADMIN_GMAIL_HERE ki jagah apna admin Gmail likhein,
   phir Firestore > Rules mein poora paste karke Publish karein.

## 3. GitHub Pages
Saari files repository ke root mein upload karein (index.html root mein ho).
Settings > Pages > Deploy from a branch > main > /root.

## 4. Use
- Admin: /admin.html par admin Gmail se login. Pehle "Default categories add karein", phir software add karein
  (naam, description, category, demo link, thumbnail image).
- Customer: Google login > naam + mobile save > Open demo.
- Dashboard: unique visitors, page visits, customers, demo clicks, enquiries, sabse zyada dekha gaya demo.

## Login na chale to
- Firebase > Authentication > Sign-in method > Google ON hona chahiye.
- Authorized domains mein USERNAME.github.io (aur custom domain) add karein.
- WhatsApp/Instagram ke andar site na kholein: Chrome ya Safari mein kholein (site khud Chrome ka button dikhati hai).
- Login fail hone par laal box mein error code dikhta hai, wahi bhej dein.


## Important: Demo / Preview only
Website par dikhaye gaye sabhi software pages sirf DEMO / PREVIEW ke liye hain. Inmein kuch features, design, sample data, integrations ya settings limited ho sakti hain. Demo mein dikhne wali kami ko final product ki kami na samjhein. Har customer ka final software uski requirements aur agreed features ke hisab se alag se develop/configure aur test kiya jayega. Delivery ke samay complete READY TO USE product diya jayega. Final features, timeline aur scope development se pehle customer ke saath confirm honge.
