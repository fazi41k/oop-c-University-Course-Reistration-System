# University Course Registration System (C++ OOP)

A console course-registration system written for an Object-Oriented Programming lab. It models
students, courses, departments and professors, and walks through every major OOP concept in one
runnable program.

## What it demonstrates

| Concept | Where |
| --- | --- |
| Classes, encapsulation | `Student`, `Course`, `Department`, `Grade`, `University` |
| Inheritance and polymorphism | `Person` → `Professor`, virtual `display()` |
| Operator overloading | `Grade::operator>` |
| Function overloading | `printInfo(Student)`, `printInfo(Course)` |
| Static members | `University::totalStudents` |
| Friend functions | `revealSecret(Secret&)` |
| Pointers and pointer-to-pointer | `showStudentDetails`, `updateStudentID` |
| Inline functions | `inlineFunctionExample()` |
| STL containers | `vector`, `map` for students and department courses |
| Capacity rules | `Course::addStudent` / `removeStudent` respect capacity |

## Build and run

```bash
g++ -std=c++17 -Wall -Wextra -o course_registration course_registration.cpp
./course_registration
```

On Windows use `course_registration.exe` (or add MinGW `bin` to `PATH`).

The program is interactive; `sample_input.txt` drives a full two-course, two-student session:

```bash
course_registration < sample_input.txt
```

It creates a department, two courses (one with a prerequisite), two students, registers both
students, prints schedules/transcripts, updates capacities and shows the department report.

## Notes

- GPA is a placeholder: `calculateGPA()` assigns 4.0 rather than computing from grades.
- `Department` owns its courses and deletes them in its destructor; students are deleted in `main`.
- Names cannot contain spaces when typed in, because input uses `cin >>`.
