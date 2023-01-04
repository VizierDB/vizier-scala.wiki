## Overview

Vizier's frontend is written with two libraries: 
* A Reactive programming library called [Scala.Rx](https://github.com/lihaoyi/scala.rx/)
* A typed HTML library called [ScalaTags](https://com-lihaoyi.github.io/scalatags/)

UI code mostly lives in one of two places:
* info.vizierdb.ui.components: Major building blocks, each corresponding to a conceptual element of [Vizier's data model](https://github.com/VizierDB/vizier-scala/wiki/DevGuide-Overview#srcmainscalainfovizierdbcatalog).
* info.vizierdb.ui.widgets: Minor reusable UI design elements, extracted to provide design consistency throughout.

## ScalaTags

**[ [Main Documentation](https://com-lihaoyi.github.io/scalatags/) ]**

The goal of ScalaTags is to allow developers to create HTML data in a way that can be checked for correctness/safety by the scala compiler.  For example, an idiomatically written link in ScalaTags looks like:
```
a( href := "https://example.com/", "An example link" )
```

The keywords ('a' and 'href') are both literals, and so the compiler can check for typos.  It also plays nicely with scalajs, allowing you to embed scala code directly in script attributes.  For example:
```
button( onclick := {(evt: scalajs.dom.Event) => println("The button was clicked!") }, "Click Me!" )
```

Generally, a ScalaTags html tag has the form: `tagName(arg1, arg2, arg3, ...)`.  The arguments can be any of:
* **Another tag**: This becomes a child in the rendered HTML.
* **An attribute of the form `attrName := attrValue`**: This corresponds to `attrName="attrValue"` in the opening tag of the HTML.
* **Any string**: This becomes a text literal in the rendered HTML.
* **Any dom.Element or `dom.html.Node`**: This becomes a child in the rendered HTML.
* **Any Iterable[] of any of the above**: Each element of the iterable is processed as above.

With the includes set up as they are throughout the document, you can generally get any ScalaTag to produce the corresponding dom node by calling the ScalaTag's `render` method.

**Gotcha**: Each call to `render` generates an entirely new dom node.  This can have implications on memory management, as well as dynamic updates of values without using Rx.  Generally, as a safety measure, the root dom node of each Component is defined as a `val` of type `dom.html.Node` or one of its subclasses.

## Scala.Rx

The goal of Rx is to allow developers to provide a single, hierarchical translation of the internal state of an application to the way that state is presented visually.  As the internal state is updated, Rx figures out which parts of the visual presentation need to be updated and dynamically regenerates those (and only those) components.


