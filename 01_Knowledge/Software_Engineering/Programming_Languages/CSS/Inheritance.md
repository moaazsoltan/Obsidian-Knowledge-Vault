---
aliases: 72c85e50-3dbd-4791-9c56-73a125a2ae04
modified: 2026-02-17 11:15:17
---
#### scss
```scss
%message {                        // Generic message attributes. You can extend later. Factored commonalities
    font-family: sans-serif;
    font-size: 18px;
    font-weight: bold;
    border: 1px solid black;
    padding: 20px;
    margin: 20px;
}

.success {
    @extend %message;              //class of success extends message, inherits it
    background-color: green;
}

.warning {                         //class of warning extends message, inherits it
    @extend %message;
    background-color: orange;
}

.error {
    @extend %message;
    background-color: red;
}

```

##### compied css output
```css
.success, .warning, .error {
  font-family: sans-serif;
  font-size: 18px;
  font-weight: bold;
  border: 1px solid black;
  padding: 20px;
  margin: 20px; }

.success {
  background-color: green; }

.warning {
  background-color: orange; }

.error {
  background-color: red; }

/*# sourceMappingURL=inheritance.css.map */

```