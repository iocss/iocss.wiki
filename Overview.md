IOCSS Wiki is for organization of ideas.

## Concept 

* Structure presentation separation
* Layered architecture (scope/abstraction/domain level separation)
* Everything can be a component
* Module-relative (font) sizing

The core elements of the concept are:

* Interface
* Object
* Component

They are organized by layered architecture:

## Base layer (reusable)

1. Interface (structure definition and naming convention)
   * Primitive Interface
   * User-defined Interface
2. Object (element style)
   1. Base (foundation, normalization for premitive element)
3. Component (object composing)
   1. Base (foundation, normalization for component)
   2. Layout
   3. Cosmetic (theming etc.)

Scope (local to global) goes up from bottom to up, CSS specificity goes down from top to down.

## Domain layer (domain specific)

4. Domain (Definitions, Component composing and modifications for specific domain)
   1. Project (progect-specific composing and modifications)
      1. Object (project-specific definitions adn modifications)
      2. Component (project-specific definitions adn modifications)
   2. Page (page-specific composing and modifications)
      1. Object (page-specific definitions adn modifications)
      2. Component (page-specific definitions adn modifications)

Scope (local to global) goes up from bottom to up and from Domain layer to Base layer, CSS specificity goes up from top to down and Base layer to Domain layer.

## Utiliy

* Utility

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
A variant of Premitive Interface is also User-defined Interface if it is a domain-specific interface.

## Object

Object is just like an Atom of Atomic Design.
Object is actual concreate element that implements interface or whose child elements follow the naming convention.

## Component

Component is just like Molecules and Organisms of Atomic Design
However, in IOCSS, it's important that everything can be a component including nested component.
