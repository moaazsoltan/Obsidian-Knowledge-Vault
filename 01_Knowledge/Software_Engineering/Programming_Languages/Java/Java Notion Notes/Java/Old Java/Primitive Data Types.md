---
modified: 2026-02-04 17:25:12
---
![[01_Knowledge/Software_Engineering/Programming_Languages/Java/Java Notion Notes/Attachments/Untitled 9.png|Untitled 9.png]]
![[01_Knowledge/Software_Engineering/Programming_Languages/Java/Java Notion Notes/Attachments/Untitled 1 8.png|Untitled 1 8.png]]
# Wrapper Class
![[01_Knowledge/Software_Engineering/Programming_Languages/Java/Java Notion Notes/Attachments/Untitled 2 3.png|Untitled 2 3.png]]
![[01_Knowledge/Software_Engineering/Programming_Languages/Java/Java Notion Notes/Attachments/Untitled 3 2.png|Untitled 3 2.png]]
# Unsigned
![[01_Knowledge/Software_Engineering/Programming_Languages/Java/Java Notion Notes/Attachments/Untitled 4 2.png|Untitled 4 2.png]]
# Int Jshell
![[01_Knowledge/Software_Engineering/Programming_Languages/Java/Java Notion Notes/Attachments/Untitled 5 2.png|Untitled 5 2.png]]
[[01_Knowledge/Software_Engineering/Programming_Languages/Java/Java Notion Notes/Java/Old Java/Primitive Data Types/Double]]
[[01_Knowledge/Software_Engineering/Programming_Languages/Java/Java Notion Notes/Java/Old Java/Primitive Data Types/Strings|Strings]]
[[01_Knowledge/Software_Engineering/Programming_Languages/Java/Java Notion Notes/Java/Old Java/Primitive Data Types/Boolean]]
# Creating String from Primitive Values
- Example
    
    ```Java
    package com.company;
    
    public class Main {
    
        public static void main(String[] args) {
            int result = 10 + 12;
            String answer = "The answer is " + result;
            System.out.println(answer);
    
            String howMany = 20 + " things";
            System.out.println(howMany);
    
            var result2 = 10 + 20;
    
            int intValue = 42;
            var fromInt = Integer.toString(intValue);
            System.out.println(fromInt);
    
            boolean boolValue = true;
            var fromBool = Boolean.toString(boolValue);
            System.out.println(fromBool);
    
            long longValue = 10_000_000;
            var fromLong = Long.toString(longValue);
            System.out.println(fromLong);
        }
    }
    ```
    
      
    
[[01_Knowledge/Software_Engineering/Programming_Languages/Java/Java Notion Notes/Java/Old Java/Primitive Data Types/Currencies]]
[[01_Knowledge/Software_Engineering/Programming_Languages/Java/Java Notion Notes/Java/Old Java/Primitive Data Types/Constants|Constants]]
[[01_Knowledge/Software_Engineering/Programming_Languages/Java/Java Notion Notes/Java/Old Java/Primitive Data Types/Enum]]