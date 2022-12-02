# Table of Contents

- [About this page](#about-this-page)
- [What is an API?](#what-is-an-api-)
- [Fetch()](#fetch--)
- [Parameters and arguments](#parameters-and-arguments)
- [Javascript destructuring](#javascript-destructuring)
- [Modifying arrays](#modifying-arrays)
- [Sources](#sources)

# About this page

During every project I learn new things and sometimes I want to keep track of these things. To do that I try to keep my notes in one place. I will be writing here about the things regarding Javascript that I might want to look back on.

# What is an API?

API stand voor "Application Programming Interfaces". In a Udemy course, and API gets described as "a set of commands, functions, protocols and objects that programmers can use to create software or interact with and external system". It's basically a piece of code that someone else wrote which you can use, so that you save time as a developer.

## What is a RESTful API?

On https://www.redhat.com/en/topics/api/what-is-a-rest-api#:~:text=A%20REST%20API%20(also%20known,by%20computer%20scientist%20Roy%20Fielding a RESTful API gets explained as "one that conforms to the constraints of REST architectural style and allows for interaction with RESTful web services". This means that when a client makes a request via a RESTful API, the information that gets delivered is in one of the several formats via HTTP:JSON, HTML, XLT, PYTHON, PHP or as plain text.

# Fetch()

MDN describes fetch() as an "API that provides a javascript interface for accessing and manipulating parts of the protocol, such as requests and responses (GET & POST). It also provides a global fetch() method that provides a logical way to fetch resources asynchronously across the network".

To put it short: it allows you to fetch all sorts of data, information or even images. Fetch can both use the 'GET' and 'POST' requests.

## Anatomy of fetch()

These are the steps to use fetch():

1. Call with a single argument: 'fetch(...)'
   - This single argument (...) is a path of the source of what you want to fetch
2. Responses
   - Fetch() gives us a stream response of data, but we need to be able to read it
   - This response needs 'async' or a 'promise', as retrieving data can take time
   - We need to store the response so that we can work with it (text, blob(img), json)
3. Completion of data stream
   - Grab data the data that's in the body of the response

# Parameters and arguments

In [this video](https://www.youtube.com/watch?v=lqwghHJraag) it is explained that "a parameter is a variable which is part of a methods signature" or to keep it short: parameters are variables. Meanwhile arguments are expressions or values. To give you an example of what the difference is between the two, I created an example function:

```
//a,b are parameters or variabels
const exampleFunction = (a,b) => {
   console.log(a+b);
}

// 5,3 are arguments or expressions/values
exampleFunction(5,3);
```

## Rest parameter & spread operator

ES6 introduced rest paramaters for function parameters. [FreeCodeCamp](https://www.freecodecamp.org/learn/javascript-algorithms-and-data-structures/es6/use-the-rest-parameter-with-function-parameters) explains that "with a rest parameter, you can create functions that take a variable number of arguments. These arguments are stored in an array that can be accessed later from inside the function". The three dots `...` its also called a spread operator In the example below, which was also provided by FreeCodeCamp, it should give you a clearer idea of what a restful parameter is.

```
function howMany(...args) {
  return "You have passed " + args.length + " arguments.";
}

// the console would display "you have passed 3 arguments":
console.log(howMany(0, 1, 2));

// the console would display "you have passed 4 arguments":
console.log(howMany("string", null, [1, 2, 3], { }));
```

Another example I got from [this video](https://www.youtube.com/watch?v=eYLaxFOjIOA) is:

```
const displayName = (first, last, ...middle) => {
console.log(first, middle.join(" "), last);
}

// output in console: Smitty Werben Jager Man Jensen
displayName("Smitty", "Jensen", "Werben", "Jager", "Man");

```

# Javascript destructuring

Destructuring is according to [FreeCodeCamp](https://www.freecodecamp.org/learn/javascript-algorithms-and-data-structures/es6/use-destructuring-assignment-to-extract-values-from-objects), for neatly assigning values taken directly from an object and was introduced in ES6. In [this video](https://www.youtube.com/watch?v=NIq3qLaHCIs), destructuring gets explained as "when you take an object or array and convert these into smaller objects or smaller arrays or smaller variables".

## How does it work?

First we need to know what "destructuring" looks like: `const [variable you want] = array or object you want to destructure;`.
With this we can say:

1. You take the element (array or object) and put it on the right side of the equals sign: `const [] = array to destructure`
2. When you want to destructure an array you use `[]`, like so: `const [array] = ...`
3. The position of the variables within the array or `[]`, decided where the values are gonna get "pulled out" from the that you're destructuring
4. To skip elements in the `[]`, you use `,,`, like so: `const [value1,, value3] = array to destructure`: value2 gets skipped
5. To get the "rest" of the values inside `[]` we use the spread operator (`...`), like so: `const [element1,, element3, ...rest] = array to destructure`

This here below is to give you an example of what destructuring looks like:

```

// you want the first two characters from the array:
const alphabet ["A", "B", "C", "D"];

// ES5 method:
const a = alphabet[a];
const b = alphabet[b];

console.log(a);
console.log(b);

// ES6 method | destructuring:

const [a, b] = alphabet;

console.log(a);
console.log(b);

// ES6 method 2 | skipping value b and saving everything after value c
const [a,, c, ...rest] = alphabet;

console.log(a);
console.log(b);
console.log(rest);

// ES6 method 3 | combining two arrays together
const alphabet ["A", "B", "C", "D"];
const numbers ["1", "2", "3", "4"];

const newArray = [...alphabet, ...numbers];

console.log(newArray);

// ES6 method 4 | destructure a function

function sumAndMultiply(a, b) {
   return[a+b, a*b]
}

const [sum, multiply] = sumAndMultiply(2,3);

console.log(sum);
console.log(multiply);

// FreeCodeCamp example:

const HIGH_TEMPERATURES = {
  yesterday: 75,
  today: 77,
  tomorrow: 80
};

// destructuring | giving new variable names
const { today: highToday, tomorrow: highTomorrow } = HIGH_TEMPERATURES;

// ES6 with nested object destructuring:

const LOCAL_FORECAST = {
  yesterday: { low: 61, high: 75 },
  today: { low: 64, high: 77 },
  tomorrow: { low: 68, high: 80 }
};

// assign new varible lowToday to low and highToday to high
const { today: { low: lowToday, high: highToday } } = LOCAL_FORECAST;

```

# Modifying arrays

Arrays are mutable, which means that you can modify arrays with different methods. I found this image from [this page](https://www.instagram.com/p/ClqJkWnLzDo/?igshid=YmMyMTA2M2Y=) and thought that it was useful to show what different array methods can do:

[[/images/methods.png]]

I'll be mentioning the following methods:

- array.recude()
- array.filter()
- array.map()

## array.reduce()

The `reduce()` array method is according to [this websited](https://code.tutsplus.com/articles/5-real-life-uses-for-the-javascript-reduce-method--cms-39096) used to perform an accumulative action on an array.

The syntax for this is: ([source MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/reduce))

```

// Arrow function
reduce((accumulator, currentValue) => { /* … */ })
reduce((accumulator, currentValue, currentIndex) => { /* … */ })
reduce((accumulator, currentValue, currentIndex, array) => { /* … */ })

reduce((accumulator, currentValue) => { /* … */ }, initialValue)
reduce((accumulator, currentValue, currentIndex) => { /* … */ }, initialValue)
reduce((accumulator, currentValue, currentIndex, array) => { /* … */ }, initialValue)

// Callback function
reduce(callbackFn)
reduce(callbackFn, initialValue)

// Inline callback function
reduce(function (accumulator, currentValue) { /* … */ })
reduce(function (accumulator, currentValue, currentIndex) { /* … */ })
reduce(function (accumulator, currentValue, currentIndex, array) { /* … */ })

reduce(function (accumulator, currentValue) { /* … */ }, initialValue)
reduce(function (accumulator, currentValue, currentIndex) { /* … */ }, initialValue)
reduce(function (accumulator, currentValue, currentIndex, array) { /* … */ }, initialValue)

```

## array.filter()

Array.filter creates a new array and is able to remove certain variables out of the array.

An example on how to use this is (example shown in [this video](https://www.youtube.com/watch?v=4_iT6EGkQfk)):

```

const number = [1, -1, 2, 3];

const filtered = numbers.filter(function(value) {
   return value >= 0;
})

// console won't show -1

console.log(filtered);


```

## array.map()

Array.map creates a new array and according to [Programming with Mosh](https://www.youtube.com/watch?v=G3BS3sh3D8Q) we can map each item in the array to something else.

An example on how to use this is (example shown in video):

```
// How to show numbers in a li element

const number = [1, -1, 2, 3];

const filtered = numbers.filter(n => n => 0);

filtered.map(n => "<li>" + n + "</li>")

console.log(filtered);

```

# Sources

1. https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch#:~:text=The%20Fetch%20API%20provides%20a,resources%20asynchronously%20across%20the%20network
2. https://www.freecodecamp.org/learn/javascript-algorithms-and-data-structures/#es6
3. https://www.dopinger.com/blog/what-are-parameters-in-programming
4. https://www.freecodecamp.org/learn/javascript-algorithms-and-data-structures/es6/use-the-spread-operator-to-evaluate-arrays-in-place
5. https://www.youtube.com/watch?v=4_iT6EGkQfk
6. https://www.instagram.com/p/ClqJkWnLzDo/?igshid=YmMyMTA2M2Y=
