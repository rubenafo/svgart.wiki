# Introduction

This wiki contains some technical documentation about the features available in SVGart [https://github.com/figurebelow/svgart](https://github.com/figurebelow/svgart), as the available API and functions defined in SVGart modules.

# Nodes

SVGart currently provides two nodes:
* Shape node, which generates SVG elements (Circles, Rectangles, Groups, etc)
* SVG node, which generates the final SVG document containing everything

## Flow approach

By defining a set of linked nodes, svgart allows you to create SVG elements and attach them into a one, valid SVG document.  
The whole structure of the document is stored using a Javascript representation of the SVG standard that can be written to a file, thus generating a SVG document that can be rendered by a SVG engine (e.g. Firefox, Chrome)