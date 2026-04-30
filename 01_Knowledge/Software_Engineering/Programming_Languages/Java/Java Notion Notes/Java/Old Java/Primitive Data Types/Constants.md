---
modified: 2026-02-17 11:15:11
---
```Java
public static final string CONSTANT_NAME = "This is my constant string";
```
Can be used with class constructors to minimise typing errors
- Example of using it in class consutrction
    
    ```Java
    package com.company;
    
    import com.company.model.ClothingItem;
    
    import java.text.NumberFormat;
    
    public class Main {
    
        public static void main(String[] args) {
    
            var item = new ClothingItem(ClothingItem.SHIRT, "M", 19.99, 3);
    
            var totalPrice = item.getPrice() * item.getQuantity();
            var formatter = NumberFormat.getCurrencyInstance();
            var output = String.format("Your %s order will cost %s",
                    item.getType(),
                    formatter.format(totalPrice));
            System.out.println(output);
        }
    }
    ```