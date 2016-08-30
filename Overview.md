IOCSS Wiki is for organization of ideas.

## Concept 

* Structure presentation separation
* Layered architecture (scope/abstraction/domain level separation)
* Everything is an object, everything can be a component
* Module-relative (font) sizing

The core elements of the concept are:

* Interface (HTML structure and naming convention)
* Element (element(s) with class names)
* Component (organized by multiple Elements)

They are organized by layered architecture.

## Layered Architecture

### Structure Layer (HTML)

Interface defines HTML structure and naming convention.

For example, both [the media object](http://www.stubbornella.org/content/2010/06/25/the-media-object-saves-hundreds-of-lines-of-code/) and [the flag object](http://csswizardry.com/2013/05/the-flag-object/) without presentaion are also Interfaces as their structures defined by the class names.  

1. Interface (structure definition and naming convention)
   * Premitive Interface
   * User-defined Interface

In some cases, Interface might be replaced with [Custom Elements](https://developer.mozilla.org/en-US/docs/Web/Web_Components/Custom_Elements) of [Web Components](https://developer.mozilla.org/en-US/docs/Web/Web_Components)

### Presentation Layer (CSS)

#### Base Layer (reusable CSS)

In this layer, Element has only common styles and they should not have cosmetic things (color, border etc.).

1. Element (premitive element)
   1. Generic (foundation, normalization by element selector)
   2. Base (basic element style by class selector)  
      e.g. .button, .horizontal-list, .vertical-list etc.
2. Component (Element composing)

Scope (local to global) goes up from bottom to up, CSS specificity goes down from top to down.

#### Project layer (project specific CSS)

In this layer, Element may have cosmetic things.

1. Project (project-specific definitions, composing and modifications)
   1. Base
   2. Element
   3. Component
   4. Page (page-specific definitions, composing and modifications)

Scope (local to global) goes up from bottom to up and from Project layer to Base layer, CSS specificity goes up from top to down and Base layer to Project layer.

#### Utiliy

* Utility

## Interface

Interface represents HTML structure and naming convention for HTML/CSS.

### Premitive Interface

Premitive Interface is just for primitive HTML structure, which is defined by W3C/WHATWG specs.
In IOCSS, you should add a class name to each structural elements.
The class name convention is basically the same as BEM.

```html
<E class="<I>">
    <E class="<I>__item">Item</E>
</E>
```

This is a pseudo-HTML for List Interface definition. `E` represents a generic HTML element type, `<I>` represents generic Element/Component type.

The List Interface above represents that list(-like) element has `<I>__item` element(s).

Especially, the class name of child element is important, which is also naming convention.
As interface is a kind of abstraction, you might not directly use the class namas.

However, if you are going to organize your CSS with pre/post processor, it is important. 

```scss
@mixin list() {    // `list()` implements List Interface
    &__item {}     // and `<I>__item` is an element of the interface.
}

.list {
    @include list();
}
```

As the list interface has `<I>__item`, you can interchangeably replace the `.list` style.

```scss
@mixin another-list() {    // `another-list()` implements List Interface
    &__item {}             // and `<I>__item` is an element of the interface.
}

.list {
    @include another-list();
}
```

### User-defined Interface

User-defined Inteface is the interface whose structure isn't defined by W3C/WHATWG specs.
A variant of Premitive Interface is also User-defined Interface if it is a domain-specific interface.

## Element

What Element is like:
* Element in BEM
* Atom in Atomic Design

Element is actual concreate element that implements interface or whose child elements follow the naming convention.

## Component
What Component is like:
* Block in BEM
* Molecules and Organisms in Atomic Design

However, in IOCSS, it's important that everything can be a component including nested component.

## Notes

* The root element of Element, Component should not have its margin, padding, border etc.