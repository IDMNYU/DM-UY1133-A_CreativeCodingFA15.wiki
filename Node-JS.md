Hey gang.  So last week we checked out [NodeJS](https://nodejs.org/en/), an application framework that you drive with (server-side) Javascript.  This lets you do things like create custom web servers, connect to serial devices, and provide other interesting hooks between browser-based interfaces (e.g. p5.js) and the computer.  

#### SETUP

Here's how to get setup with NodeJS so that it will (a) serve webpages and (b) connect to a serial port for [Arduino](http://arduino.cc).

To install NodeJS and Arduino to get all of this running:

**ON MAC:**

* Download and install [NodeJS](https://nodejs.org/en/download/) (latest version).
* Download and install [Arduino](https://www.arduino.cc/en/Main/Software) (latest version).
* Open up a Terminal, and 'cd' into the folder where your node server file will live.  To run the examples from Class12, 'cd' into that folder.  Remember you can type 'cd' followed by a space in the Terminal and then drag the folder icon over from the Finder and it will fill in.
* Using the Terminal, install some node packages using npm, the NodeJS package manager:
    * npm install mime
    * npm install socket.io
    * npm install serialport
* run your Node script to test things out.

**ON WINDOWS:**

On Windows, we need to use a slightly older version of NodeJS to get the serial driver working.  Hopefully this will be fixed soon.  You will also need Python 2 to compile NodeJS packages... Python comes pre-installed on the Mac; you may have to install it on Windows.

* Download and install [NodeJS version 0.12.7](https://nodejs.org/dist/v0.12.7/node-v0.12.7-x86.msi).
* Download and install [Python version 2.17.10](https://www.python.org/ftp/python/2.7.10/python-2.7.10.msi).
* NodeJS will install a custom command prompt called the 'node.js commmand prompt'.  Run it and you will see a terminal interface.
* In the NodeJS command prompt, 'cd' into the folder where your node server file will live.  To run the examples from Class12, 'cd' into that folder.  Remember you can type 'cd' followed by a space in the command prompt and then drag the folder icon over from the Windows Explorer and it will fill in.
* Using the command prompt, install some node packages using npm, the NodeJS package manager:
    * npm install mime
    * npm install socket.io
    * npm install serialport@1.7.4

#### GETTING IT ALL WORKING

The stuff you need is in the [Class 12](https://github.com/IDMNYU/DM-UY1133-A_CreativeCodingFA15/tree/master/Class12) repository.  The main file you're gonna work with is called [lukeserver.js](https://github.com/IDMNYU/DM-UY1133-A_CreativeCodingFA15/blob/master/Class12/lukeserver.js).  It will serve up websites from the folder where it's run, as well as folders below it in the file system hierarchy. It will also connect to a serial interface (e.g. an Arduino) and dump data from that interface over a web socket to any clients (i.e. web browsers) that are listening. 

You don't run it directly.  Instead, you link it into a NodeJS server file that you write by using 'require' and binding it to a variable.  For example, to create a simple web server, you'd create a Javascript file in the same folder as the 'lukeserver.js' file and write:

    var foo = require('./lukeserver.js');
    foo.startServer(8080);
    foo.debugServer(true);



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
