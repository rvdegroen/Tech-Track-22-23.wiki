# Table of Contents

- [Visualization Research & My Idea](#visualization-research---my-idea)
- [Inspiration Projects](#inspiration-projects)
- [Data Visualization Inspirations](#data-visualization-inspirations)
- [My Own Visualizations](#my-own-visualizations)
- [From Sketch to Lo-Fi](#from-sketch-to-lo-fi)

# What to Expect on This Page

I wanted to do the visualization research after I knew what [my idea](https://github.com/rvdegroen/Tech-Track-22-23/wiki/Ideas) was gonna be, so I knew what I was gonna look for inspiration-wise.

My [chosen idea](https://github.com/rvdegroen/Tech-Track-22-23/wiki/Ideas) is: to create an application with information about all villagers in the Animal Crossing New Horizons game and this is the idea I'll be looking for inspiration.

On this page, I'll be talking about my inspirations, I'll be showing you sketches for a concept and finally I'll also be showing you a Lo-Fi for my concept, due to it being such a long and detailed (design) research process.

# Inspiration Projects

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

   4. https://observablehq.com/@d3/zoomable-circle-packing

   - I liked this visualization, because it was shown as an example of what you could do by using the d3.js library. What I found most interesting, was that you can zoom into a circle and continously click on the circles within the circles. I'm just not sure if I really want to implement this idea into my concept.

   [[/images/online4.png]]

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

6. When you hover over a villager it will then show the name, but maybe I'll put it underneath, since it might be confusing for the user but I'm not sure about that yet. I also wanted to add a list on the side, so you can scroll each villager by name (unless I'd add the names of the villagers underneath, then it might be unnecessary). Aditionally I want to add that when you click on a villager, you will see an overlay with details about the villager and "similar villagers".

## Moodboard

I made a moodboard so I could use this later for my Hi-Fi design. I put it here because it's just another visualization I made that also had a process. I'll mention my moodboard again in [concept visualizations](https://github.com/rvdegroen/Tech-Track-22-23/wiki/Concept-Visualizations) but without the different versions of moodboards.

For my first moodboard, I used images from the internet. I just googled "Animal Crossing New Horizons" and used the first few pictures I could find of the user interface within the game. While making this moodboard, I realized that every color differs from each other. After all, the original images were quite pixelated, causing the different shade of colors for example in the text and other areas of the image. I still tried to make it a moodboad, but I really wasn't happy with it.

1. Moodboard 1 | Discovering the Style

[[/images/Moodboard.png]]

For my second moodboard, I wanted to use better pictures as a source. For this reason, I started up the game myself and started making my own screenshots from the game. For the font, I googled around and stumbled on [this reddit post](https://www.reddit.com/r/AnimalCrossing/comments/gmz7u2/ever_wondered_what_font_they_use_in_new_horizons/). I think it speaks for itself, but it basically states the fonts that are used in the game. Of course I've added this information also in my moodboard.

2. Moodboard 2 | Discovering my Style

[[/images/moodboard2.png]]

Overall I was pretty happy with my 2nd moodboard and I decided that I'll be using this moodboard for in my final project.

# From Sketch to Lo-Fi

During this proces I finalized my sketch and started working on my lofi. For this process I based everything on my 6th sketch. For reference my 6th sketch:

[[/images/sketch6.png]]

Before going into my Lo-Fi I would like to add: yes, I'm aware of all my "similair" vs "similar" typo's in my Lo-Fi. I didn't realize this while creating my Lo-Fi and because I wrote it in one place wrong and copy-pasted the same screen alot, I kept making the same mistake. This issue will be fixed in my Hi-Fi and final product, as well as the title on the page will be different, since I still needed to think about it.

## 1. The Shape

First I thought how I wanted to visualize my villagers. I tried rectangles, I tried circles, if I tried triangles, I wouldn't even have enough space to show the head of a villager and overall none of these shapes really spoke to me.

I thought about pentagons, which is a shape I really like, but when I put several pentagons together I realized that I didn't look how the pattern looked like. It would leave these weird triangle between pentagons and overall I just didn't have a feel for it. Then I realized that I was actually thinking of a hexagon, which you can easily put side by side and the sides. It also made it feel like the hexagon is connected to other hexagons, which I thought was really fun because it almost looks like the villagers are all connected - which they are since they're characters from the same game who can move onto your island.

[[/images/theshape.png]]

## 2. How to Display the Names

The second thing for me to think about was how I would display al the villagers and their names. I really liked the hexagon shape, but I realized soon enough, that if I wanted to do the pattern I initially wanted to go for, there would be no space left for a villager's name.

### Name Hover Above & Below

My first two ideas on how to display a villager's name was to make it a hover. When you hover over a villager's picture, the name of that villagers pops up above their portrait that's in the "shape". I really liked how it looked like, but I kept thinking that that's actually not the "purpose" of a hover. The name of a villager also might be crucial information for the user. I tried to put the name above the portait and also below the portrait to see what it would look like:

1. First idea: the name above the portrait

[[/images/villagername1a.png]]

2. Second idea: the name below the portrait

[[/images/villagername2a.png]]

I made the screen of how I envisioned this whole idea so I could see what it would look like if I had all villagers displayed with one of them showing up their name. This is what it would have looked like if the name would be displayed above or below the portrait:

1. First idea in full screen

[[/images/villagername1.png]]

2. Second idea in full screen

[[/images/villagername2.png]]

Overall I just kept thinking that this is bad user experience. The name of a villager IS crucial information and even though I liked the look of the name being a hover, I could not make it a hover, because of this reason. So I had to think of something else.

### Name Showing Up Below

For my third idea on how to display the name, I thought if I have more space around the shape for a name, then the name would fit below the portrait. I didn't try the name out above the portrait, because I didn't like the name showing on top near the title and I also needed some of the space above the portrait to visualize some data. Overall, the name below would look less messier in my opinion and that's why I put it below the portrait and this is how it would have looked like:

3. Third idea: the name showing below the portrait at all times

[[/images/villagername3a.png]]

I couldn't really tell wether or not I liked it, so I tried to visualize the whole thing on how it would actually look on the screen:

3. Third idea in full screen

[[/images/villagername3.png]]

I actually ended up really liking the way I visualized my third idea with the name showing up below. Even though less space between the hexagon shapes created more of a feeling that every villager was really closely connected, this just looked more organized. The shape in my opinion still made the villagers look a bit connected to each other, due to the lines being on each other opposites side horizontally and vertically. I also didn't leave out important data, like the name, so I ended up going for this third and final design.

## 3. How to Visualize the Data

Next up, I started thinking on how to visalize the data I want to show. Keep in mind that this is not the final look of my concept. I still needed to incorporate the Animal Crossing style into my design - it's still very Lo-Fi in that sense.

First I'll start with my overall view, to give you (the reader) and idea of what I'll be talking about.

To give you a reminder of what I initially had sketched out and additional things I want to add into my design:

1. I wanted to show the gender, species and personality in or around the border of each villager's portrait
2. I wanted to put all of this information of the villager on top of the page as well, almost acting like some "legend" of the visualization
3. I wanted to connect similar villagers by the same personality, gender and species (all three things need to be the same)
4. I want to be able to filter villagers (not too specific for now)

[[/images/sketch6.png]]

Everything I have sketched out has had a different process, so I'll discuss each component individually.

### 1. Showing the gender, species and personality

I did alot of editing for this Figma itself. I tried out different colors, I tried a bit of scaling in and out, realizing that it will look bigger on your actual screen, because I'm usually zoomed out in Figma. It took me a while before I was happy with anything, because I seriously couldn't think anything at first.

1. Selecting a villager

This isn't exactly something I've mentioned before, but it's definitely something I have thought about: "how do you show you have a villager selected". So to show that you have a villager selected, I chose so that you have the border AS WELL AS the name are selected. Later on I'll be talking about similar villagers, which the border from you will see lit up on the screen, but not their name. This is really the way how I decided I distinguished these two.

[[/images/dataper1.png]]

2. Gender

One thing I was sure about was gender and the gender color. I wasn't happy with alot of things, but this thing was easy to figure out. I knew that I wanted the outline of the figure to be either pink for female (brighter) or blue for male (darker) in almost pastel colors, because that fits with Animal Crossing. I also wanted the gender color to be the active color.

[[/images/dataper2.png]]

3. Personality

It took me a while to figure out how I would visualize each villager's personality. I knew from this point on that I only wanted to know about the villager's details when you click on them (so gender, personality and species), so I was thinking how do I do that for one villager with so little space. In my initial sketch, I thought of doing "something" on the top border of the villager, but as I tried to draw anything, nothing looked good. I couldn't come up with anything, so I don't even have any examples for this one.

Then I thought of using icons. If icons could somehow display the level of energy or display the personality, perhaps I could just put these icons on top and behind the villager's icon, so that's exactly what I did. Here below you can see how I used a rainbow for the personality "peppy", because peppy villagers tend to get overly excited.

[[/images/dataper3.png]]

4. Species

I knew from my initial sketch, that I wanted to make an icon that would display some sort of similar animal that had to do with the villager's species. Here below you can see my two sketches on different icons. I really didn't like the first one. It just looked so big and ugly. I also didn't like the round shape. I felt like it just didn't quite fit with the hexagon for me. In the end I chose for a tiny square shape with a diagonal icon in it of an ant. I liked the icon to be diagonal, because it kind of follows the hexagon shape underneath, which to me is making it look interesting and fitted in a way.

[[/images/dataper4.png]]

### 2/3 The legend & Connecting villagers

During the process point two and three seemed to overlap, this is why I put both of them in one section. Point two was "I wanted to put all of this information of the villager on top of the page as well, almost acting like some "legend" of the visualization" and point three was "I wanted to connect similar villagers by the same personality, gender and species (all three things need to be the same)".

To start off, I want to make clear what this "legend" and "connecting villagers" component is meant for in my design: This is basically going to act as some sort of "legend" as well as some "summary" of the icons and details shown on the page that's about the villager. It's supposed to give a clearer understanding to the user what they see on the screen.

1. My first draft of a default state when no villager has been selected yet

Here you can see my first draft and how this would have looked like in the design.

[[/images/visdata1.png]]

[[/images/visdata1a.png]]

I had the idea the just put it on the screen but after thinking about it, I realized that I'm better off without any legend on the screen in the beginning, mainly because it's just not necessary. You don't need any of this information that you don't get anyway. Nothing is being shown here, so in the end I chose for a legend that isn't visible when the user has no villager selected:

[[/images/visdata1b.png]]

2. Adding the icons of the personality and species as well as the gender color

[[/images/visdata2.png]]

[[/images/visdata2a.png]]

I thought it would make sense to connect the villager with the legend by the same icons and colors, to emphasize the connection between information that is shown on the villagers portrait as well as in the legend. I do want to add that from this process on I actually forgot what the purpose was of these "legend buttons". At this stage, they looked like buttons but didn't act like buttons. This is something I didn't realize at the time and will change later in the section of "3. Adding similar villager" .

3. Adding similar villagers

The next step I was thinking of was on "how do I add similar villagers and how do I visualize this".

[[/images/dataper1.png]]

First I thought of "how do I show similar villagers on the screen": by using the same icons and add it to the portrait. I also wanted to bring "more" attention to these similar villagers and icons alone didn't cut it for me, that's why I also highlighted the border, without the name. This way I also distinguised a villager that was similar vs a villager that is selected (I mentioned this before). Keep in mind that in order to have villagers be "similar", they need to have all three detail traits shown in the legend to be similar.

[[/images/visdata3.png]]

[[/images/visdata3a.png]]

Then I thought of "how do I show similar villagers in the legend", because I had a legend that sums up details on the screen, so it just made sense to me to also put in this section "similar villager". The section "simialir villager" has a different function so I didn't want it to be exactly in the legend part, just near it. First I thought of putting it on the left or right, but I imagined having more similar villagers and I really didn't like the idea. It looked "uneven" somehow (more data on the right side) and it just didn't look balanced.

4. Changed the color of the legend and similar villagers shown differently

I started thinking that I actually didn't like the legend to be shown in just the color of the gender. It just didn't make any sense, so I changed the color that would fit with whatever it displayed AND the icon that was being used for display. So for female, I kept it in the same color that displays the gender. For peppy, I chose the "brightest" color that screams "excitement" in the rainbow icon and for anteater I chose the same color as the icon, as well because ants remind me of dirt (maybe a dark grey would have been a better fit). Then again, this isn't the definite look of it all. It's just about the idea behind it for now.

[[/images/visdata4.png]]

[[/images/visdata4a.png]]

I also changed the position of "similar villagers". I figured out pretty quickly that I wanted it on top. It just made sense. The whole legend thing was centered, so it made sense to center this was well but then underneath the legend as additional information about the villager. You can also click on the similar villager and it will then jump to that similar villager (without you having select the villager, otherwise the legend would change). I found this a pretty genius idea, so I decided to think about how it would look like with more villagers and maybe a user doesn't wants to see it and it's in the way then they can hide it:

[[/images/visdata5.png]]

[[/images/visdata5a.png]]

I really liked the user interface at this point, but several changes still needed to be made:

- I didn't like seeing all villagers together with the similar villagers, because one similar villager could be all the way on the top of the page and the other could be all the way on the bottom.
- The buttons of the user interface, that actually don't act like a button, but as a legend.

For the first point, I changed the page so that when you select a villager, it shows you only the selected villager and similar villagers (underneath the user interface):

[[/images/visdata7.png]]

Now it's even more clear which villager is the "selected villager". You can de-select the villager by simply clicking on a different villager or by clicking on the x button of the selected of villager or by simply clicking.

For the second point I made three different designs which I will each adress individually:

This is a design I made on how I actually designed the hexagons. So I gave the border a pink color for gender, I placed the icon of the personality on the top border of the personality name (peppy) and I showed the species as an icon. Overall it didn't seemed very cohesive, mainly because it actually bothered me that the way I visualized these things wasn't in a similar way. It wasn't in an icon next to the text. It just seemed all over the place for me.

[[/images/visdata7a.png]]

[[/images/visdata7a2.png]]

For my second design, I maade it the way that I thought my previous design was lacking: cohesion. I thought I liked it until I put the design into the screen and then I realized that the rainbow icon looks like a telephone which caused me a second of confusion and I'm the one who made it! If this caused me confusion now, I could only imagine it being even more confusing for the user, so I made a third design.

[[/images/visdata7b.png]]

[[/images/visdata7b2.png]]

For my third design, I basically used me previous design and the first design together. I used the icon idea for gender and species and I used the upper border with the icon on top idea for the personality.

Upon further investigation, I looked into the total similar villagers in Animal Crossing New Horizon. I used [this website](<https://animalcrossing.fandom.com/wiki/Villager_list_(New_Horizons)>) and scrolled through the whole list of similair species, personalities and gender. I found out that at most there can be 8 similar villagers in total (which is female rabbits with a peppy personality). This led me to the conclusion that the scroll thing of the similar villagers above the legend is actually unnecessary, as all of the similar villagers will be shown on the page without any other villagers that have nothing to do with them. For this reason I'm removing that menu and I'll be adding changes in the design in my [Hi-Fi](https://github.com/rvdegroen/Tech-Track-22-23/wiki/Concept-Visualizations).

[[/images/visdata7c.png]]

[[/images/visdata7c2.png]]

These two final changes is what sort of finalized my Lo-Fi design.

If I have time left I'll also add in an explanation for what the personalities mean and it would look like this:

[[/images/hifi4.png]]

### 4 Filter Villagers

During my whole process (for my Lo-Fi as well as my Hi-Fi), I actually thought of different ways to filter my villagers on the page, so it would be easier for users to scroll through all of the villagers.

1. Sort villagers by alphabet

One of my first ideas was to sort villagers by alphabet, which would've looked like this:

First you have a button you can click on.

[[/images/visdata6.png]]

When you click on the button, you can click on more buttons for the actual filter.

[[/images/visdata6a.png]]

You have "A" selected to filter on and it scrolls you automatically to the villagers that start with an "A".

[[/images/visdata6b.png]]

I actually didn't quite like this idea as soon as I started making the visuals. I realized that instead of filtering by letter, it might just be easier or it would make more sense to add in a search bar, so that users can search for a certain villager instead.

2. Adding a search bar

During my Lo-Fi process, I wasn't really thinking of adding this in, because I wasn't sure of how difficult it was going to be to make a search bar, however during my [Hi-Fi](https://github.com/rvdegroen/Tech-Track-22-23/wiki/Concept-Visualizations) process, I just felt like "just because it might not work out, I don't want to leave this idea out". So for the search bar, my idea was also to add in some auto-completion.

[[/images/filtering.png]]

I liked the idea of adding a search bar with auto-completion in, however it still didn't feel "complete", because I didn't add in any filters.

3. Adding a search bar with a filter

For my final idea, I decided that I also wanted to add filters on top of the search bar. My idea was to filter on a villager's characteristics, such as gender, personality and species, because that's also the data I use to show similair villagers. I thought the search bar would look good next to the filters, until I tried it out:

[[/images/filtering2.png]]

I seriously didn't like the white color with the brown for the filters as well as for the name of the villagers. It looked out of balance for me, so I changed the color the a green color (because this color is very animal crossing and is also used in several ui designs):

[[/images/filtering3.png]]

This image above is the final look of what I'll be going for, but I also made another design, just to see which one I would like more. I ended up liking the above more, because I feel like the design below just takes up a little bit too much space in my opinion.

[[/images/filtering4.png]]
