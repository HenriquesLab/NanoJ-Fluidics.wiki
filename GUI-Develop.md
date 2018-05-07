## Developing NanoJ-Fluidics ##

If you would like to contribute to NanoJ-Fluidics, we provide here instructions on how to download the source and compile it.
The project was written entirely in Java and was built around the [Micro-Manager][micromanager] core library. We used [IntelliJ IDEA][intellij] to write and compile the project and as such we provide complete IntelliJ IDEA project files to enable developers to download the project and compile with no (or minimal) setup required. This structure should also allow any developer to create 

### NanoJ-Fluidics pump plugins ###

If you would like to control pumps other than the lego pumps and still use our GUI, you can. NanoJ-Fluidics uses a plugin system to enable anyone to extend the capabilities of the software to control any other pump.

[micromanager]: https://micro-manager.org/wiki/Micro-Manager_Programming%20Guide
[intellij]: https://www.jetbrains.com/idea/