## Introduction

Simple and fast multi-level sidebar menu is build on Bootstrap. So you should be aware of how Bootstrap itself is used.
The advantage is also knowledge of sass, npm, grunt.

## CSS

**First we insert the cascading styles in the header.**

```html
<!-- external css that requires sidebar menu -->
<link rel="stylesheet" href="node_modules/bootstrap/dist/css/bootstrap.css">
<link rel="stylesheet" href="node_modules/@fortawesome/fontawesome-free/css/all.css">
<link rel="stylesheet" href="node_modules/open-sans-fontface/open-sans.css">
<link rel="stylesheet" href="node_modules/perfect-scrollbar/css/perfect-scrollbar.css">

<!-- sidebar menu css -->
<link rel="stylesheet" href="dist/css/sidebar.css">
```

## JS

**Place the following script s near the end of your pages, right before the closing body tag.**

```html
<!-- external js that requires sidebar menu -->
<script src="node_modules/jquery/dist/jquery.js"></script>
<script src="node_modules/bootstrap/dist/js/bootstrap.bundle.js"></script>
<script src="node_modules/perfect-scrollbar/dist/perfect-scrollbar.js"></script>
<script src="node_modules/nanobar/nanobar.js"></script>

<!-- sidebar menu js -->
<script src="dist/js/sidebar.menu.js"></script>
```