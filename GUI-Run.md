## Starting the GUI ##

Depending on how you [installed the GUI][install], you can start the application in different ways.

1. *As an ImageJ Plugin*: You can access the GUI from the Plugins>NanoJ-Fluidics menu option.
2. *As a Micro-Manager Plugin*: You can access the GUI from Micro-Manager window and choosing the Plugins>NanoJ-Fluidics menu option.
3. *As a stand-alone application*: You can start the GUI by double-clicking the NanoJ-Fluidics.jar file (or the .bat file, if you are having issues with [dpi scaling][dpi].

## Connecting to pumps ##
![](Files/connect.png)

As soon as the GUI starts, it will present you with the tab to connect to the pumps. It will show you two dropdown lists: one to choose what is the type of pump you are connecting to, and another to choose what is the COM port where the pump is connected. After choosing the appropriate options, you can connect to the pumps. In the case of the Lego pumps, they can control 4 pumps per shield and you can attach several shields. Therefore, when you connect the the Arduino, it will tell the GUI how many shields are installed and provide 4 _sub-pumps_ per shield for you to control through the GUI.

You can connect to as many controllers as you want, the GUI will identify them accordingly. To disconnect to a specific controller, choose it on the list on the middle of the GUI and then click `Disconnect`.

## Directly controlling a pump ##
![](Files/direct_control.png)

The `Direct Pump Control` tab allows you to connect control a single pump directly. The pumps will be listed by the _sub-pump_ number as well as COM port, so you can identify which is which. The GUI need to know the size of the syringe to calculate the movement accordingly, so you have to choose the brand and size of syringe in the dropdown `Syringe`. The flow-rate will update accordingly and allow you to choose how fast/slow you want to go, how much volume to inject and whether to push on the plunger (`Inject`) or to pull on it (`Withdraw`). Finally, you can then start and stop the pump movement from the respective buttons.

## Creating a sequential protocol ##
![](Files/sequential.png)

[install]: GUI-Install
[dpi]: GUI-Install#high-dpi-scaling-issue-when-running-as-a-stand-alone-application