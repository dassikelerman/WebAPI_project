# WebAPI_project
webAPI project 

# 🎓 Student Management API

מערכת **Web API** מבוססת **.NET** לניהול סטודנטים.  
מאפשרת ליצור, לקרוא, לעדכן ולמחוק סטודנטים (CRUD) ולנהל את רשימת הציונים שלהם.

---

## 📌 תכונות עיקריות

- ניהול סטודנטים:
  - **ID** – מזהה ייחודי אוטומטי
  - **Name** – שם הסטודנט
  - **Grades** – רשימת ציונים
- פעולות CRUD מלאות:
  - יצירה, קריאה, עדכון ומחיקה
- מבוסס RESTful API
- פורמט JSON
- תמיכה בשגיאות והחזרת קודים מותאמים (400, 404, 500)

---

## 🛠 טכנולוגיות

- .NET 7 / .NET Core
- C#
- ASP.NET Core Web API
- In-Memory Database (ניתן לשדרג למסד נתונים אמיתי)
- Swagger / OpenAPI

---

## 📂 מבנה הפרויקט


## 🔹 מודל הנתונים

```csharp
public class Student
{
    public int Id { get; set; }             
    public string Name { get; set; }        
    public List<double> Grades { get; set; } = new List<double>();

## 🔹Endpoints


}| Method | URL                  | תיאור             | קוד הצלחה | דוגמא                                       |
| ------ | -------------------- | ----------------- | --------- | ------------------------------------------- |
| GET    | `/api/students`      | כל הסטודנטים      | 200       | `[{"id":1,"name":"יוסי","grades":[85,90]}]` |
| GET    | `/api/students/{id}` | סטודנט לפי ID     | 200 / 404 | `{"id":1,"name":"יוסי","grades":[85,90]}`   |
| POST   | `/api/students`      | יצירת סטודנט חדש  | 201       | `{"name":"דנה","grades":[88,91]}`           |
| PUT    | `/api/students/{id}` | עדכון סטודנט קיים | 200 / 404 | `{"name":"דנה","grades":[88,91,95]}`        |
| DELETE | `/api/students/{id}` | מחיקת סטודנט      | 200 / 404 | `{"message":"Student deleted."}`            |

דוגמאות API
1️⃣ קבלת כל הסטודנטים
GET /api/students

[
  {"id":1,"name":"יוסי כהן","grades":[85,92,78]},
  {"id":2,"name":"נועה לוי","grades":[90,88,95]}
]

2️⃣ קבלת סטודנט לפי ID
GET /api/students/1


תשובה 200:

{"id":1,"name":"יוסי כהן","grades":[85,92,78]}


שגיאה 404:

{"error":"Student with ID 99 not found."}

3️⃣ יצירת סטודנט חדש
POST /api/students


בקשה:

{"name":"דנה ישראלי","grades":[88,91]}


תשובה 201:

{"id":3,"name":"דנה ישראלי","grades":[88,91]}


שגיאה 400:

{"error":"Name field is required."}

4️⃣ עדכון סטודנט
PUT /api/students/3


בקשה:

{"name":"דנה ישראלי","grades":[88,91,95]}


תשובה 200:

{"id":3,"name":"דנה ישראלי","grades":[88,91,95]}


שגיאה 404:

{"error":"Student with ID 99 not found."}

5️⃣ מחיקת סטודנט
DELETE /api/students/3


תשובה 200:

{"message":"Student with ID 3 deleted successfully."}


שגיאה 404:

{"error":"Student with ID 99 not found."}

🚀 הפעלת הפרויקט

ודאי שיש לך .NET SDK 7.

פתחי את הפרויקט ב-Visual Studio או ב-CLI.

הרצי את הפרויקט:

dotnet run


כתובת ה-API:

https://localhost:5001
http://localhost:5000


בדיקה דרך Swagger:

https://localhost:5001/swagger

🔹 הרחבות אפשריות

חיבור למסד נתונים אמיתי

אימות משתמשים (JWT/OAuth)

חישוב ממוצע ציונים

סינון ומיון

Pagination לרשימות גדולות

