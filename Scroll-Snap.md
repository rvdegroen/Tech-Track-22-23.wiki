# Table of Contents

- [](#)
- [](#)
- [](#)
- [](#)

# About this Page

This page is actually a documentation of this [video](https://www.youtube.com/watch?v=34zcWFLCDIc) about CSS "snap scrolling or "snap scroll points" by Adam Argyle.

# Glossary or Terminology

**Root Scroller**
Top most scroller. Typically the `HTML` tag.

**Implicit scroller**
A nested scroller or any scroller that's not the root scroller.

**Scrollport**
The viewport frame of a scroller.

**Scroll axis**
A 2D coordinates system to translate along.

# How to Use Snap Scrolling?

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

### Horizontal Scroll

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

### Vertical Scroll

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

### Scrolling Horizontally and Vertically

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

### Logical Axis Scroll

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

# Reflection

I actually didn't really enjoy to watch the video. Don't get me wrong, I liked what he to say, I just really didn't like the way he said all of it. I know that by using different voices or "funny sentences" he's trying to make the lecture a bit more interesting or maybe that's just how he is, but for me it just makes it feel out of balance. It feels like it's hard for me to grap onto the structure of the entire presentation. I think it also had alot to do with how quickly he was talking. I'm someone who has alot of difficulty focusing and concentrating on things and the way he's presenting this whole lecture makes it super distracting in a way and because of that, I had to have more time to pause and process to know what he was saying. It made me put in more time into this video, which was just so unnecessary had he just spoken in a more "formal" manner without bouncy voices and unnecessary "fun" sentences, but that's just my personal experience. I know not everyone is like that.

Aside from my struggle with this video, I did think it was really interesting. I always wanted to know how this was done, but I never actually looked it up.
