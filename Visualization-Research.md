# Table of Contents

- [](#)
- [](#)
- [](#)
- [](#)

# Visualization Research & My Idea

I wanted to do the visualization research after I knew what [my idea](https://github.com/rvdegroen/Tech-Track-22-23/wiki/Ideas) was gonna be, so I knew what I was gonna look for inspiration-wise.

My [chosen idea](https://github.com/rvdegroen/Tech-Track-22-23/wiki/Ideas) is: to create an application with information about all villagers in the Animal Crossing New Horizons game.

# Inspiration Projects

While looking for a dataset, I stumbled upon this Animal Crossing New Horizons API: https://github.com/alexislours/ACNHAPI, there is a section that says "Projects using this data". I looked at all the links and I found the following links most interest:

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

# Data Visualization Inspirations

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

# My Own Visualizations

I made different "sketches" in Figma. I used the inspiration from above to do this. To make my sketches, I first needed to know what information I am going to use.

## Getting To Know My Data

My [chosen idea](https://github.com/rvdegroen/Tech-Track-22-23/wiki/Ideas) is to create an application with information about all villagers in the Animal Crossing New Horizons game. I read the documentation of the [acnh API](https://acnhapi.com/) and used to code to fetch the information of one villager with the following line:

```
// How to fetch 1 villager
fetch("https://acnhapi.com/v1/villagers/1/")
  .then((response) => response.json())
  .then((data) => console.log(data));

```

This logged the following, which is also the information I'll be mainly working with:

[[/images/console.png]]

## Moodboard

I made a moodboard so I could work more on my sketches. I just like filling in the colors to see what it kinda should look like, because that also gives me inpspiration. To also grab a taste of the style of the ACNH game, I made this moodboard here below:

[[/images/Moodboard.png]]

## Sketches

Here you can see different "sketches" I made. I like to work in Figma, because it's easy and quick and sometimes I just like to draw (preferably digitally), depending on what mood I'm in.

### Sketch 1 | Table Idea

First I made something in Figma. My first thought was to display all villagers in a table which you can sort by personality, but this alone was not enough. I didn't really know what and how to add something to it except for maybe adding some detail page, but I also struggled with that idea and stopped there for this "sketch".

[[/images/sketch1.png]]

### Sketch 2 | Table Idea with Favourites and More Details

My second sketch is basically a "sequel" of my first sketch, because I added details and made it a bit more "finished" looking by adding images of Animal Crossing characters. I thought maybe I could make a favourite page and display statistics of each villager in there, but I didn't really like what I did with the colors. For male villagers I chose the color scheme in blue and purple tints. For female villagers I chose pink/red/orange tints. Something just didn't felt right with how everything looked. It looked a bit messy for me because of all the colors. I also wasn't very happy with how I envisioned the whole thing so I just continued with sketching.

[[/images/sketch2.png]]

### Sketch 3 | Different Iterations for Sketch 1 and 2

I wasn't happy with my first 2 sketches so I thought on how to implement a pie chart in a way that looks even the tiniest bit creative (I know it's still a regular pie chart). I also was thinking of a different way to display the villagers. Perhaps the background color of sketch 2 was too overpowering, so I tried a gradient, but I still didn't quite like the look of it. It just didn't "scream" Animcal Crossing.

[[/images/sketch3.png]]

### Sketch 4 | All Villagers Compact

During this sketch I also made the previous moodboard, to get rid of the feeling that nothing would look enough "Animal Crossing". For this sketch I went for a different approacht. I figured this whole table thing maybe isn't working for me and so I thought of the idea of just having all villagers float around. The user can sort by gender, which will change the background color, and either click on a villager or click on the personality. The square will then rotate the chosen personality or the personality of the villager at top and light up the villagers. Also note that female and male have different personalities.

For this sketch I made 2 states:

1. The zero input state

This is supposed to show how it would look like when the user lands on this page.

[[/images/sketch4.png]]

2. Input state by user

This is supposed to show how it would look like when the user has female and normal selected.

[[/images/sketch4b.png]]

### Sketch 5 | Villagers Sorted by Color and Icons

At this point I was a bit tired of Figma, because I felt like I couldn't really think of anything, so I decided to just draw away with a pen on my laptop. I drew the screen and it would show some text on top of the page of what the user needs to do, for example "Click on a villager". Whenever the user clicks on a villager it will basically show by background color, if they're male or female and with an icon in front of their image it would show what species the villager is. The villagers with the same gender and species would be highlighted.

[[/images/sketch5.png]]

### Sketch 6 | Villagers Sorted by Color and Icons 2

I liked sketch 5 and wanted to draw this sketch a bit differently, so that's where this sketch comes into place. To make it a bit easier to read I made a list of what I wanted to implement:

1. The sketch starts with a sentece that tells the user on what to do, for example "click on a villager".
2. Underneath the sentence, the "filters" are shown. If nothing has been selected (yet), it will just say by what it will sort, so: "gender", "personality" and "species" instead of what the values are. Underneath that all villagers will show and the user can click on any of them. When the user clicks on one of them the filters on top stating "gender", "personality" and "species" will be filled in with the corresponding value of the villager object.
3. The background or outline of the villager picture will show the gender by color, a border on top will show the personality and an icon will show what species the villager is.
4. The villager that shares these same exact values will also be lit up.
5. My idea was also to add in a calendar with the birthdays of each villager, but I'm not sure if I will do that.

[[/images/sketch6.png]]

6. When you hover over a villager it will then show the name, but maybe I'll put it underneath, since it might be confusing for the user but I'm not sure about that yet. I also wanted to add a list on the side, so you can scroll each villager by name (unless I'd add the names of the villagers underneath, then it might be unnecessary). Aditionally I want to add that when you click on a villager, you will see an overlay with details about the villager and "similair villagers".

# From Sketch to Lofi

During this proces I finalized my sketch and started working on my lofi. For this process I based everything on my 6th sketch. For reference my 6th sketch:

[[/images/sketch6.png]]

## The Shape

First I thought how I wanted to visualize my villagers. I tried rectangles, I tried circles, if I tried triangles, I wouldn't even have enough space to show the head of a villager and overall none of these shapes really spoke to me.

I thought about pentagons, which is a shape I really like, but when I put several pentagons together I realized that I didn't look how the pattern looked like. It would leave these weird triangle between pentagons and overall I just didn't have a feel for it. Then I realized that I was actually thinking of a hexagon, which you can easily put side by side and the sides. It also made it feel like the hexagon is connected to other hexagons, which I thought was really fun because it almost looks like the villagers are all connected - which they are since they're characters from the same game who can move onto your island.

[[/images/theshape.png]]

## How to Display the Names

The second thing for me to think about was how I would display al the villagers, but also their names. I really liked the hexagon shape, but I realized soon enough, that if I wanted to do the pattern I initially wanted to go for, there would be no space left for a villager's name.

1. My first idea was that when you hover over an villager it will then display the name. While I had this idea in my initial sketch, I realized that this wouldn't be a very good user experience for let's say someone who would be looking for a villager by their name. You can tell from the pictures, but if there are so many villagers to be displayed it might be also better for the used to show their name immediately. Here you can see how I was thinking on how to display the villagers and their names (either above or below):

[[/images/villagername1.png]]

[[/images/villagername2.png]]

2. My second idea was to create more space around the hexagons to leave more room for outside the shape, to add icons and names. I liked the way it looked like. Even though it looked a bit less "connected" with other villagers, the shape really added for me that connectivity between the other villagers. I also started experimented with icons and colors, but I'll adress that later.

[[/images/villagername3.png]]
