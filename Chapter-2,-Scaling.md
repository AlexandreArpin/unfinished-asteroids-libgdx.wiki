Has the setup gone well? 

You have probably noticed that the game is running in a small window which is not quite acceptable.

Here are the requirements:

* Desired resolution 640x480
* It's a pixelart game so we don't want smoothing or antialising
* (Android) The game should scale to fill up the whole window
* (Desktop) The game should be in fullscreen

I have asked Mike to give you some advice and this is his reply: 

:email: 
> You can find the main file in `/src/.../DesktopLauncher.java` and `/src/.../AndroidLauncher.java` - some modification to the `LwjglApplicationConfiguration` are required but you should be able to figure out what to do from [their docs on Starter classes and configuration](https://github.com/libgdx/libgdx/wiki/Starter-classes-%26-configuration).

Again [fill out an issue](https://github.com/AlexandreArpin/unfinished-asteroids-libgdx/issues) if you run into problems

Good luck!

\-\-

Joshua Hal

Producer