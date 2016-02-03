# Introduction

This wiki contains some technical documentation about the features available in SVGart [https://github.com/figurebelow/svgart](https://github.com/figurebelow/svgart), as the available API and functions defined in SVGart modules.

# Nodes

SVGart currently provides two nodes:
* Shape node, which generates SVG elements (Circles, Rectangles, Groups, etc)
* SVG node, which generates the final SVG document containing everything

![Shape node](https://cloud.githubusercontent.com/assets/1132995/12775077/133e637e-ca43-11e5-87ad-5d1fbc33b50f.png)
![SVG node](https://cloud.githubusercontent.com/assets/1132995/12775075/1324a2c2-ca43-11e5-905f-9c7a5ab5bec4.png)

## Flow approach

By defining a set of linked nodes, svgart allows you to create SVG elements and attach them into a one, valid SVG document.  
The whole structure of the document is stored using a Javascript representation of the SVG standard that can be written to a file, thus generating a SVG document that can be rendered by a SVG engine (e.g. Firefox, Chrome)