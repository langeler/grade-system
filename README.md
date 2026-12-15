# Grade System

A small object-oriented **C++** console program that loads school grades from pipe-delimited text files, prints them as a table, lets a teacher set a grade for a student in a course they are permitted to grade, and writes the changes back to disk.

- **Status:** finished school/learning project (December 2016), not maintained
- **Builds:** yes, with `g++ -std=c++11` (Apple clang, December 2026; two `-Wreturn-type` warnings)

## Features

- Loads students, teachers, subjects, courses, permissions and grades from `data/*.txt`
- Prints every grade, or one student's grades, with names resolved from the ID tables
- `SetGrade(student, teacher, course, grade)` only changes a grade that belongs to that student, teacher and course
- `SaveGrades()` writes the grades back to `data/grade.txt`

## Tech stack

C++ (C++98/11 style: `std::vector`, `std::pair`, `fstream`/`stringstream`), no external libraries.

## Structure

```
main.cpp        demo: show all grades, set two grades, show again, save
Grade.h/.cpp    Grade class: one course grade (id, subject, course, grade, student, teacher, course permission)
AllGrades.h/.cpp AllGrades class: parses the data files into a vector<Grade>; DisplayGrades, SetGrade, SaveGrades
data/           the "database": one |-delimited text file per table
```

### Data files

| File | Holds |
|---|---|
| `people.txt` | id, name (students and teachers) |
| `permissions.txt` | person id and a 0/1 flag; not read by the code |
| `subject.txt` | id, subject name |
| `course.txt` | id, subject id, course name |
| `course_permission.txt` | which teacher may grade which course |
| `grade.txt` | the grades themselves |

## Build and run

```bash
g++ -std=c++11 main.cpp Grade.cpp AllGrades.cpp -o cg
./cg
```

Run it from the repository root (it reads `data/`). Note that `main.cpp` saves its changes to `data/grade.txt`.

## Known limits

- `SetGrade` does not reset its match flags between records, so after an earlier partial match it can set the grade on a record that does not belong to the given student, teacher and course.
- Two lookup functions in `AllGrades.cpp` can reach the end without returning a value (the compiler warnings above).

## License

MIT (see `LICENSE`).
