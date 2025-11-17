# tryhackme-linux-fundamentals
 This repository contains my personal notes and practice steps from the TryHackMe "Linux Fundamentals" room.
# Linux Fundamentals – TryHackMe

## 📌 Overview
This repository contains my personal notes and practice steps from the TryHackMe "Linux Fundamentals" room.

## 🔍 Skills Learned
- SSH remote access  
- Linux filesystem navigation  
- File permissions  
- Root directories  
- User switching  
- Basic commands: ls, cd, rm, touch, mkdir, file, cp, mv  

## 🧪 Examples of Commands Used
```bash
ssh tryhackme@MACHINE_IP
ls -l
rm -R folder
file unknown1


מהו SSH ולמה הוא משמש?
SSH (Secure Shell) הוא פרוטוקול תקשורת מאובטח שמאפשר להתחבר למחשב מרוחק (בדרך כלל לינוקס) ולהריץ עליו פקודות דרך שורת הפקודה.
🎯 מה המטרה של SSH?
	· לאפשר שליטה מרחוק על מחשבים ושרתים.
	· לעבוד על מחשב שנמצא בצד השני של העולם כאילו אתה יושב לידו.
	· לבצע פעולות כמו התקנות, הגדרות, ניהול קבצים, בדיקות אבטחה ועוד.
🛡️ איך SSH מאובטח?
SSH מצפין את כל המידע שעובר בין הצדדים:
	· כל פקודה שאתה שולח → מוצפנת
	· מגיעה לשרת → מפוענחת
	· התשובה שמתקבלת → שוב מוצפנת בדרך אליך
זה מגן מפני האזנה, יירוט ותקיפות רשת.
 

🧩 איך משתמשים ב־SSH?
פקודת הבסיס נראית כך:
ssh USERNAME@IP_ADDRESS
לדוגמה:

ssh tryhackme@10.10.200.150

<img width="665" height="683" alt="image" src="https://github.com/user-attachments/assets/9322f925-0bdf-4b20-9222-f14431bd4f99" />

מה צריך כדי להתחבר?
	1. כתובת IP של השרת המרוחק
	2. שם משתמש תקין
	3. סיסמה או מפתח שמאמת אותך
לאחר התחברות מוצלחת – כל פקודה שאתה מריץ מתבצעת על השרת, לא אצלך.
 

📌 למה SSH חשוב בעולם הסייבר?
	· זה כלי בסיסי לניהול שרתים.
	· משמש בבדיקות חדירה, ניהול מערכות, DevOps, ו־SOC.
	· מאפשר גישה מרחוק בצורה בטוחה במערכות לינוקס.
	· מאפשר לבצע פעולות מתקדמות כמו העברת קבצים (SCP), פורוורדינג של פורטים, טונלים ועוד.
<img width="1168" height="1937" alt="image" src="https://github.com/user-attachments/assets/8c0036c7-2b73-44f7-b364-389c6c85d7ce" />








תוגן עניינים
	1- Introduction to Flags and Switches
	2- Filesystem Interaction Continued
	3-   permissions 101
	4- Common directories


ב־Linux יש פקודות (commands) רבות, והן בדרך כלל מקבלות ארגומנטים – נקראים דגלים (flags) או מתגים (switches) – שמרחיבים או משנים את ההתנהגות הרגילה של הפקודה.
🔹 לדוגמה:

ls מציג את הקבצים בתיקייה, אבל לא מציג קבצים מוסתרים.

<img width="788" height="636" alt="image" src="https://github.com/user-attachments/assets/d13ea554-f7ca-41bb-beff-979453d73ffd" />

שימוש בדגל -a מציג גם קבצים שמתחילים בנקודה (.), שהם קבצים מוסתרים.



🔹 כל פקודה שמקבלת דגלים כמעט תמיד מאפשרת להשתמש ב־
--help

<img width="783" height="747" alt="image" src="https://github.com/user-attachments/assets/aabcaab0-b6af-4c14-b0a0-650fb0a55cfe" />




כדי לראות את כל האפשרויות, דגלים והסברים.
🔹 בנוסף קיימות man pages — תיעוד מלא של כל פקודה.
כדי לראות אותן משתמשים ב־:
man ls
<img width="694" height="660" alt="image" src="https://github.com/user-attachments/assets/804ca531-039e-4e66-aae2-2eb8f06882df" />









Filesystem Interaction Continued


יצירת קבצים ותיקיות
	·  touch file יוצר קובץ ריק.
<img width="765" height="538" alt="image" src="https://github.com/user-attachments/assets/fa9ac4e3-9ff5-43e9-887f-9590d620bad2" />


	
	mkdir folder  יוצר תיקייה חדשה.
<img width="752" height="571" alt="image" src="https://github.com/user-attachments/assets/c3bb6507-a5b2-43f0-9465-505b458d273b" />

	
	




🔹 מחיקת קבצים ותיקיות
	· rm file  מוחק קובץ.
<img width="715" height="238" alt="image" src="https://github.com/user-attachments/assets/176f554b-71cb-4590-8224-0ca5b3b36d34" />

	
	· 
	· rm -R folder  מוחק תיקייה וכל מה שבתוכה (רקורסיבית).
<img width="626" height="108" alt="image" src="https://github.com/user-attachments/assets/4e780415-76b1-4be5-89e1-ed04c993a404" />



🔹 העתקה והעברה
	· cp old new  מעתיק קובץ.
	· mv old new  מעביר או משנה שם של קובץ/תיקייה


🔹 בדיקת סוג קובץ
	· file filename  מציג את סוג הקובץ, בלי קשר לסיומת.
<img width="614" height="405" alt="image" src="https://github.com/user-attachments/assets/5427f35f-9247-44c3-9af7-001ad031da09" />





Pt file

📝 בדיקת משימות – עבודה עם מערכת קבצים בלינוקס (Linux Filesystem Interaction Task)
1. יצירת קובץ בשם "newnote"
שאלה:
כיצד ניצור קובץ חדש בשם newnote?
תשובה:
touch newnote
 

2. זיהוי סוג הקובץ "unknown1" בתיקיית הבית של tryhackme
שאלה:
מה סוג הקובץ unknown1 בתיקיית הבית של המשתמש tryhackme?
תשובה:
ASCII text
 

3. העברת קובץ לתיקייה
שאלה:
כיצד נעביר את הקובץ myfile לתיקייה myfolder?
תשובה:
mv myfile myfolder
 

4. מה התוכן של הקובץ?
שאלה:
מה מכיל הקובץ שסיפקת?
כדי להציג את התוכן:
cat <filename>
📸 יש להוסיף כאן צילום מסך של פלט הפקודה (העתק/הדבק תמונה פה):
⬇️ הוסף את התמונה שלך כאן עבור הדוח ⬇️
 

✔ דוגמה להגדרה בדוח PT



Finding: Basic Linux Filesystem Operations Validation
Summary:
During the assessment, basic Linux filesystem operations were executed to validate command behavior including creation, deletion, movement, and analysis of files.
Evidence:
	· File creation using touch newnote
	· File type identification using file unknown1 → ASCII text
	· File movement using mv myfile myfolder
	· Full file content extracted via cat
📎 Attached Screenshot:

 <img width="580" height="134" alt="image" src="https://github.com/user-attachments/assets/e37249cc-0d6c-4682-b73d-7ec536713f82" />



 
 3- permissions 101



הנה סיכום ברור, קצר ומדויק בעברית של כל מה שהקטע מסביר:
 

📌 סיכום: הרשאות, משתמשים והחלפת משתמשים בלינוקס
במערכת לינוקס, לכל קובץ ותיקייה יש:
	1. בעלים (Owner)
	2. קבוצה (Group)
	3. הרשאות (Permissions) שמחולקות ל־3 פעולות:
			o r – קריאה
			o w – כתיבה
			o x – הרצה
כאשר מריצים:
ls -l
אנחנו רואים שורה ארוכה שמכילה 10 עמודות. שלוש החשובות ביותר:
	· סוג ההרשאות (rwx)
	· שם הבעלים
	· שם הקבוצה
הרשאות קובעות אילו משתמשים יכולים לקרוא, לכתוב או להריץ קובץ, וזה מאפשר שליטה גרנולרית — למשל:
משתמש אחד יכול לשלוט על קובץ, אבל קבוצה יכולה גם לקבל הרשאות שונות על אותו קובץ בלי לפגוע בבעלים.
 

👥 משתמשים וקבוצות – למה זה חשוב?
דוגמה מהעולם האמיתי:
שרת אתר צריך הרשאות כתיבה/קריאה כדי לתפקד, אבל לקוח שמעלה קבצים לאתר לא אמור להיות אותו משתמש של השרת — כדי לא לסכן את כל המערכת.
לכן בלינוקס מפרידים בין משתמשים וקבוצות, ונותנים הרשאות מתאימות לכל אחד.
 

🔐 החלפת משתמשים (su)
כדי לעבור בין משתמשים במערכת לינוקס משתמשים בפקודה:

<img width="587" height="222" alt="image" src="https://github.com/user-attachments/assets/a1b66175-b75f-41c4-9496-15bb6dd6d31b" />

su username
כדי לבצע מעבר מלא שדומה להתחברות אמיתית של המשתמש (כולל טעינת משתני סביבה):
su -l username
ההבדל:
	· su username
→ נכנסים כמשתמש החדש, אבל נשארים בתיקייה הנוכחית.
	· su -l username
→ מתחברים כמו login אמיתי, ומגיעים אוטומטית לתיקיית הבית של המשתמש.
כדי לעבור למשתמש אחר חייבים לדעת:
	1. שם המשתמש
	2. הסיסמה שלו
 

🎯 מה למדנו?
	· איך לקרוא הרשאות של קבצים (ls -l)
	· מה ההבדל בין בעלים לקבוצה
	· למה הרשאות חשובות לאבטחה
	· איך לעבור ממשתמש אחד לשני בלינוקס
	· מה ההבדל בין su לבין su -l
 

4- Common directories.
 

במערכות לינוקס קיימות מספר ספריות Root מרכזיות, שכל אחת מהן ממלאת תפקיד חיוני בתפקוד התקין של המערכת. הכרה של ספריות אלו חיונית לא רק למשתמשי לינוקס, אלא במיוחד לאנשי אבטחת מידע ו־Penetration Testers, משום שהן מהוות מקומות חשובים לאחסון מידע רגיש, לוגים, קבצי מערכת ואזורי עבודה זמניים לתהליכים ולמשתמשים. בהמשך מוצג סיכום תמציתי של ארבע ספריות ה־Root החשובות ביותר: ‎/etc, ‎/var, ‎/root ו־‎/tmp.
 

📌 סיכום הספריות המרכזיות בלינוקס
/etc – ספריית קבצי המערכת
ספרייה זו מכילה קבצי קונפיגורציה מרכזיים של מערכת ההפעלה. בין הקבצים החשובים:
	· passwd – רשימת המשתמשים במערכת
	· shadow – סיסמאות מוצפנות (SHA512)
	· sudoers – קביעת משתמשים וקבוצות שמורשים להריץ פקודות sudo
 

/var – נתונים משתנים של המערכת
קיצור של variable data.
ספרייה זו מאחסנת מידע דינמי המשתנה באופן תדיר, לדוגמה:
	· /var/log – לוגים של שירותים ואפליקציות
	· קבצים זמניים של שירותים
	· נתוני בסיסי נתונים ויישומים
 

/root – תקיית הבית של משתמש העל (root)
זו ספריית הבית הפרטית של משתמש ה־root.
להבדיל ממשתמשים רגילים שנמצאים תחת /home/username, כאן root מקבל ספרייה יעודית אחת:
/root
 

/tmp – ספרייה זמנית (כמו RAM)
ספרייה שתפקידה לאחסן קבצים זמניים בלבד.
מאפיינים מרכזיים:
	· נמחקת אוטומטית בעת אתחול
	· כל משתמש יכול לכתוב בה
	· שימושית להעלאת כלים בזמן בדיקות חדירה
 






















<img width="1088" height="13897" alt="image" src="https://github.com/user-attachments/assets/8b695d8a-7948-431c-8ed4-c4d8e6c72181" />

