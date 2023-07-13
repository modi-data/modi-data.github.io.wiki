# Introduction

Jekyll is a static site generator and therefore contains features to build (static) pages, mostly meant for blogs. There are 3 important folders that each contain parts of a page (_includes, _layouts, _pages). The idea is that _pages contains the content of each page and that _layouts contains the structure of different types of pages. However this code can't be used dynamically.

### _includes
This folder consists of individual components that can be added to pages or layouts, this could be a menu, footer or card.
Some Liquid code can be used to add this component:
```bash
{% include someFile.html %}
```
The code of someFile.html is then embedded in the page when the site is generated.

### _layouts
This folder contains the structure of each type of page. It has a metadata part which could contain a file that this layout inherits from. For example:
```bash
---
layout: default
---
```
This means that the content of this page is put inside of the code in the parent file (default in this case). In essence you can build structures within structures.
The layout can also specify a place where the content of a child file that uses this layout is placed. This can simply be done by adding this to page:
```bash
{{ content }}
```

### _pages
For each page on the site you need to create a file in the _pages folder. These files contain the content on the pages. Each page has a metadata part and a content part. The metadata contains some settings for the page:
```bash
---
layout: home
title: Home
permalink: /
nav_order: 1
script: scripts/home.js
exclude: false
---
```
This page uses the 'home' layout, its url is https://{the sites baseurl}/
nav_order decides the order in which it shows up on the header:

![image](https://github.com/modi-data/modi-data.github.io/assets/27429421/7d459631-b921-44e9-9810-c9afc496ab0f)

If exclude is true then this file is not added to the header, otherwise it is added.
The content in this page is written in markdown.

Note:
These features are not always used that much in the site because it contains a lot of dynamic parts.