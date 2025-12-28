PowerShell Runner הוראות התקנה

התקנה מהירה
1) טען את התוסף: פתח chrome://extensions או edge://extensions או Brave://extensions, הפעל מצב מפתחים, בחר Load unpacked ובחר את התיקיה extension.
2) העתק את מזהה התוסף שמופיע בכרטיס התוסף (Extension ID).
3) התקן את ה-host: הרץ PSHost\install.bat והדבק את המזהה כשהוא מבקש.
   הסקריפט יוצר את PSHost\nm_host.json ורושם את ה-host לרישום (Chrome/Edge/Brave).
4) טען מחדש את התוסף (Reload).

בדיקה מהירה
- כנס לhttps://chatgpt.com בקש ממנו קוד powershell כלשהו ונסה להריץ את הקוד מהתוסף ולוודא שהפקודה מגיעה ל-PowerShell.

פתרון תקלות נפוצות
- "Specified native messaging host not found": ודא ש-PSHost.exe נמצא ליד install.bat והריץ שוב את install.bat.
- "Could not establish connection. Receiving end does not exist": טען מחדש את התוסף (Enable/Reload).

דפדפנים נתמכים
- Chrome / Edge / Brave
