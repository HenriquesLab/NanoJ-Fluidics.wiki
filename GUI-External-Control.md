## Micro-Manager ##

The GUI has been designed to be controlled through scripts as well as through the GUI. Several of the internal classes are marked as public, allowing developers easy access to most relevant functions. However, the simplest way to control is through a few convenience functions present in the GUI class. This section will show you how to send a few basic commands through BeanShell to the GUI.

### Importing the GUI ###

To get access to the GUI in a BeanShell script, you have to import the package and get a reference to the instance:

```
import nanoj.pumpControl.java.sequentialProtocol.GUI;

seqProt = GUI.INSTANCE;
```

Once this is done, you can access several functions. Most of these return some form of String value that can be used for debugging.

### Available functions ###

`seqProt.startSequence()`

Starts the entire sequence

`seqProt.startSequence(int startingStep, int endingStep)`

Starts just a portion of the sequence, e.g. from steps 2 to 4.

`seqProt.stopSequence()`

Stops the sequence.

`seqProt.sequenceRunning()`

Get whether the sequence is running or not as a boolean.

`seqProt.getCurrentStep() `

Get what is the current step (-1 if not running)

`seqProt.stopAllPumps() `

Stops all currently connected pump.

`seqProt.stopPump(int pumpIndex)`

Stops a specific pump (value from 1 to N connected pump). The index matches the dropdown menus in the GUI.

### Full example script ###

You can find an examples of scripts [in this folder][githubpage]. You will find a basic example of BeanShell script for interfacing with NanoJ-Fluidics along with the script used to carry out the acquisition described in the [paper][paperBioRxivPage].

The example _cellRoundingLive2Fix.bsh_ was used to perform the experiments described in Fig. S8 / Supplementary Note S6 / Movie S3 of the Pumpy paper.

The code is currently capable of:
* **pre-pumps acquisition**: time-course multi-channel multi-position imaging, with focus lock using PFS of the Nikon body on which it was developed. The multi-position can be set in the multi-dimension acquisition of micro-manager. The code will use these positions automatically
* **detect cell rounding**: in each field-of-view, cell rounding is detected by Otsu thresholding and calculation of the average circularity of all objects detected in the field-of-view
* **trigger pump sequence**: as pre-defined in the NanoJ-Fluidics GUI of micro-manager
* *post-pumps acquisition**: time-course multi-channel multi-position **z-stack** imaging, with focus lock using PFS of the Nikon body on which it was developed. 



[githubpage]: https://github.com/HenriquesLab/NanoJ-Fluidics/tree/master/beanshellScripts
[paperBioRxivPage]: https://www.biorxiv.org/content/early/2018/05/14/320416