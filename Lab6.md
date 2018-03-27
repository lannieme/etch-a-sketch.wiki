Lannie Miao, collaborator: Yating Zhan, Shanshan Zhang
# Part A. Node Canvas

## Where in this code does the drawing occur?

In the `client.js`, it will use new positions to create drawing  `socket.on('new-pos', function(newPosition) {..}`.

## What are the inputs to the drawing function?

Positions: x and y are the inputs for the drawing function. Positions are read from Arduino sensor.

## How can the screen be cleared?

Once the `rst` message is being sent via `server.js` through Arduino inputs, it will trigger `reset` function in the `client.js`. 

```cpp
parser.on('data', function(data) { // on data from the arduino
  if(data=='rst'){  // if its the 'rst' string call reset
    io.emit('reset');
  }
```

```cpp
socket.on('reset', function() { // on a 'reset' message clean and reste firstMessage
      firstMessage=true;
      ctx.clear();
    });
 ```

# Part B. Etch a Sketch

## Describe which sensors you are using as inputs and why.

We used two potentiometers and one FSR as our inputs. Potentiometers are used to generate x and y positions, as they will take value from 0 to 1023. This will give an accurate positions from analog data. 

Once FSR is pressed with a value more than 10, it will work as a eraser to clear the canvas.

## In what format does the server expect the X & Y values from the Arduino?

The server expects the X Y values as string. e.g. 'x,y'

`var transmitData = [data.split(',')[0],data.split(',')[1]];`

## What else does the Arduino need to do? The sensorCode folder has an almost working example.

Arduino will read the data from potentiometer through port A0 and A1, along from FSR through A2. And then it will send all the data to `server.js` through analog data. 

## What range of output X & Y values do you need? Is it better to map the values from the inputs to the outputs in the Arduino code, the Node code or Client code ? Why?

x and y need to be the width and height of the canvas screen. And it would be better to map those values in the client code as it has the access to the canvas size, but not others.

## How often do you need to be sending data from the Arduino?

We send the data as soon as the x, y position changes.

## Include a copy of the Arduino code, and a copy of your Server and client side code.

### Arduino

```cpp
#define SENSORPINA A0 // x axis
#define SENSORPINB A1 // y axis
#define SENSORPINRST A2 // rst axis

unsigned long targetTime=0;
const unsigned long interval=100; //TODO: How fast should we read
int x = 100;
int y = 100;
int rstValue;
int prev_x = 100;
int prev_y = 100;
void setup(){
  pinMode(SENSORPINA, INPUT);
  pinMode(SENSORPINB, INPUT);
  pinMode(SENSORPINRST, INPUT);
  Serial.begin(115200);
}


void loop(){
  if(millis()>=targetTime){
    targetTime= millis()+interval;
    //Add other sensor read outs
    x = analogRead(SENSORPINA);
    y = analogRead(SENSORPINB);
    rstValue = analogRead(SENSORPINRST);
    if (x != prev_x || y != prev_y) {
      // convert values into a string, combine them into a string that can be understood by server.js
      // send the string over serial
      String newPosition = String(x, DEC) + "," + String(y, DEC);      
      Serial.println(newPosition);
      prev_x = x;
      prev_y = y;
    }
    // Detect if you want to reset the screen(shake the etch-a-sketch)
    if (rstValue > 10) {
    // write the reset message(see server.js) to the serial port
      Serial.println("rst");
    }
  }
}
```
### Server.js

