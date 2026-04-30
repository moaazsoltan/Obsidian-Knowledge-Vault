---
aliases: 8622a2d5-6d41-4151-ac36-1a1c9390c7f3
modified: 2025-12-15 12:43:38
---
```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <title>My Web Page!</title>
        <style>
            ul>li {
                color: blue;
            }
        </style>
    </head>
    <body>
        <ol>
            <li>list item one</li>
            <li>list item two</li>
            <ul>
                <li>sublist item one</li> <!-- Only his -->
                <li>sublist item two</li> <!-- and this will be coloured blue -->
            </ul>
            <li>list item three</li>
        </ol>
    </body>
</html>

```