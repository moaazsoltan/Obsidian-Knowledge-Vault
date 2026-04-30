---
tags:
aliases:
created: 2025-12-13 20:38:25
modified: 2026-02-09 14:21:14
visit-later: true
parent:
uid:
---
# Abstract Factory Pattern
> There is a variety of factory patterns, **Simple Factory**, **Concrete Factory** or just **Factory**. Abstract factory essentially creates factories for more complex heirarchies and encapsulation

![[Obsidian_Management/attachments/Pasted image 20260102035126.png|Abstract factory design class diagram|500]]

```cpp
#include <iostream>
#include <memory>
#include <string>
#include <vector>

using namespace std;

// ----- Abstract Products -----
class AbstractTeacher {
public:
    virtual vector<string> getCourses() = 0;
    virtual ~AbstractTeacher() {}
};

class AbstractStudent {
public:
    virtual float getAVG() = 0;
    virtual ~AbstractStudent() {}
};

// ----- Concrete Products: University -----
class UnivProfessor : public AbstractTeacher {
public:
    vector<string> getCourses() {
        return { "Algorithms", "Databases" };
    }
};

class UnivStudent : public AbstractStudent {
public:
    float getAVG() {
        return 3.4f;
    }
};

// ----- Concrete Products: Highschool -----
class HSchoolTeacher : public AbstractTeacher {
public:
    vector<string> getCourses() {
        return { "Math", "History" };
    }
};

class HSchoolStudent : public AbstractStudent {
public:
    float getAVG() {
        return 84.5f;
    }
};

// ----- Abstract Factory -----
class AbstractSchoolFactory {
public:
    virtual unique_ptr<AbstractTeacher> createTeacher() = 0;
    virtual unique_ptr<AbstractStudent> createStudent() = 0;
    virtual ~AbstractSchoolFactory() {}
};

// ----- Concrete Factory (Singleton): UniversityFactory -----
class UniversityFactory : public AbstractSchoolFactory {
public:
    static UniversityFactory& instance() {
        static UniversityFactory f;
        return f;
    }

    unique_ptr<AbstractTeacher> createTeacher() {
        return make_unique<UnivProfessor>();
    }

    unique_ptr<AbstractStudent> createStudent() {
        return make_unique<UnivStudent>();
    }

private:
    UniversityFactory() {}
};

// ----- Concrete Factory (Singleton): HighschoolFactory -----
class HighschoolFactory : public AbstractSchoolFactory {
public:
    static HighschoolFactory& instance() {
        static HighschoolFactory f;
        return f;
    }

    unique_ptr<AbstractTeacher> createTeacher() {
        return make_unique<HSchoolTeacher>();
    }

    unique_ptr<AbstractStudent> createStudent() {
        return make_unique<HSchoolStudent>();
    }

private:
    HighschoolFactory() {}
};

// ----- Client -----
void client(AbstractSchoolFactory& factory) {
    auto teacher = factory.createTeacher();
    auto student = factory.createStudent();

    cout << "Courses: ";
    for (auto c : teacher->getCourses()) cout << c << " ";
    cout << "\nAVG: " << student->getAVG() << "\n\n";
}

int main() {
    client(UniversityFactory::instance());
    client(HighschoolFactory::instance());
}

```