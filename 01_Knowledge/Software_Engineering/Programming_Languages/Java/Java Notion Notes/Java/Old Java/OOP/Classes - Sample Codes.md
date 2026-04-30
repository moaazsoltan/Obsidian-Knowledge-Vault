---
modified: 2025-12-10 11:10:21
---
- By deafult a new class generates a new argument contructor however that can overriden
    - code → Generate → constructor (choose argument in menu)
    - Can have multiple contructor methods with different params
- Triangle class
    
    ```Python
    public class Triangle {
    
        static int numbOfSides = 3;
    
        double base;
        double height;
        double sideLenOne;
        double sideLenTwo;
        double sideLenThree;
    
        // This is the constructor (?) - This is considered a method of the
        // class
        public Triangle (double base, double height,
                         double sideLenOne, double sideLenTwo,
                         double sideLenThree) {
            this.base = base;
            this.height = height;
            this.sideLenOne = sideLenOne;
            this.sideLenTwo = sideLenTwo;
            this.sideLenThree = sideLenThree;
        }
    
        // Method to calculate area
        public double findArea() {
            return (this.base * this.height / 2);
        }
    }
    ```
    
- Student class
    
    ```Python
    public class Student {
    
        String firstName;
        String lastName;
        int graduationYear;
        double gpa;
        String declaredMajor;
    
        public Student ( String firstName, String lastName,
                         int graduationYear,  double gpa,
                         String declaredMajor) {
            this.firstName = firstName;
            this.lastName = lastName;
            this.graduationYear = graduationYear;
            this.gpa = gpa;
            this.declaredMajor = declaredMajor;
        }
    
        // Modify year of graduation
        public void ModifyGraduationYear(int extraYears) {
            this.graduationYear += extraYears;
        }
    
        // Modify GPA
        public void ModifyGPA(double newGpa) {
            this.gpa = newGpa;
        }
    
    }
    ```
    
- Clothing Item
    
    code → Generate → Gett + Setter to create accessor and modifier modethods for all properties
    
    ```Java
    package com.company.model;
    
    public class ClothingItem {
        private String type;
        private String size;
        private double price;
        private int quantity;
    
        public String getType() {
            return type;
        }
    
        public void setType(String type) {
            this.type = type;
        }
    
        public String getSize() {
            return size;
        }
    
        public void setSize(String size) {
            this.size = size;
        }
    
        public double getPrice() {
            return price;
        }
    
        public void setPrice(double price) {
            this.price = price;
        }
    
        public int getQuantity() {
            return quantity;
        }
    
        public void setQuantity(int quantity) {
            this.quantity = quantity;
        }
    }
    ```