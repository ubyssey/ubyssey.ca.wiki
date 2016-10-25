# Ubyssey SASS Style Guide


## 1. Element Types

There are three types of elements: components, objects, and utilities.

### A. Components

* A component only appears once on a page
* Used to define distinct, unique elements on the website
* Denoted using the `.c-{component-name}` format

Example:

```html
<body>
  <header class='c-header'></header>
  <footer class='c-footer'></footer>
</body>
```

```css
.c-header {
 /* header styles here */
}

.c-footer {
 /* footer styles here */
}
```

### B. Objects

* Objects can appear many times on a page and throughout the site
* Designed to be reusable and have several variations
* Denoted using the `.o-{object-name}` format

Example: 

```html
<ul>
  <li><article class='o-article'></article></li>
  <li><article class='o-article'></article></li>
  <li><article class='o-article'></article></li>
</ul>
```
```css
.o-article {
 /* article styles here */
}
```
