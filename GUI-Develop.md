## Developing NanoJ-Fluidics ##

If you would like to contribute to NanoJ-Fluidics, we provide here instructions on how to download the source and compile it.

### Environment ###

The project was written entirely in Java and was built around the [Micro-Manager][micromanager] core library. We used [IntelliJ IDEA][intellij] to write and compile the project and as such we provide a complete set of IntelliJ IDEA project files to enable developers to download the project and compile with no (or minimal) setup required. If you choose to use IntelliJ IDEA, all you have to do is:

1. Clone the repository from the [Github repository][repo] into a directory on your file system.
2. When starting IntelliJ, choose the option to `Open` an existing project.
3. Choose the directory where you cloned the project into.

That should be all that is required to compile and run the code. The source includes the few external libraries that are required and the file structure was designed to OS agnostic (_tested on Windows 7, 10 and Mac OSX_).

### Compiling and running in IntelliJ IDEA ###

The project is prepared to compile and create the Jar files. You simply start the build process by pressing the button highlighted by the red box on the image below.
![build][1]


### Dependencies ###

### NanoJ-Fluidics pump plugins ###

If you would like to control pumps other than the lego pumps and still use our GUI, you can. NanoJ-Fluidics uses a plugin system to enable anyone to extend the capabilities of the software to control any other pump.

[micromanager]: https://micro-manager.org/wiki/Micro-Manager_Programming%20Guide
[intellij]: https://www.jetbrains.com/idea/
[repo]: https://github.com/HenriquesLab/NanoJ-Fluidics
[1]: https://github.com/HenriquesLab/NanoJ-Fluidics/blob/master/Files/build.png?raw=true