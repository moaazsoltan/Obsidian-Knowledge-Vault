---
modified: 2026-02-04 17:25:12
---
![[01_Knowledge/Software_Engineering/Programming_Languages/Java/Java Notion Notes/Attachments/Untitled 21.png|Untitled 21.png]]
![[01_Knowledge/Software_Engineering/Programming_Languages/Java/Java Notion Notes/Attachments/Untitled 1 18.png|Untitled 1 18.png]]
![[01_Knowledge/Software_Engineering/Programming_Languages/Java/Java Notion Notes/Attachments/Untitled 2 9.png|Untitled 2 9.png]]
![[01_Knowledge/Software_Engineering/Programming_Languages/Java/Java Notion Notes/Attachments/Untitled 3 6.png|Untitled 3 6.png]]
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
    
# Declaring without Initilisation
![[01_Knowledge/Software_Engineering/Programming_Languages/Java/Java Notion Notes/Attachments/Untitled 4 6.png|Untitled 4 6.png]]
# Initialisation
![[01_Knowledge/Software_Engineering/Programming_Languages/Java/Java Notion Notes/Attachments/Untitled 5 4.png|Untitled 5 4.png]]
# Inferred typing with objects
![[01_Knowledge/Software_Engineering/Programming_Languages/Java/Java Notion Notes/Attachments/Untitled 6 2.png|Untitled 6 2.png]]
/h1