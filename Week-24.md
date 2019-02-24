February 19-22

On Tuesday, I converted the schematic I had made into a PCB. At first, I spent a good portion of time trying to associate existing footprints with the components of the schematic, but I ended up having to create a large amount of unique footprints. Then I created a rough layout with a lot of space just to see how much space I had to work with and how many components I had to include. 

On Wednesday, I met with Mr. Harlow to discuss the layout of the board, and what sort of mounting holes and copper pours will be necessary. We decided to rotate the components so that the resistor network and switches would occupy one side of the board, while the I2C communication would occupy the other to avoid interference. I also redid the traces to take up less space and be on one layer to allow for a ground copper pour covering the back side of the board.

On Thursday, I revised the layout of the PCB I had made to be cleaner, and implemented many of the changes I discussed with Mr. Harlow yesterday. I began working on sorting out net issues so that I could actually make a pour.

On Friday, I created the ground copper pour for the PCB, and then began to figure out the resistor network. For the voltage dividers, the goal is that for a certain current input, two of the six resistors can be combined for an output equal to approximately 3A. Using the resistor kits we have, I picked combinations that would work for an initial current of 15A, 5.2A, and 3.5A. I then added this information to the silkscreen of the board. I also started working on a Bill of Materials for the board so that we could make sure we have all the necessary components. 

Figure 1: The voltage dividers in detail. 
[[pictures/IMG_6821.jpg]]

Figure 2: The board at the end of this week, with the copper pour displayed.
[[pictures/IMG_6823.jpg]]