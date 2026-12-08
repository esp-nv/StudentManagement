
# 🎓 StudentManagement System (ASP.NET Core MVC)

A web application for managing academic workflows, study programs, courses, scheduled course offerings, and student enrollments, built with **ASP.NET Core MVC**, **Entity Framework Core**, and **Microsoft SQL Server**.

🚀 **Project Evolution:** Started as a basic CRUD prototype and evolved into a structured multi-layered system featuring a realistic academic hierarchy, 14 Code-First migrations, dual-layer data integrity (application model + SQL Server constraints), and a detailed engineering log of every architectural decision.

---

## 🏗 Domain Architecture & Relational Model

The system separates the general curriculum (``Course``) from its scheduled instances with specific dates and capacity (``CourseOffering``), as well as the lifecycle of each student enrollment (``Enrollment``):

```text
Area 
 └── 1 : N ──► StudyProgram
                └── 1 : N ──► Module
                               └── N : N ──► Course
                                              └── 1 : N ──► CourseOffering
                                                             └── 1 : N ──► Enrollment
                                                                            ▲
                                                                            │ N : 1
                                                                          Student
```

### 🛡 Defense in Depth & Business Rules

* **Duplicate Enrollment Protection:** A composite unique index in SQL Server (``IX_Enrollments_StudentId_CourseOfferingId``) enforces at the database level that a student cannot be enrolled twice in the same course offering.
* **Date Range Validation (EndDate >= StartDate):** Dual validation via ``IValidatableObject`` (``yield return``) at the application layer and a database ``CHECK CONSTRAINT`` (``CK_CourseOffering_EndDate_After_StartDate``).
* **Capacity Management:** Only enrollments with status Active occupy seats from Capacity (``while Pending``, ``Cancelled``, ``Completed``, ``Failed``, and ``NotAttended`` do not block available spots).
* **Data Integrity Protection (Soft Delete & Restrict):** Globally configured ``DeleteBehavior.Restrict`` (``ON DELETE NO ACTION``) across all foreign keys combined with an ``IsDeleted`` soft-delete flag.

---

## 📂 Repository Structure

* **StudentManagement/** — Main ASP.NET Core MVC application:
	* **Controllers/** — HTTP request handling (``Students``, ``Courses``, ``CourseOfferings``, ``Enrollments``).
	* **Services/ & Services/Interfaces/** — Isolated business logic and contracts (``IStudentService``, ``ICourseService``, ``ICourseOfferingService``, ``IEnrollmentService``).
	* **Data/ & Migrations/** — ``ApplicationDbContext`` and 14 incremental Code-First EF Core migrations.
	* **Models/ & ViewModels/** — Domain entities and dedicated ViewModels.
	* **Common/** — Centralized constants (``Constants/``), enumerations (``EnrollmentStatus``), and validation messages.
* **DevelopmentLog/** — Chronological log of development progress and technical decisions.
* **HistoricalNotes/BG/** — Detailed architectural analyses and rationales (in Bulgarian).
* **ProjectChecklist/** — Structured verification checklists by development stage.

--- 

## 🛠 Tech Stack

* **Backend:** C# 12, .NET 8, ASP.NET Core MVC, Dependency Injection
* **Database & ORM:** Microsoft SQL Server, Entity Framework Core (Code-First, Fluent API, LINQ)
* **Frontend:** Razor Views, HTML5, CSS3, Bootstrap 5, JavaScript
* **License:** MIT License

---

## 🗺 Roadmap (V1 ➔ V2)


### ✅ Version 1 (Current Foundation — Core Academic Engine)

- [x] Hierarchical domain model of 7 related entities and 14 EF Core migrations
- [x] Separation of concerns via Services/Interfaces and ViewModels
- [x] Two-tier validation and SQL Server level constraints
- [x] Full CRUD operations for students, courses, and course offerings
- [ ] Filtering, searching, and pagination of records
- [ ] Unit test coverage of business logic (xUnit)

### 🔮 Version 2 (Planned Extensions)

- [ ] Role-based access control (RBAC — Admin, Teacher, Student) with ASP.NET Core Identity
- [ ] AuditLog (field-level change history: old/new value, user, timestamp) and SystemLog (CorrelationId)
- [ ] Schedules, attendance, grading, and modular UI layouts (Sidebar / Navbar / Custom Layout)

---

## 🚀 Local Setup

1. Clone the repository: ``git clone https://github.com``
2. Navigate to the project directory: ``cd StudentManagement/StudentManagement``
3. Apply the migrations to your local SQL Server: ``dotnet ef database update``
4. Run the application: ``dotnet run``
