End of Line (EOL) resistor is needed in a TTCAN (and other) buses to dampen the signals on the line, so the reflections would be suppressed. EOL resistor has a value of 120 Ohms and is connected at the 2 ends of communication lines, between CANH and CANL bus transceiving lines. However, with a varying number of carts in the trail, EOL might differ, thus resistors must be added only at the first end of the bus, at the train and at the last cart. For this reason switching EOLR is introduced.
First simulation was done using a website https://www.falstad.com/circuit/, where a use of NPN type diode was tested. Due to the nature of transistors, and a need of current flowing from collector to emitter, when CANH is set to low and CANH is set to high, both lines of the bus have almost the same voltage, the current won't flow though the transistor and it will not enable the EOLR. See the attached picture:
![Simulation](https://github.com/ErikasBed/DS_MinorProject/assets/127884421/5712d606-74e8-455c-9c80-b6673fd7b8df)

For this reason, a circuit with an Octo-Couple MOSFET switching relay G3VM-41GR6 was tested both in a simulation and application.
A 3.3V enabling signal was sent to the Octo-Couple to enable its output and it did work well. Once switching circuit is enabled, 2 of its terminals has a 10 Ohm resistance between them, thus a EOLR should have only 110 Ohm resistance to make it 120 Ohms once EOL is determined.
![MicrosoftTeams-image](https://github.com/ErikasBed/DS_MinorProject/assets/127884421/55fa1e1c-3ef5-4c27-81df-4fefec37d755)
![MicrosoftTeams-image (1)](https://github.com/ErikasBed/DS_MinorProject/assets/127884421/62d7a100-c2b7-47e7-99b6-3fd1cfb96233)
![MicrosoftTeams-image (2)](https://github.com/ErikasBed/DS_MinorProject/assets/127884421/efa81807-5482-49c5-8175-129a22fb714c)
![MicrosoftTeams-image (3)](https://github.com/ErikasBed/DS_MinorProject/assets/127884421/7dd1ee21-935c-482d-a1a2-7363c3fd54d2)
![MicrosoftTeams-image (4)](https://github.com/ErikasBed/DS_MinorProject/assets/127884421/01e7d5ed-9a68-4cf6-859e-87c645424f01)
