# Table of Contents

- [](#)
- [](#)
- [](#)
- [](#)

# About data structure

On this page I'll be going more into detail on how I worked with the code in my project.

# What data am I working with?

I mentioned this a few times in my wiki, but here is to give you a reminded of what data I'm working with on this project:
I'm using a [Animal Crossing RESTful API for "critters, fossils, art, music, furniture and villagers](https://acnhapi.com/). On the page "[Javascript Notes](https://github.com/rvdegroen/Tech-Track-22-23/wiki/Javascript-Notes)" I explain what the difference is between an API and a RESTful API. I'll be only using the data of the villagers and I'll be using [their documentation](https://acnhapi.com/doc) as a guide on knowing how to fetch their data.

# Testing my API

First I looked at the [documentation of the ACNH API](https://acnhapi.com/doc#tag/Villagers) and I decided I wanted to be able to fetch villagers in a the console. I did this in codepen and I'll be using codepen during my projects alot, just because it's easy to test small sections of code into the console, withour accidentally changing anything in your own code.

I fetched the villagers with the following code:

```
// How to fetch all villagers globally
fetch("https://acnhapi.com/v1a/villagers/")
.then((response) => response.json())
.then((data) => console.log(data));
```

This printed every villager in the console, which gave me the conclusion that my code was working and I could continue with this project.

# Transforming the data ❗

[something about not being able to use fetch in the global scope, so i need to put it in an async function (because the data could load slow and it could result in an error)]
[week 4]

For this project I only want to fetch the data I need and to do this I need to transform the data.

# Exporting functions ❗

exporting test function as test, but when writing all my code i realized i found it a bit complicated with all the variables and I didn't know if I had to keep them in the main.js file or export those too and if that was possible and so I tried to export all the functions without the variables but that didnt work. I tried to put the variables in the same file as the functions, which also didn't work.

still need to try exporting variables:https://bobbyhadz.com/blog/javascript-export-variable#:~:text=Use%20named%20exports%20to%20export,js'%20.
