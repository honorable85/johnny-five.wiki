NW-GYP
Let's install the nw-gyp:

npm install -g nw-gyp
You will also need to install:

On Windows:
[Python][windows-python] ([v2.7.3][windows-python-v2.7.3] recommended, v3.x.x is not supported)
Windows XP/Vista/7:
Microsoft Visual Studio C++ 2010 ([Express][msvc2010] version works well)
For 64-bit builds of node and native modules you will also need the [Windows 7 64-bit SDK][win7sdk]
If the install fails, try uninstalling any C++ 2010 x64&x86 Redistributable that you have installed first.
If you get errors that the 64-bit compilers are not installed you may also need the [compiler update for the Windows SDK 7.1]
Windows 7/8:
Microsoft Visual Studio C++ 2012 for Windows Desktop ([Express][msvc2012] version works well)
You can get the Python 2.7.8 here and the Microsoft Visual Studio Express 2012 for Windows Desktop here.

Now that we have the nw-gyp and its dependencies installed, let's rebuild the node-serialport module.

Go to the node-serialport folder:

j5nw/
├── app/
|   ├── node_modules/
|   |   └── johnny-five/
|   |       ├── node_modules/
|   |       |   ├── serialport/
|   |       |   |   ├── binding.gyp
|   |       |   |   └── ...
You will see that the binding.gyp is here, so, we can run the nw-gyp command:

nw-gyp rebuild --target=0.8.6
But, if we run it, we will get an error like this:

...
gyp: Undefined variable module_name in binding.gyp
gyp ERR! configure error
...
This error occurs because the serialport is following the node-pre-gyp syntax to define the binding.gyp file (check this list).

From node-pre-gyp project page:

node-pre-gyp makes it easy to publish and install Node.js C++ addons from binaries

In this way, let's install node-pre-gyp tool globally:

npm install -g node-pre-gyp
and run:

node-pre-gyp rebuild --runtime=node-webkit --target=0.8.6
At the end, when the build process is finished, you can see that the process was performed correctly

...
gyp info ok
node-pre-gyp info ok
...
and a new folder for node-webkit environment is created, matching the correct version for the target that you specified:

...
├── serialport/
|   ├── build/
|   |   ├── serialport/
|   |   |   └── v1.4.2/
|   |   |       └── Release/
|   |   |           └── node-webkit-v11-win32-ia32/
|   |   |               └── serialport.node
...
Build and run the application again
Now that we have the correct version of node-serialport module installed to run with node-webkit, let's build our application again.

Double click at the build.bat file. When the build process finished, go to the release folder and open the application.

When we run it, the application looks like normal, but when we try select the serial port in the select button at the top right, an error occurs and the application stops working :(

error_02

Other error, really?
This error occurs because the repl.js makes use of the process.stdin, as you can see here, and node-webkit still not implement it.

So, to resolve this, we need write some little extra lines in our main.js file.

Writing the hook
At the beginning of our main.js file, write the follow code:

var Readable = require("stream").Readable;
var util = require("util");
util.inherits(MyStream, Readable);
function MyStream(opt) {
  Readable.call(this, opt);
}
MyStream.prototype._read = function() {};
// hook in our stream
process.__defineGetter__("stdin", function() {
  if (process.__stdin) return process.__stdin;
  process.__stdin = new MyStream();
  return process.__stdin;
});

...
Here, we are creating the MyStream "class" that inherits from a simple Readable stream and we are setting a _read function for it, that does nothing. Next, we are defining a stdin property for the process object, that will be of type MyStream.

Thus, we fill the gap that the node-webkit does not implement.

Building and running it, again!
Now that we've fixed the process.stdin error, let's build our application again.

Double click at the build.bat file. When the build process finished, go to the release folder and open the application.

Finally our application works correctly and we can interact with it!

Make sure that the Arduino board is plugged and then select the correct serial port.

The video below shows the interactions between our application and a Led component that is attached to the Arduino board.

j5nw

Devtoos and Repl
Since we define that our application is frameless, in the package.json file

{
  ...
  "window": {
    "frame": false,
  ...
}
we can comment/uncomment the line

//win.showDevTools(); 
in the main.js to open or close the DevTools window and interact with the Arduino board and the Led and Motor components in the devtools console.

For example, try turn on and off the Led, writing the following commands in the devtools console:

led.on();
led.off();
This is useful when you need test something quickly or log the outputs in the console to debug it.

Installing Johnny-Five for Node-Webkit directly
Previously in this tutorial, we saw that we need rebuild the node-serialport module to works correctly with node-webkit. In this way, if you like to install it "directly" without the needs of rebuild again the node-serialport, you can run the following command, when you install the johnny-five library.

npm install johnny-five --runtime=node-webkit --target=0.8.6
But, before run this command, make sure that you have installed the nw-gyp tool globally:

npm install -g nw-gyp
and also the node-pre-gyp tool globally:

npm install -g node-pre-gyp
Also, remember that you need to have installed the requirements to run the nw-gyp tool to recompile the node-serialport module from the source code, as discussed earlier (Python 2.7, Visual Studio 2012, etc)

When we run the command

npm install johnny-five --runtime=node-webkit --target=0.8.6
behind the scene, the npm install command will call the node-pre-gyp install, that will call the nw-gyp install, once we specified that the runtime is the node-webkit. It will try recompile from the source every native addon module. In this case, the node-serialport module.

Go ahead!
We have seen in this tutorial how use node-webkit to create a desktop application that uses johnny-five library to interact with an Arduino board and the components attached to it. We also see the errors that occurs over the way and how to correct it.

We use the Windows environment here, but you can taking advantages of node-webkit architecture and create cross platform application with all the power of web technologies and node.js.

You can also inclue back again the ffmpegsumo.dll, libEGL.dll and libGLESv2.dll files and create an application that interact with sounds and videos. You can also use libraries like Three.js to display a 3D objects, taking advantages of GPU acceleration, and interact with it when the user manipulated some physical components attached to the Arduino board.

So, go ahead and try create something more complex and share with us.
