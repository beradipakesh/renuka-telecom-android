# RENuka Due Manager — Android APK

এই ফোল্ডারে Supabase Cloud-যুক্ত Due Manager HTML-কে Capacitor দিয়ে Android অ্যাপে প্যাকেজ করার সোর্স রাখা হয়েছে।

Build workflow: repository root-এর `.github/workflows/build-due-manager-apk.yml`।
GitHub → Actions → Build RENuka Due Manager APK → Run workflow চালালে APK artifact তৈরি হবে।

সতর্কতা:
- প্রথম build হলো debug APK; release APK-এর জন্য আলাদা signing key দরকার।
- বর্তমান HTML-এর রিমাইন্ডার অ্যাপ খোলা থাকলে পরীক্ষা হয়; বন্ধ অবস্থায় নির্ভরযোগ্য background alert তৈরি করে না।
- APK বাস্তব ফোনে পরীক্ষা না করে live হিসাবের জন্য নির্ভর করবেন না।
- Supabase service-role/secret key কখনো অ্যাপের মধ্যে রাখা যাবে না।
