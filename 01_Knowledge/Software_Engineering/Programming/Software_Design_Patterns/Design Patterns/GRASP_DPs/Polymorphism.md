---
tags:
aliases:
created: 2025-12-29 22:03:26
modified: 2026-02-09 14:21:14
visit-later: true
parent:
uid:
---
If a program is designed using if-then-else or switch-case statements, then when a newvariation or a type (class) arises, it often requires modification of the case logic in many places. This approach (checking the type) makes it difficult to extend a program with new variations easily.
Problem:
- How to handle alternatives based on type? How to create pluggable software components?
- Pluggable software components: In client-server relationships, how can you replace one server
component with another without affecting the client?
Solution:
- When related alternatives or behaviors vary by type (class), assign responsibility for the behavior using
polymorphic operations.
- Do not test for the type of object.


> [!warning] HORRID
> Do not test for the type of object. If you have to test for the type of the object using if statements then that means polymorphism should be employed

Polymorphism provides two advantages:
1. We can change the behaviour of the Client object in run-time.
2. If we add new classes derived from the same base to the system, the Client class does not need to be changed.
3. .

**OOP Principle:**
- Design to interface and not concrete classes.
- Program to an interface, not an implementation.


![[Obsidian_Management/attachments/Pasted image 20251229223120.png]]



```cpp
#include <iostream>  
#include <memory>  
  
// Abstract base class  
class GenericShape {  
public:  
    virtual ~GenericShape() = default;  
    virtual void draw() const = 0; // pure virtual  
};  
  
// Line class  
class Line : public GenericShape {  
public:  
    Line(int x1, int y1, int x2, int y2)  
        : m_x1(x1), m_y1(y1), m_x2(x2), m_y2(y2) {}  
  
    void draw() const override {  
        std::cout << "Line: (" << m_x1 << "," << m_y1 << ") -> ("  
                  << m_x2 << "," << m_y2 << ")\n";  
    }  
  
private:  
    int m_x1, m_y1, m_x2, m_y2;  
};  
  
// Rectangle class  
class Rectangle : public GenericShape {  
public:  
    // Using (x1, y1, x2, y2) to match your initializer: {30, 50, 250, 140}  
    Rectangle(int x1, int y1, int x2, int y2)  
        : m_x1(x1), m_y1(y1), m_x2(x2), m_y2(y2) {}  
  
    void draw() const override {  
        std::cout << "Rectangle: top-left(" << m_x1 << "," << m_y1  
                  << "), bottom-right(" << m_x2 << "," << m_y2 << ")\n";  
    }  
  
private:  
    int m_x1, m_y1, m_x2, m_y2;  
};  
  
// Circle class  
class Circle : public GenericShape {  
public:  
    Circle(int x, int y, int r)  
        : m_centerX(x), m_centerY(y), m_r(r) {}  
  
    void draw() const override {  
        std::cout << "Circle: center(" << m_centerX << "," << m_centerY  
                  << "), r=" << m_r << "\n";  
    }  
  
private:  
    int m_centerX, m_centerY, m_r;  
};  
  
// Client uses "design to interface" + polymorphism  
class Client {  
public:  
    explicit Client(std::shared_ptr<GenericShape> inputShape)  
        : m_shape(std::move(inputShape)) {}  
  
    void setShape(std::shared_ptr<GenericShape> inputShape) {  
        m_shape = std::move(inputShape);  
    }  
  
    void show() const {  
        if (!m_shape) {  
            std::cout << "Client: no shape set!\n";  
            return;  
        }  
        m_shape->draw(); // runtime dispatch  
    }  
  
private:  
    std::shared_ptr<GenericShape> m_shape;  
};  
  
/** Test program **/  
int main() {  
    // Shape objects  
    auto circle1    = std::make_shared<Circle>(100, 100, 20);  
    auto rectangle1 = std::make_shared<Rectangle>(30, 50, 250, 140);  
    auto circle2    = std::make_shared<Circle>(300, 170, 50);  
    auto line1      = std::make_shared<Line>(0, 0, 10, 20);  
  
    // Client object  
    Client testClient(rectangle1);   // Connect to rectangle1  
    testClient.show();               // calls Rectangle::draw()  
  
    testClient.setShape(circle2);    // change shape at runtime  
    testClient.show();               // calls Circle::draw()  
  
    testClient.setShape(line1);  
    testClient.show();               // calls Line::draw()  
  
    testClient.setShape(circle1);  
    testClient.show();               // calls Circle::draw()  
  
    return 0;  
}
```