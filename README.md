# 🎂 תזכורת ימי הולדת

אפליקציה למנהלים: תזכורת יומית על ימי הולדת של עובדים (Push או וואטסאפ).

## מבנה
| קובץ | תפקיד |
|---|---|
| `index.html` | כל המסכים והלוגיקה |
| `config.js` | הגדרות Firebase – **הקובץ היחיד שממלאים** |
| `manifest.json` | התקנה למסך הבית |
| `firebase-messaging-sw.js` | קבלת התראות כשהאפליקציה סגורה |
| `icon.png` | אייקון (מומלץ 512×512) |
| `database.rules.json` | כללי אבטחה לבסיס הנתונים |
| `functions/` | קוד השרת: התראה יומית ב-07:00 או 08:00 (לפי בחירת המנהל) + התראת בדיקה |

## עדכון האפליקציה
```
git add .
git commit -m "תיאור השינוי"
git push origin main
```

## העלאת פונקציות השרת וכללי האבטחה (מהמחשב, Firebase CLI)
פעם ראשונה במחשב חדש:
```
npm install -g firebase-tools
firebase login
cp functions/.env.example functions/.env   # ולמלא
cd functions && npm install && cd ..
```
בכל עדכון:
```
node --check functions/index.js
firebase deploy --only functions,database
```
