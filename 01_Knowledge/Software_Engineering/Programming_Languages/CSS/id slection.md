---
aliases: bfedee9a-6851-4d11-a8db-0fb25874d96b
modified: 2025-12-15 12:43:39
---
#### Example

```html
<head>
	<title>Hello!</title>
	<!--# is used to select elements via id -->
	<style> 
		#foo {
			color: blue;
		}
	</style>
</head>
<body>
	<h1 id="foo"> Heading 1 </h1> <!-- ids have to be unqiue or the html becoms invalid-->
	<h1>Heading 2</h1>
	<h1>Heading 3</h1>
</body>

```
 
 #### Multiple ids
 ```html
<head>
	<title>Hello!</title>
	<!--# is used to select elements via id -->
	<style> 
		#foo, #bar {
			color: blue;
		}
	</style>
</head>
<body>
	<h1 id="foo"> Heading 1 </h1> <!-- ids have to be unqiue or the html becoms invalid-->
	<h1 id ="bar">Heading 2</h1>
	<h1>Heading 3</h1>
</body>
```