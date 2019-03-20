March 11-15

On Monday, I got more feedback from Matt on the A2D I2C Board to fix remaining issues and add an LED tied to the alert pin. 

On Tuesday, I continued working on designing a fitting layout for DPEA IO Hat after correctly aligning the GPIO pin header strip and the necessary capacitors. I also worked on testing out the functionality of the BOB-12009 chip since it appears to occasionally misread low voltages as high. We breadboarded it and realized that it needs to be used in conjunction with a logic level transistor chip that can pull readings to the extremes of low and high voltage, so misreadings do not occur.

Wednesday: absent

On Thursday, we realized that the only reasonably-sized chips to serve the needed purpose with the BOB-12009 were surface mounts. Since I have never soldered surface mount ICs and the inclusion of this chip would certainly be ubiquitous through DPEA custom boards, I did some online research on the methods of surface mount soldering and whether it was reasonable to use the chip. 

On Friday, I began modifying the Slush IO Breakout Board, Bidirectional Logic Converter Board, and DPEA IO Hat board to incorporate the new parts into both the layout and schematic. It will certainly cause some space issues in the DPEA IO Hat board, but it is necessary. 

Figure 1: How we tested the functionality of the BOB-12009 with the Schmitt Trigger chip. 
[[pictures/IMG_6866.jpg]]

Figure 2: How we plan to use the Schmitt Trigger in DPEA boards. 
[[pictures/IMG_6872.jpg]]