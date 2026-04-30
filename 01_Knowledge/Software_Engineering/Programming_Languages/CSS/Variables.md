---
aliases: 668df1af-2ef3-44a3-a183-b14bc61853e1
modified: 2026-02-04 17:25:11
---
To use variables in sass you must use the $

![[01_Knowledge/Software_Engineering/Programming_Languages/CSS/Basics#Compilation]]

#### Example
```scss
$color: red; // variables

ul {
    font-size: 14px; 
    color: $color;
}

ol {
    font-size: 18px;
    color: $color;
}

```

#### html side
```html
<!DOCTYPE html>
<html>
    <head>
        <title>My Web Page!</title>
        <link rel="stylesheet" href="variables.css"> <!-- Reference the compiled css file not the scss-->
    </head>
    <body>
        Unordered List
        <ul>
            <li>item one</li>
            <li>item two</li>
            <li>item three</li>
        </ul>

        Ordered List
        <ol>
            <li>item one</li>
            <li>item two</li>
            <li>item three</li>
        </ol>
    </body>
</html>

```