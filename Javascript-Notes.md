# Table of Contents

- [](#)
- [](#)
- [](#)
- [](#)

# About This Page

During every project I learn new things and sometimes I want to keep track of these things. To do that I try to keep my notes in one place. I will be writing here about the things regarding Javascript that I might want to look back on.

# Fetch()

MDN describes fetch() as an "API that provides a javascript interface for accessing and manipulating parts of the protocol, such as requests and responses (GET & POST). It also provides a global fetch() method that provides a logical way to fetch resources asynchronously across the network".

To put it short: it allows you to fetch all sorts of data, information or even images. Fetch can both use the 'GET' and 'POST' requests.

## Anatomy of Fetch()

These are the steps to use fetch():

1. Call with a single argument: 'fetch(...)'
   - This single argument (...) is a path of the source of what you want to fetch
2. Responses
   - Fetch() gives us a stream response of data, but we need to be able to read it
   - This response needs 'async' or a 'promise', as retrieving data can take time
   - We need to store the response so that we can work with it (text, blob(img), json)
3. Completion of data stream
   - Grab data the data that's in the body of the response

Source: https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch#:~:text=The%20Fetch%20API%20provides%20a,resources%20asynchronously%20across%20the%20network.

# What is an API?

API stand voor "Application Programming Interfaces". In a Udemy course, and API gets described as "a set of commands, functions, protocols and objects that programmers can use to create software or interact with and external system". It's basically a piece of code that someone else wrote which you can use, so that you save time as a developer.

## What is a RESTful API?

On [this website](https://www.redhat.com/en/topics/api/what-is-a-rest-api#:~:text=A%20REST%20API%20(also%20known,by%20computer%20scientist%20Roy%20Fielding) a RESTful API gets explained as "one that conforms to the constraints of REST architectural style and allows for interaction with RESTful web services". This means that when a client makes a request via a RESTful API, the information that gets delivered is in one of the several formats via HTTP:JSON, HTML, XLT, PYTHON, PHP or as plain text.