```Javascript
var express = require('express'); // web server application
var app = express(); // webapp
var http = require('http').Server(app); // connects http library to server
var io = require('socket.io')(http); // connect websocket library to server
var serverPort = 8000;
var serialPort = require('serialport'); // serial library
var readLine = serialPort.parsers.Readline; // read serial data as lines

//---------------------- WEBAPP SERVER SETUP ---------------------------------//
// use express to create the simple webapp
app.use(express.static('public')); // find pages in public directory


// start the server and say what port it is on
http.listen(serverPort, function() {
  console.log('listening on *:%s', serverPort);
});
//----------------------------------------------------------------------------//


//---------------------- SERIAL COMMUNICATION --------------------------------//
// start the serial port connection and read on newlines
const serial = new serialPort('/dev/ttyUSB0', {
 baudRate:115200

});
const parser = new readLine({
  delimiter: '\r\n'
});

// Read data that is available on the serial port and send it to the websocket
serial.pipe(parser);
parser.on('data', function(data) { // on data from the arduino
  if(data=='rst'){  // if its the 'rst' string call reset
    io.emit('reset');
  }else{ // any other data we try to forward by spliting it
    var transmitData = [data.split(',')[0],data.split(',')[1]];
    io.emit('new-pos', transmitData);
  }
});
//----------------------------------------------------------------------------//


//---------------------- WEBSOCKET COMMUNICATION -----------------------------//
// this is the websocket event handler and say if someone connects
// as long as someone is connected, listen for messages
io.on('connect', function(socket) {
  console.log('a user connected');
  io.emit('reset'); // call reset to make sure the website is clean

// if you get the 'disconnect' message, say the user disconnected
  io.on('disconnect', function() {
    console.log('user disconnected');
  });
});
```
### Client.js
```javascript
var color =  '#505050';  // This is the drawing color
var radius = 3;           // Constant radio for the line
var socket = io();        // websocket to the server
var previousPosition=[0,0]; // previous position to draw a line from
var ctx = Sketch.create(); //Creating the drawing context
var firstMessage=true;    // What the first message, to start on the first value
var style = 'Line';

    ctx.container = document.getElementById( 'container' ); //reference drawing canvas
    ctx.autoclear= false; // making sure it stays
    ctx.retina='auto';
    ctx.setup = function() { console.log( 'setup' );} // Setup all variables
    ctx.keydown= function() { if ( ctx.keys.C ) ctx.clear();} // handeling keydowns
    // Color form selection
    form = document.getElementById('colorForm');
    form.addEventListener("click", function(event){
      event.preventDefault();
      select = document.getElementById("colorSelect");
      console.log(select.value);
      if (select.value == 'red') {
        color = '#ff0000';
      }else if (select.value == 'blue') {
        color = '#00bfff';
      }else if (select.value == 'green') {
        color = '#008000';
      }else {
        color = '#505050';
      }
    });
    // Stroke form selection
    formStroke = document.getElementById('strokeForm');
    formStroke.addEventListener("click", function(event){
      event.preventDefault();
      select = document.getElementById("strokeSelect");
      console.log(select.value);
      if (select.value == '3') {
        radius = 3;
      }else if (select.value == '7') {
        radius = 7;
      }else if (select.value == '15') {
        radius = 15;
      }else {
        radius = 20;
      }
    });
    // Select line style
    formStyle = document.getElementById('lineStyle');
    formStyle.addEventListener("click", function(event){
      event.preventDefault();
      select = document.getElementById("lineStyleSelect");
      console.log(select.value);
      style = select.value;
    });


    

    socket.on('reset', function() { // on a 'reset' message clean and reste firstMessage
      firstMessage=true;
      ctx.clear();
    });

    socket.on('new-pos', function(newPosition) { // handling new sensor values

      //Map the incoming 10-bit numbers to the height and width of the screen.
      // See https://github.com/soulwire/sketch.js/wiki/API for sketch references
      newPosition[0] = newPosition[0] / 1023 * screen.width;
      newPosition[1] = newPosition[1] / 1023 * screen.height;

      if(firstMessage){ // if its the first message store that value as previous
        firstMessage=false;
        previousPosition=newPosition;
      }else{ // any other message we use to draw.
        ctx.lineCap = 'round';
        ctx.lineJoin = 'round';
        ctx.fillStyle = ctx.strokeStyle = color;
        ctx.lineWidth = radius;
        ctx.beginPath();  //begin a adrawing
        ctx.moveTo( previousPosition[0], previousPosition[1] ); // from
        if (style == 'Line') {
          ctx.lineTo( newPosition[0],  newPosition[1]);
        }else if (style == 'Pi'){
          ctx.arc( newPosition[0],  newPosition[1], 20, 0, PI);
        }else{
          ctx.arc( newPosition[0],  newPosition[1], 20, 0, TWO_PI); // to
        }
        ctx.stroke(); // and only draw a stroke
        previousPosition=newPosition; // update to the new position.
       }
    });
```
# Part C. Make it yours
<img src="https://raw.githubusercontent.com/lannieme/etch-a-sketch/master/IMG_0109.jpg" data-canonical-src="https://raw.githubusercontent.com/lannieme/etch-a-sketch/master/IMG_0109.jpg" width="500" />

**Video:** [Etch a sketch video](https://www.youtube.com/watch?v=xL8kopkvZaw&feature=youtu.be)

**Github:**[Github for lab 6](https://github.com/lannieme/etch-a-sketch)

You will be able to draw using two potentiometers - one controls the x position and the other controls y position. You will be able to change the color of the stroke using the website interface as well as the size of the stroke. Furthermore, the type/shape of the stroke can also be changed. If you are not satisfied with the drawing you created, you can reset the canvas by pressing the FSR.