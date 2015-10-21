Hey gang.  So last week we checked out [NodeJS](https://nodejs.org/en/), an application framework that you drive with (server-side) Javascript.  This lets you do things like create custom web servers, connect to serial devices, and provide other interesting hooks between browser-based interfaces (e.g. p5.js) and the computer.  

Here's how to get setup with Node JS so that it will (a) serve webpages and (b) connect to a serial port for [Arduino](http://arduino.cc).

To install NodeJS and Arduino to get all of this running:

**ON MAC:**

* download and install nodeJS (latest version)
* download and install arduino (latest version)
* open up a Terminal, and 'cd' into the folder where the node server file lives.
* install some packages:
    * npm install mime
    * npm install socket.io
    * npm install serialport
* run your Node script to test things out.

ON WINDOWS:
download and install node version 0.12.7 -> https://nodejs.org/dist/v0.12.7/node-v0.12.7-x86.msi
download and install python version 2.17.10 -> https://www.python.org/ftp/python/2.7.10/python-2.7.10.msi
run the node.js commmand prompt
'cd' into the folder where the node server file lives
install some packages:
npm install mime
npm install socket.io
npm install serialport@1.7.4





The stuff you need is in the Class 12 repository.  The main file you're gonna work with is called 'lukeserver.js'.  You link it into a Node js file that you write by using 'require' and binding it to a variable.  For example:

ON MAC:

var foo = require('./lukeserver.js');
foo.startServer(8080);
foo.startSerial('/dev/cu.usbmodem1411');
foo.debugServer(true);
foo.debugSerial(true);

on PC:

ON MAC:

var foo = require('./lukeserver.js');
foo.startServer(8080);
foo.startSerial('COM3');
foo.debugServer(true);
foo.debugSerial(true);

this will connect to an Arduino and start streaming data on port 8080.


