---
aliases: 80bfd48f-24e2-4718-94f9-4d5755d8c7b1
modified: 2026-02-04 17:25:11
---
```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <title>My Web Page!</title>
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <style>
	        <!-- if 600 pixels or more -->
            @media (min-width: 500px) {
                body {
                    background-color: red;
                }
            }
			<!-- if 600 pixels or fewer -->
            @media (max-width: 499px) {
                body {
                    background-color: blue;
                }
            }
        </style>
    </head>
    <body>
        <h1>Welcome to My Web Page!</h1>
    </body>
</html>
```

Another Example: [[01_Knowledge/Software_Engineering/Programming_Languages/CSS/Modifying content| Modifying content based on Media Queries]]
