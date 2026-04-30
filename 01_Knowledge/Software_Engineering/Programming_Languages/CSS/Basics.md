---
aliases: 8e891156-7c02-42ba-810f-56b61d3405e1
modified: 2026-02-17 11:14:57
---
scss files must be compiled to a css files to be interpreted correctly by the browser, as the browser cannot read native scss code. Allows [[01_Knowledge/Software_Engineering/Programming_Languages/CSS/Variables]] in css for more dynamic design. file extension is scss. Useful to factor out common styling in css to eliminate redundancy and factor out commonalities. 
scss must be compiled to a css
##### Compilation
```bash
sass variables.scss:variables.css 
```
##### Automate compliation
```bash
sass --watch variables.scss:variable.css
```
