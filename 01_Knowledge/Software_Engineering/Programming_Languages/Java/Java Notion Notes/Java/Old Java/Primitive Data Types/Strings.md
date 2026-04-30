---
modified: 2026-02-04 17:25:12
---
[[01_Knowledge/Software_Engineering/Programming_Languages/Java/Java Notion Notes/Java/Old Java/Primitive Data Types/Strings/Interpolate strings with placeholders]]
[[01_Knowledge/Software_Engineering/Programming_Languages/Java/Java Notion Notes/Java/Old Java/Primitive Data Types/Strings/Parsing]]
String objects are references, interning of identical strings when var is used. Always used .isequals() or equalsIgnoreCase() to compare strings
.charAt(Index)
- Scanner
    
    ```Python
    import java.util.Scanner;
    
    public class Main {
        public static void main(String[] args) {
            int student_age = 15;
            double gpa = 3.5;
            char Student_initial = 'K';
            char Final_initial = 'N';
            boolean HasPerfectAttendance = true;
            String studentname = "Kayla Nugen";
    
            System.out.println(student_age);
            System.out.println(studentname.charAt(0));
            System.out.println(HasPerfectAttendance);
    
            Scanner input = new Scanner(System.in);
            gpa = input.nextDouble();
    
            System.out.println("The new Gpa is " + gpa);
    
    
        }
    }
    ```
    
- More scanner and finding values
    
    ```Python
    import java.util.Scanner;
    
    public class Repeat {
        public static void main(String[] args) {
            Scanner HumanInput = new Scanner(System.in);
            boolean isOnRepeat = true;
    
            while (isOnRepeat) {
                System.out.println("Current Song is playying");
                System.out.println("Would you like to take this song off repeat? If so, answer yes.");
                String userInput = HumanInput.next();
                if (userInput.equals("yes")) {
                    isOnRepeat = false;
                }
            }
    
            System.out.println("Playing next song.");
        }
    }
    ```
    
- triangle
    
    ```Python
    import java.util.Scanner;
    
    public class triangle {
    
        public static void main(String[] args) {
    
            System.out.println("Let's calculate the area of a triangle");
    
            Scanner input = new Scanner(System.in);
    
            System.out.println("Please input the base of the triangle (in inches).");
            double base = input.nextDouble();
    
            while (base <= 0) {
                System.out.println("That's invalid. Please input the base of the triangle (in inches).");
                base = input.nextDouble();
            }
    
            System.out.println("Please input the height of the triangle (in inches).");
            double height = input.nextDouble();
            while (height <= 0) {
                System.out.println("That's invalid. Please input the base of the triangle (in inches).");
                base = input.nextDouble();
            }
    
            double area = (base * height) / 2;
            System.out.println("The area is " + area);
    
        }
    }
    ```
    
![[01_Knowledge/Software_Engineering/Programming_Languages/Java/Java Notion Notes/Attachments/Untitled 7.png|Untitled 7.png]]
# Comparing Strings
![[01_Knowledge/Software_Engineering/Programming_Languages/Java/Java Notion Notes/Attachments/Untitled 1 7.png|Untitled 1 7.png]]
# Differnt methods of instantiating a spring
![[01_Knowledge/Software_Engineering/Programming_Languages/Java/Java Notion Notes/Attachments/Untitled 2 2.png|Untitled 2 2.png]]
- String Concat
    
    ![[01_Knowledge/Software_Engineering/Programming_Languages/Java/Java Notion Notes/Attachments/Untitled 3 5.png|Untitled 3 5.png]]
    
# Using String Builders To minimise obejcts
Springs are immutable, therefore you discard existing objects and creating new ones
![[01_Knowledge/Software_Engineering/Programming_Languages/Java/Java Notion Notes/Attachments/Untitled 4 5.png|Untitled 4 5.png]]
![[01_Knowledge/Software_Engineering/Programming_Languages/Java/Java Notion Notes/Attachments/Untitled 5 3.png|Untitled 5 3.png]]
  
[[01_Knowledge/Software_Engineering/Programming_Languages/Java/Java Notion Notes/Java/Old Java/Primitive Data Types/Strings/User Input]]