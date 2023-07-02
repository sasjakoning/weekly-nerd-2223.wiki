# The Real Time Web Is Easier Than You Think

## Introduction

When I started the course Communication and Multimedia Design at the Amsterdam University of Applied Sciences, I didn't have much experience with programming. All I had done in the past was to create a portfolio website using hundreds of divs and messy code. When I got to properly learn coding I realized that I really enjoyed it. I started to learn more and more about programming and I started to create more and more projects. I'd get into the details of HTML and CSS and learned all about semantics and accessibility. But one thing that was always a mystery to me was the Real Time Web. How can one user interact with another in real time? How do you create such a live environment? I always thought this was something way beyond my skills far on the horizon. But I was wrong. It's actually quite easy.

## What is the Real Time Web?

The Real Time Web is a way of creating a live environment on the web. This means that when one user interacts with the website, another user will see this interaction in real time. This can be done in many ways. You can create a chat application, a collaborative drawing application, or a collaborative document editor. The possibilities are endless.

### Polling

The first way to create a Real Time Web application is by using polling. Polling is a technique where the client sends a request to the server every few seconds to check if there is new data. This is a very inefficient way of creating a Real Time Web application. It puts a lot of strain on the server and it's not very fast. But it's a good way to get started with the Real Time Web.

### Websockets

The second way to create a Real Time Web application is by using Websockets. Websockets are a way of creating a persistent connection between the client and the server. This means that the client can send data to the server and the server can send data to the client without the client having to send a request to the server. This is a much more efficient way of creating a Real Time Web application. It's also much faster than polling.

![](images/websockets.png)
> Image by [Wallarm](https://www.wallarm.com/what/a-simple-explanation-of-what-a-websocket-is)


## How to create a Real Time Web application using Websockets

Below I'll show you the way I personally did it.

### Step 1: Set up the server

The first thing you need to do is set up the server. I used Node.js for this. You can use any other server-side language you want. I used Express.js to create a simple server. I also used Socket.io to create the Websocket connection. You can use any other library you want. I used Socket.io because it's very easy to use and it's very well documented.

```js
const express = require('express');
const app = express();
const http = require('http').createServer(app);
const io = require('socket.io')(http);

app.use(express.static('public'));

io.on('connection', (socket) => {
  console.log('a user connected');
});

http.listen(3000, () => {
  console.log('listening on *:3000');
});
```

### Step 2: Set up the client

The next thing you need to do is set up the client. I used HTML, CSS and JavaScript for this. You can use any other client-side language you want.

First you'll want to add the socket.io script to your HTML file. You can do this by adding the following line to your head tag:

```html
    <script defer src="https://cdn.socket.io/4.5.4/socket.io.min.js"></script>
```

Then, in your JavaScript file, you'll want to create a socket.io connection to your server. You can do this by adding the following line to your JavaScript file:

```js
const socket = io();
```

### Step 3: Send data from the client to the server

Now that you have a connection between the client and the server, you can start sending data from the client to the server. You can do this by using the emit method on the socket object. You can do this by adding the following line to your JavaScript file:

```js
socket.emit('message', 'Hello World!');
```

By using the emit function, you send a piece of data to the server. The first argument is the name of the event. The second argument is the data you want to send to the server.

### Step 4: Receive data from the server

You can then start receiving data from the server. You can do this by using the on method on the socket object. You can do this by adding the following line to your JavaScript file:

```js
socket.on('message', (data) => {
    console.log(data);
});
```

The "on" function listens to an event. In this case it listens to an event with the name "message". When the server sends a message with the name "message", the function will be called. The function will receive the data that was sent by the server as an argument.

### Step 5: Send data from the server to the client

You can then start sending the data send by one client to another. You can do this by using the emit method on the socket object.

```js
socket.on('message', (data) => {
    console.log(data);
    io.emit('message', data);
});
```

By using "io.emit" instead of "socket.emit", you send the data to all the clients connected to the server. This means that all the clients will receive the data.

### Step 6: Receive data from the client

The client can then receive the data send by the server. You can do this by typing the following line in your client-side JavaScript file:

```js
socket.on('message', (data) => {
    console.log(data);
});
```

And that's it! You've just set up the basics for a real time web application. 

## Conclusion

Turns out the Real Time Web is not that hard to create. It's actually quite easy.

It meant a lot to me to have been able to learn this during the minor Web Design and Development. It's something that opened my eyes to the possibilities of the web. 

Personally I find this topic to be very interesting and important to teach beginning web developers.

## Sources

- [Socket.io](https://socket.io/)
- [Socket.io Documentation](https://socket.io/docs/v4)
- [Wallarm](https://www.wallarm.com/what/a-simple-explanation-of-what-a-websocket-is)
- [Medium](https://medium.com/geekculture/understand-whats-behind-real-time-web-apps-e60168129480)