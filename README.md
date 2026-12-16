# دليني

دليل عربي للأماكن والمحال، بواجهة حمراء وبيضاء.

## تشغيل الموقع

يُنشر `index.html` تلقائيًا على GitHub Pages عند الدفع إلى فرع `main`.

## إعداد Firebase

يتطلب نشر الأماكن ومشاركتها بين المستخدمين مشروع Firebase:

1. أنشئ تطبيق ويب في Firebase Console.
2. فعّل Anonymous sign-in وأنشئ Firestore Database.
3. أضف إعدادات تطبيق الويب في `index.html` داخل `FIREBASE_CONFIG`.
4. انشر محتوى `firestore.rules` إلى Firestore من تبويب Rules.

إعدادات Firebase الخاصة بتطبيق الويب ليست مفاتيح خدمة سرية. لا تضع Service Account key أو أسرارًا في هذا المستودع العام.
