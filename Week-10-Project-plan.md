Exercise

![A pair of cissor](https://github.com/2024-Creative-Coding-WYK/reading-research/blob/main/IMG_0598.JPG)
The custom switch I chose is a pair of scissors. I wanted to make it so that when the scissors are open, the wires are not touching, so it is switched off, and when the scissors are closed, the cables are touching, so it is switched on. 

![Wires are attached to the pair of scissors ](https://github.com/2024-Creative-Coding-WYK/reading-research/blob/main/IMG_0599.JPG)
![Photo of the closed scissor and LED is on](https://github.com/2024-Creative-Coding-WYK/reading-research/blob/main/IMG_0600.JPG)
![Photo of the scissor spread and LED is Off](https://github.com/2024-Creative-Coding-WYK/reading-research/blob/main/IMG_0601.JPG)
As shown in the photo above, I attached the wires to the scissors' handles and checked the LEDs for proper operation whenever I opened and closed the handles.

![Sketch of the project](https://github.com/2024-Creative-Coding-WYK/reading-research/blob/main/IMG_0603.JPG)
We're going to use the Pac-Man Catcher p5 sketch we created earlier. We want to change the direction of the catcher's movement depending on the on/off status of the switch. 

[Pac_Man_Modified](https://editor.p5js.org/wyk090877/full/BwxZwAn5O)
This P5 sketch is a modified version of the original sketch to fit the above plan. This version doesn't link with Arduino; instead, it uses mousePressed to make it work as planned. The catcher is coded to move to the right when mousePressed is true (LED ON) and to the left when false (LED OFF). For clarity, we have included text on the canvas to show the state of the LED. 