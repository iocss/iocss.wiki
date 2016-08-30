IOCSS Wiki is for organization of ideas.

IOCSS is organized by:

* Interface
  * Primitive Interface
  * User-defined Interface
* Object
* Component

## Philosophy

* Structure presentation separation
* Everything can be a component

## Interface

Interface represents HTML structure and naming convention for HTML/CSS.

### Premitive Interface

Premitive Interface is just for primitive HTML structure, which is defined by W3C/WHATWG specs.
In IOCSS, you should add a class name to each structural elements.
The class name convention is basically the same as BEM.

```html
<ul clas="list">
    <li class="list__item">Item</li>
</ul>
```

The interface for the list element above is: list(-like) element has `<interface>__item` element(s).

Especially, the class name of child element is important, which is also naming convention.
As interface is a kind of abstraction, you might not directly use the class namas.

However, if you are going to organize your CSS with pre/post processor, it is important. 

```scss
@mixin list() {
    &__item {}    // This is an element of the interface for list.
}

.list {
    @include list();
}
```

As the list interface has `<interface>__item`, you can interchangeably replace the `.list` style.

```scss
@mixin another-list() {
    &__item {}    // This is an element of the interface for list.
}

.list {
    @include another-list();
}
```

### User-defined Interface

User-defined Inteface is the interface whose structure isn't defined by W3C/WHATWG specs.
The variants of Premitive Interface, which are domain-specific interfaces, are also User-defined Interface.

## Object

Object is just like a Atom of Atomic Design.

## Component

Component is just like Molecules and Organisms of Atomic Design
However, in IOCSS, it's important that everything can be a component including nested component.
