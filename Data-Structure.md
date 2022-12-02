# Table of Contents

- [About data structure](#about-data-structure)
- [What data am I working with?](#what-data-am-i-working-with-)
- [Testing my API](#testing-my-api)
- [Transforming the data ❗](#transforming-the-data--)
- [Reduce](#reduce)
- [Filter](#filter)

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

# Reduce

I used the array method reduce for several things, but mainly for my filter on the overview page as well as in my bar chart.

Overview page:

```

// function to put available genders, species and personalities in the dropdown menu as $option element
const filterOptions = async () => {
  // fetch villagers function
  const villagers = await fetchVillagers();

  // use ... to convert array into a set of arguments of a function
  // filter is to take something out of the object
  // reduce maps and filters in a single pass
  const allGender = villagers.reduce(
    (accumulator, currentValue) => [...accumulator, currentValue.gender],
    []
  );
  const allPersonalities = villagers.reduce(
    (accumulator, currentValue) => [...accumulator, currentValue.personality],
    []
  );
  const allSpecies = villagers.reduce(
    (accumulator, currentValue) => [...accumulator, currentValue.species],
    []
  );

```

bar chart page:

```

const showGender = async () => {
  const villagers = await fetchVillagers();
  const genderStatistics = villagers.reduce(
    (accumulator, currentValue) => {
      const newValueForAccumulator = [...accumulator];
      const index = currentValue.gender === "Male" ? 0 : 1;
      newValueForAccumulator[index].count = newValueForAccumulator[index].count + 1;
      return newValueForAccumulator;
    },
    [
      // objects for newValueForAccumulator with value of count
      { gender: "Male", count: 0 },
      { gender: "Female", count: 0 },
    ]
  );
  const myBarChart = BarChart(genderStatistics, {
    x: (data) => data.gender,
    y: (data) => data.count,
    color: "steelblue",
    width: 965,
    height: 526,
    // yFormat: "",
    yLabel: "↑ Total villagers",
  });

  d3.select("#barChart").node().innerHTML = "";
  d3.select("#barChart").node().appendChild(myBarChart);
};

```

# Filter

I used the array method `filter` for my search bar as well to show the filtered villagers on the overview page.

```


// function for when you use the filter on the overview page
const filterVillager = async (event) => {
  $villagers.innerHTML = "";

  // fetch villagers function
  let villagers = await fetchVillagers();

  // search bar
  // if the user entered something, it will filter the villagers
  if ($search.value !== "") {
    villagers = villagers.filter((villager) =>
      villager.name["name-EUen"].toLowerCase().startsWith($search.value.toLowerCase())
    );
  }
  console.log($search.value, "value");

  // filter function for gender: only the villagers with the same gender value stays
  if ($gender.value !== "none") {
    villagers = villagers.filter((villager) => villager.gender === $gender.value);
  }

  // filter function for personality: only the villagers with the same personality value stays
  if ($personality.value !== "none") {
    villagers = villagers.filter((villager) => villager.personality === $personality.value);
  }

  // filter function for species: only the villagers with the same species value stays
  if ($species.value !== "none") {
    villagers = villagers.filter((villager) => villager.species === $species.value);
  }

  // for every filtered villager, create villager icon
  for (const villager of villagers) {
    createVillagerIcon(villager);
  }
};

```
