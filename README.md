# JEWELRY SITE BETA

![תצוגה מקדימה](preview.jpg)

סטודיו תכשיטים בתלת־ממד, גרסת בטא.
בונים תכשיט בחמישה שלבים: סוג תכשיט, גוון זהב, סגנון, צורת אבן ודגם. המצלמה זזה בכל שלב, ובסוף מתקבל התכשיט השלם עם כל הפרטים שלו.
באתר 407 דגמים ב־25 סגנונות של טבעות, עגילים, שרשראות וצמידים.

## מה יש בתיקייה

| קובץ | מה הוא |
|---|---|
| `index.html` | כל האתר בקובץ אחד |
| `vendor/three.module.min.js` | ספריית Three.js 0.170.0. היא שמורה בתיקייה כדי שהאתר לא יהיה תלוי ב־CDN |
| `vendor/three-LICENSE.txt` | רישיון MIT של Three.js |
| `favicon.svg` | האייקון של הלשונית בדפדפן |
| `preview.jpg` | צילום המסך שמוצג בעמוד הזה |

## העלאה ל־GitHub Pages

1. ב־GitHub לוחצים **New repository**, נותנים שם (למשל `jewelry-site-beta`) ובוחרים **Public**.
2. בעמוד המאגר לוחצים **Add file ← Upload files**, גוררים פנימה את כל התוכן של התיקייה (כולל התיקייה `vendor`) ולוחצים **Commit changes**.
3. נכנסים ל־**Settings ← Pages**. תחת **Source** בוחרים **Deploy from a branch**, ואז את הענף `main` ואת `/ (root)`, ולוחצים **Save**.
4. אחרי דקה או שתיים האתר עולה בכתובת:
   `https://USERNAME.github.io/jewelry-site-beta/`

בחשבון GitHub חינמי, Pages עובד רק במאגר ציבורי.

## הרצה מקומית

לחיצה כפולה על `index.html` לא תעבוד, כי הדפדפן חוסם מודולים שנטענים מקבצים מקומיים. צריך שרת קטן:

```bash
python3 -m http.server 8000
```

ואז פותחים בדפדפן `http://localhost:8000`.

## רישיונות

- **התוכן נוצר בקוד.** התכשיטים, האבנים, ההשתקפויות, הצללים והצלילים נוצרים בזמן אמת. אין באתר תמונות, מודלים תלת־ממדיים או קבצי סאונד.
- **Three.js:** רישיון MIT. הנוסח המלא נמצא ב־`vendor/three-LICENSE.txt`.
- **גופנים:** Syne,‏ Assistant,‏ Bellefair ו־Cormorant Garamond נטענים מ־Google Fonts, וכולם ברישיון SIL Open Font License 1.1.
