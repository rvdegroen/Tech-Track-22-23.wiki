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

Here you can see different "sketches" I made. I like to work in Figma, because it's easy and quick. I can work very precise which for me is usually an issue on paper (I'm quite the perfectionist to say so myself and it makes working on paper rather exhausting). I also made a few digital sketches.
