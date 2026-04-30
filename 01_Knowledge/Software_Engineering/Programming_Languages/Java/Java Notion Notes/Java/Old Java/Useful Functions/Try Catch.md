---
modified: 2026-02-04 17:25:13
---
```Java
package com.company;
public class Main {
    public static void main(String[] args) {
        String s = null;
        try {
            var sub = s.substring(1);
        } catch (Exception e) {
            e.printStackTrace();
        }
        System.out.println("I'm not dead yet!");
    }
}
```
```Java
package com.company;
public class Main {
    public static void main(String[] args) {
        String s = "";
        try {
            var sub = s.substring(1);
        } catch (NullPointerException e) {
            e.printStackTrace();
            System.out.println("Null pointer: " + e.getMessage());
        } catch (StringIndexOutOfBoundsException e) {
            e.printStackTrace();
            System.out.println("Out of bounds: " + e.getMessage());
        } catch (Exception e) {
            e.printStackTrace();
            System.out.println("I don't know what happened: " + e.getMessage());
        }
        System.out.println("I'm not dead yet!");
    }
}
```
# To Prevent Memory Leak (try with resources)
```Java
package com.company;
import java.io.*;
public class Main {
    public static void main(String[] args) {
        var file = new File("hello.txt");
        System.out.println("File exists: " + file.exists());
        try (FileReader reader = new FileReader(file);
             BufferedReader br = new BufferedReader(reader)) {
            var text = br.readLine();
            System.out.println(text);
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```
![[01_Knowledge/Software_Engineering/Programming_Languages/Java/Java Notion Notes/Attachments/Untitled 24.png|Untitled 24.png]]
```Java
package com.company;

import java.util.InputMismatchException;
import java.util.Scanner;
public class Calcualtor {
    public static void main(String[] args) {
        var myscanner = new Scanner(System.in);
        int firstValue = 0;
        int secondValue = 0;
        String opsign = "";
        try {
            System.out.println("Enter a numeric value: ");
            firstValue = myscanner.nextInt();
        } catch (InputMismatchException e) {
            System.out.println();
            e.printStackTrace();
            System.out.println(e.getMessage());
            return;
        }
        try {
            System.out.println("Enter a numeric value: ");
            secondValue = myscanner.nextInt();
        } catch (InputMismatchException e) {
            System.out.println("Inserted value is not an integer!!! Please try again");
            e.printStackTrace();
            System.out.println(e.getMessage());
            return;
        }

        System.out.println("Operators: + - % /");
        opsign = myscanner.next() ;
        switch (opsign) {
            case "+":
                System.out.println((firstValue + secondValue));
                break;
            case "-":
                System.out.println((firstValue - secondValue));
                break;
            case "/":
                System.out.println((firstValue / secondValue));
                break;
            case "%":
                System.out.println((firstValue % secondValue));
                break;
            default:
                System.out.println("Invalid");
        }




    }
}
```