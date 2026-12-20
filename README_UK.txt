BMST Android APK — проєкт для збірки
=====================================

ЩО ЦЕ
Android-застосунок-оболонка (WebView), який відкриває поточний BMST Netlify сайт
у повноекранному вікні Android. Він використовує той самий вебсайт і Supabase,
тому не створює окремої бази даних.

ВАЖЛИВО
Цей ZIP — Android Studio/Gradle проєкт, НЕ готовий APK.
У поточному середовищі немає Android SDK/Gradle, тому APK тут скомпілювати неможливо.

ЯК ОТРИМАТИ APK ЧЕРЕЗ GITHUB ACTIONS
1. Створи новий порожній GitHub repository.
2. Завантаж сюди всі файли з цього ZIP, зберігаючи структуру папок.
3. Відкрий вкладку Actions і дозволь GitHub Actions, якщо попросить.
4. Запусти workflow "Build BMST APK" кнопкою Run workflow (або зроби push у main).
5. Після успішної збірки відкрий завершений workflow → Artifacts → BMST-debug-APK.
6. Завантаж ZIP-артефакт, розпакуй його та встанови app-debug.apk на Android.
   Якщо Android запитає — дозволь встановлення з цього джерела.

ПАКЕТ
Application ID: com.bmst.mobile
Версія: 1.0 (debug build)
Мінімальна Android: 6.0 (API 23)
Поточна адреса сайту: https://prismatic-manatee-bfb5d1.netlify.app/

ЯК ОНОВЛЮЄТЬСЯ ВМІСТ
Застосунок завантажує сайт з Netlify при відкритті. Оновлення сайту на Netlify
відображатимуться в APK без повторної збірки, якщо не змінювати Android-оболонку.

БЕЗПЕКА
У проєкті немає Supabase service_role/secret ключа. Не додавай такі ключі в Android або
браузерний код. Застосунок дозволяє HTTPS-запити; зовнішні сайти відкриває у браузері.
