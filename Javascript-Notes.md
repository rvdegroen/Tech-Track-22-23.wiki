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
