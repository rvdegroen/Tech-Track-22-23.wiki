# Table of Contents

- [Table of Contents](#table-of-contents)
- [About this page](#about-this-page)
- [How do we animate in css?](#how-do-we-animate-in-css-)
- [Scroll snap](#scroll-snap)

# About this page

This page is all about Css and to be more specific: animating in Css. Everything I have seen or watched or looked up that has something to do with Css animations. I will keep this page very basic, so please keep that in mind.

# How do we animate in css?

According to [w3schools](https://www.w3schools.com/css/css3_animations.asp), css animtions allows us to animate the HTML without using Javascript or Flash. It lets you to gradually style the element into another style. I'll only talk about two properties:

1. Keyframes
2. Animation shorthand

[Here](https://www.w3schools.com/css/css3_animations.asp) you can fidn more properties to animate.

## Keyframes

According to [w3schools](https://www.w3schools.com/css/css3_animations.asp), you must first specify some keyframes for the animation to use CSS animations. When you specify CSS styles within the `@keyframes` rule, the animation will gradually change the style to another at certain times. You must bind this animation to an element like so:

```
/* src: https://www.w3schools.com/css/css3_animations.asp*/
@keyframes example {
 from {background-color: red;}
 to {background-color: yellow;}
}

/* The element to apply the animation to */
div {
 width: 100px;
 height: 100px;
 background-color: red;
 animation-name: example;
 animation-duration: 4s;
}

```

## Animation shorthand

Animations can be written "shorter", to demonstrate this, this here below shows the uses of the six animation properties:

```

/*How you would normally code it:*/

div {
  animation-name: example;
  animation-duration: 5s;
  animation-timing-function: linear;
  animation-delay: 2s;
  animation-iteration-count: infinite;
  animation-direction: alternate;
}

/*How to write the same thing but short:*/

div {
  animation: example 5s linear 2s infinite alternate;
}

```

# Scroll snap

This section is a documentation of this [video](https://www.youtube.com/watch?v=34zcWFLCDIc) about Css "snap scrolling or "snap scroll points" by Adam Argyle.

I didn't watch the whole video, because I really didn't like the presentation. It was really difficult for me to follow. I constantly had to pause. I kept looking things up that I didn't understand and greatly surpassed the lenght of the video by looking things up on my own, realizing that this video will probably take me HOURS (I'm not even kidding) for me to complete watching it and taking useful notes (I like to be thorough and this is a complete hell for me). Maybe I'll watch it one day when I'm less thorough about my notes (he also talks really quick, what doesn't help).

## What is scroll snap?

Scroll snap is all about creating points on a page that you can snap on if you scroll. This effect is mostly created with Css.

## Glossary or terminology

Adam will use certain words and to understand what the they mean, I included his glossary list:

**Root scroller**
Top most scroller. Typically the `HTML` tag.

**Implicit scroller**
A nested scroller or any scroller that's not the root scroller.

**Scrollport**
The viewport frame of a scroller.

**Scroll axis**
A 2D coordinates system to translate along.

## How to use snap scrolling?

Snap scrolling means that whenever you scroll and it's about halway into a topic or into the page, the page will automatically scroll further to have a certain section in view. So in this video it's explained on how to do this. Sidenote: everything is made in CSS.

## Overflow

First you have to create an overflow scenario to to create some scroll snap. The `overflow` property is used in different ways.

```
// the content is just overflowing
overflow: visible;

// clips the content and hides the overflow or "cuts out" the overflow
overflow: hidden;

// you're clipping the content and adding a scroll bar for the hidden content on the x and y axis
overflow: scroll;

// you're clipping the content and adding a scroll bar on only the y axis
overflow-y: scroll;

// you're clipping the content and automatically adding a scroll bar depending on x or y axis the remaining content is on
overflow: auto;
```

## Scrolling

There are different types of scrolling you can achieve by using the `overflow` property. Here below you can read about how to achieve these different types of scrolling by using the `overflow` property.

### Horizontal scroll

We can have a horizontal scroll and change it's direction.

```
// normal horizontal scroll
.scroll-x {
    overflow: auto;
}

// how to reverse the scrolling
.scroll-x-rtl {
    overlow-x: auto;
    direction: rtl;
}
```

### Vertical scroll

We can also have a vertical scroll and change the position of the scroll bar.

```
// normal vertical scroll
.scroll-y {
    overflow-y: auto;
}

// Putting the scroll bar on the other side.
.scroll-y-rtl {
    overflow-y: auto;
    direction: rtl;
}

```

### Scrolling horizontally and vertically

You can also scroll both horizontally as well as vertically.

```
.scroll {
    overflow: auto;
}

.scroll-rtl {
    overflow: auto;
    direction: rtl;
}
```

### Logical axis scroll

You can have a logical scroll on block elements.

```
.scroll-block {
    overflow-block: auto;
}

You can have a logical scroll on inline elements.

.scroll-inline {
    overflow-inline: auto;
}
```
