# Table of Contents

- [Visualization Research & My Idea](#visualization-research---my-idea)
- [Inspiration Projects](#inspiration-projects)
- [Data Visualization Inspirations](#data-visualization-inspirations)
- [My Own Visualizations](#my-own-visualizations)
- [From Sketch to Lo-Fi](#from-sketch-to-lo-fi)

# What to expect on this page

I wanted to do the visualization research after I knew what [my idea](https://github.com/rvdegroen/Tech-Track-22-23/wiki/Ideas) was gonna be, so I knew what I was gonna look for inspiration-wise.

My [chosen idea](https://github.com/rvdegroen/Tech-Track-22-23/wiki/Ideas) is: to create an application with information about all villagers in the Animal Crossing New Horizons game and this is the idea I'll be looking for inspiration.

On this page, I'll be talking about my inspirations, I'll be showing you sketches for a concept and finally I'll also be showing you a Lo-Fi for my concept, due to it being such a long and detailed (design) research process.

# Inspiration projects

While looking for a dataset, I stumbled upon this Animal Crossing New Horizons API: https://github.com/alexislours/ACNHAPI, there is a section that says "Projects using this data". I looked at all the links and I found the following links most interesting:

1. https://critterpedia-plus.mutoo.im/#/discovery/insects

   - I really like the user interface. It's really clear for me what it's all about and it displays the data it's trying to communicate in a simple yet very complicated way (alot of variables you can change).

     [[/images/critterpedia1.png]]
     [[/images/critterpedia2.png]]
     [[/images/critterpedia3.png]]

2. https://apps.apple.com/us/app/id1508764244

   - I liked that it's showing me information/data in different ways: with a map, a table or a graph. It gives me an idea of what I could implement in my application.

     [[/images/app1.png]]
     [[/images/app2.png]]
     [[/images/app3.png]]
     [[/images/app4.png]]
     [[/images/app5.png]]
     [[/images/app6.png]]

3. https://apps.apple.com/us/app/acnh-travel-guide/id1502818559

   - This application has so much information about all sorts of things. I almost thought it was part of the actual game, just because it's so well-made (alot of different variables and it's still clear of what is being told).

     [[/images/travelguide1.png]]
     [[/images/travelguide2.png]]
     [[/images/travelguide3.png]]
     [[/images/travelguide4.png]]
     [[/images/travelguide5.png]]
     [[/images/travelguide6.png]]
     [[/images/travelguide7.png]]
     [[/images/travelguide8.png]]

# Data visualization inspirations

I also went to look for different inspiration that just shows data.

1. https://dribbble.com/shots/19583749-Analytics-Dashboard-Design

   - I really liked the easthetics of this one. I'm just not sure if I would actually use any visualisation, even though I find "top 5 products by spend" looking interesting, the visualization itself confuses me a bit.

   [[/images/online1.png]]

2. https://dribbble.com/shots/17459499-Progress/attachments/12592469?mode=media

   - I like this visualization, because I'm thinking that I could use this for example to display how many villagers are a certain personality type, instead of just using a regular pie chart.

   [[/images/online2.png]]

3. https://dribbble.com/shots/16217912-Data-Visualization-Engagement

   - I specifically think that for me the top right visualization is useful that says "Contribution to Event Value". I could use this kind of visualization to visualize different personality types. I could have an iqon on top of the circles that displays wether they're female or male and then on the x-axis underneath, I could state for example in which month their birthday is. I'm not sure if the last idea is possible, for example if too many villagers are born in a certain month and the space would have to be too big in one spot, it could look weird.

   - I could also the visualization that says "Guest Behavior & Engagement" and first split them up in different personality types and then split them up in gender for example (or first in gender, since certain personality types only can have 1 gender). This seems like a more feasible idea than the one above.

   [[/images/online3.png]]

   4. https://observablehq.com/@d3/zoomable-circle-packing

   - I liked this visualization, because it was shown as an example of what you could do by using the d3.js library. What I found most interesting, was that you can zoom into a circle and continously click on the circles within the circles. I'm just not sure if I really want to implement this idea into my concept.

   [[/images/online4.png]]

   5. https://observablehq.com/@d3/mobile-patent-suits

   - I liked this visualization because I could imagine villagers being connected with each other. It looks bouncy and you can click on the data points and move them around. I just think that's so cool.

   [[/images/online5.png]]

   6. https://observablehq.com/@d3/force-directed-graph

   - Instead of the visualization above at 5., I also like this one, because it just would probably make more sense to make relations with other villagers. It's just that no data except colors and dots are shown, which I would have to change if I were going to use this as an example for inspiration.

   [[/images/online6.png]]

   7. https://observablehq.com/@d3/radial-tree

   - I also like this radial tree, because I'm thinking that I could show all villagers in this and then show what similairities they share.

   [[/images/online7.png]]

# My own visualizations

I made different "sketches" in Figma. I used the inspiration from above to do this. To make my sketches, I first needed to know what information I am going to use.

## Getting to know my data

My [chosen idea](https://github.com/rvdegroen/Tech-Track-22-23/wiki/Ideas) is to create an application with information about all villagers in the Animal Crossing New Horizons game. I read the documentation of the [acnh API](https://acnhapi.com/) and used to code to fetch the information of one villager with the following line:

```
// How to fetch 1 villager
fetch("https://acnhapi.com/v1/villagers/1/")
  .then((response) => response.json())
  .then((data) => console.log(data));

```

This logged the following, which is also the information I'll be mainly working with:

[[/images/console.png]]

## Sketches

Here you can see different "sketches" I made. I like to work in Figma, because it's easy and quick and sometimes I just like to draw (preferably digitally), depending on what mood I'm in.

### Sketch 1 | Table idea

First I made something in Figma. My first thought was to display all villagers in a table which you can sort by personality, but this alone was not enough. I didn't really know what and how to add something to it except for maybe adding some detail page, but I also struggled with that idea and stopped there for this "sketch".

[[/images/sketch1.png]]

### Sketch 2 | Table idea with favourites and more details

My second sketch is basically a "sequel" of my first sketch, because I added details and made it a bit more "finished" looking by adding images of Animal Crossing characters. I thought maybe I could make a favourite page and display statistics of each villager in there, but I didn't really like what I did with the colors. For male villagers I chose the color scheme in blue and purple tints. For female villagers I chose pink/red/orange tints. Something just didn't felt right with how everything looked. It looked a bit messy for me because of all the colors. I also wasn't very happy with how I envisioned the whole thing so I just continued with sketching.

[[/images/sketch2.png]]

### Sketch 3 | Different iterations for sketch 1 and 2

I wasn't happy with my first 2 sketches so I thought on how to implement a pie chart in a way that looks even the tiniest bit creative (I know it's still a regular pie chart). I also was thinking of a different way to display the villagers. Perhaps the background color of sketch 2 was too overpowering, so I tried a gradient, but I still didn't quite like the look of it. It just didn't "scream" Animcal Crossing.

[[/images/sketch3.png]]

### Sketch 4 | All villagers shown but compact

During this sketch I also made the previous moodboard, to get rid of the feeling that nothing would look enough "Animal Crossing". For this sketch I went for a different approacht. I figured this whole table thing maybe isn't working for me and so I thought of the idea of just having all villagers float around. The user can sort by gender, which will change the background color, and either click on a villager or click on the personality. The square will then rotate the chosen personality or the personality of the villager at top and light up the villagers. Also note that female and male have different personalities.

For this sketch I made 2 states:

1. The zero input state

This is supposed to show how it would look like when the user lands on this page.

[[/images/sketch4.png]]

2. Input state by user

This is supposed to show how it would look like when the user has female and normal selected.

[[/images/sketch4b.png]]

### Sketch 5 | Villagers sorted by color and icons

At this point I was a bit tired of Figma, because I felt like I couldn't really think of anything, so I decided to just draw away with a pen on my laptop. I drew the screen and it would show some text on top of the page of what the user needs to do, for example "Click on a villager". Whenever the user clicks on a villager it will basically show by background color, if they're male or female and with an icon in front of their image it would show what species the villager is. The villagers with the same gender and species would be highlighted.

[[/images/sketch5.png]]

### Sketch 6 | Villagers sorted by color and icons 2

I liked sketch 5 and wanted to draw this sketch a bit differently, so that's where this sketch comes into place. To make it a bit easier to read I made a list of what I wanted to implement:

1. The sketch starts with a sentece that tells the user on what to do, for example "click on a villager".
2. Underneath the sentence, the "filters" are shown. If nothing has been selected (yet), it will just say by what it will sort, so: "gender", "personality" and "species" instead of what the values are. Underneath that all villagers will show and the user can click on any of them. When the user clicks on one of them the filters on top stating "gender", "personality" and "species" will be filled in with the corresponding value of the villager object.
3. The background or outline of the villager picture will show the gender by color, a border on top will show the personality and an icon will show what species the villager is.
4. The villager that shares these same exact values will also be lit up.
5. My idea was also to add in a calendar with the birthdays of each villager, but I'm not sure if I will do that.

[[/images/sketch6.png]]

6. When you hover over a villager it will then show the name, but maybe I'll put it underneath, since it might be confusing for the user but I'm not sure about that yet. I also wanted to add a list on the side, so you can scroll each villager by name (unless I'd add the names of the villagers underneath, then it might be unnecessary). Aditionally I want to add that when you click on a villager, you will see an overlay with details about the villager and "similar villagers".

### Sketch 7 | Visualization for d3.js

I made this sketch very late (in week 5 to be more precise), because I had my concept ready, but I realized I didn't really have something to create in d3.js and this is when I realized that my design was lacking something. So while looking up more inspirations, I made these sketches so I could continue working on my project, without feeling like I was missing something. I made this sketch with https://excalidraw.com/.

For this first sketch, I thought that maybe I could use one of my previous ideas to display a villager in a hexagon grid and with a tool-tip it would show their name.

[[/images/sketch7.png]]

For this second sketch, I thought that I could make a tree graph to show all villagers. You would get to see this if you would click on the different view button.

[[/images/sketch8.png]]
