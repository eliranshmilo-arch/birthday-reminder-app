# תזכורת ימי הולדת – הנחיות לפרויקט

אפליקציית PWA בעברית (RTL) שמזכירה למנהלים בכל בוקר על ימי הולדת של עובדים, ב-Push או בוואטסאפ.
ענה תמיד בעברית. הסבר כל שינוי בקצרה לפני שאתה מבצע אותו.

## ארכיטקטורה
- **אתר:** GitHub Pages – https://eliranshmilo-arch.github.io/birthday-reminder-app/ (מתעדכן אוטומטית אחרי `git push` ל-main)
- **Firebase project:** `birthday-reminder-bef33` (תוכנית Blaze)
  - Authentication – מייל וסיסמה, הרשמה עצמית פתוחה, גישה רק אחרי אישור אדמין
  - Realtime Database – אזור europe-west1
  - Cloud Functions (2nd gen, Node 22) – אזור europe-west1
  - Cloud Messaging – התראות Push

## קבצים
| קובץ | תפקיד |
|---|---|
| `index.html` | כל המסכים, ה-CSS וה-JS בקובץ אחד. Firebase compat SDK 10.13.0 מ-CDN, SheetJS לייבוא Excel |
| `config.js` | הגדרות Firebase ו-VAPID_KEY (ציבוריים, לא סודיים). משמש גם את ה-service worker |
| `firebase-messaging-sw.js` | קבלת Push ברקע |
| `manifest.json`, `icon.png` | התקנה למסך הבית |
| `database.rules.json` | כללי אבטחה |
| `functions/index.js` | `dailyBirthdayAlerts` (07:00 ו-08:00 שעון ישראל), `sendTestNotification`, `onManagerStatusChange` |
| `functions/.env` | APP_URL ופרטי וואטסאפ. **לעולם לא לעלות לגיטהאב** (נמצא ב-.gitignore). ב-deploy האוטומטי נבנה מ-secrets |
| `.github/workflows/firebase-deploy.yml` | deploy אוטומטי של functions ו-database בכל push ל-main |

## מבנה הנתונים
- `employees/{id}` – name, day, month, department, phone, updatedAt, updatedBy (בלי שנת לידה)
- `managers/{uid}` – name, email, phone, channel (`push`/`whatsapp`), notifyHour (7/8), notifyFriday, notifySaturday (true/false, ברירת מחדל false), status (`pending`/`approved`/`rejected`), fcmTokens/{token}: {label, at}
- `admins/{uid}: true` – נקבע רק מהטרמינל: `firebase database:set /admins/<UID> --data true`
- `sentLog/{YYYY-MM-DD}/{uid}` – מונע שליחה כפולה באותו יום

## לוגיקה חשובה
- שישי ושבת: כל מנהל בוחר בהגדרות אם לקבל בהם התראה (`notifyFriday`/`notifySaturday`). יום שכבוי נכלל בתזכורת הקודמת: ברירת מחדל – חמישי מכסה גם שישי ושבת; שישי פעיל ושבת כבויה – שישי מכסה גם שבת.
- 29 בפברואר בשנה לא מעוברת → 28 בפברואר.
- נשלח רק למנהלים מאושרים או לאדמינים, בשעה שבחרו (ברירת מחדל 08:00).
- ערוץ מועדף קודם, ואם נכשל – הערוץ השני.
- כל שדה חדש ב-`employees` חייב להתווסף גם ל-`database.rules.json`, אחרת הכתיבה תיחסם (`$other: false`).

## איך מעלים שינויים
1. בדיקת תחביר לפני כל העלאה: `node --check functions/index.js`
2. אתר (index.html וקבצי האתר):
   ```
   git add .
   git commit -m "<תיאור>"
   git push origin main
   ```
3. שרת וכללי אבטחה (functions/, database.rules.json): עולים אוטומטית אחרי push ל-main דרך GitHub Actions
   (`.github/workflows/firebase-deploy.yml`, secret `FIREBASE_SERVICE_ACCOUNT`). אפשר גם ידנית מהמחשב:
   ```
   firebase deploy --only functions,database
   ```
4. אחרי עדכון: לסגור את האפליקציה בטלפון ולפתוח מחדש כדי שתיטען הגרסה החדשה.

## כללים
- לא לשדרג את `firebase-functions` או את גרסת ה-SDK בלי לשאול קודם.
- לא למחוק נתונים ב-Realtime Database ולא להריץ `database:remove` בלי אישור מפורש.
- טקסטים בממשק – בעברית, בסגנון הקיים (עיצוב זכוכית, כפתורים מעוגלים, אמוג'י בכותרות).
- שינוי ב-functions שמוסיף טריגר חדש עלול להיכשל בפעם הראשונה על הרשאות Eventarc – לחכות כמה דקות ולהריץ deploy שוב.
