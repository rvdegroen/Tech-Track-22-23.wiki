# Table of Contents

- [](#)
- [](#)
- [](#)
- [](#)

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

Destructuring is according to [FreeCodeCamp](https://www.freecodecamp.org/learn/javascript-algorithms-and-data-structures/es6/use-destructuring-assignment-to-extract-values-from-objects), for neatly assigning values taken directly from an object and was introduced in ES6. In [this video](https://www.youtube.com/watch?v=NIq3qLaHCIs), destructuring gets explained as ""

This here below is to give you an example of what destructuring looks like:

# Array.map()

# Array.filter()

# Array.reduce()

Source: https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch#:~:text=The%20Fetch%20API%20provides%20a,resources%20asynchronously%20across%20the%20network, https://www.freecodecamp.org/learn/javascript-algorithms-and-data-structures/#es6, https://www.dopinger.com/blog/what-are-parameters-in-programming, https://www.freecodecamp.org/learn/javascript-algorithms-and-data-structures/es6/use-the-spread-operator-to-evaluate-arrays-in-place
