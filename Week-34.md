May 6-10th

Monday: I worked on various electrical for ball wall through the day, including wiring up and mounting power supplies, fuse boxes, and AC/DC converters; creating power cables with the AMIB ends; adding wire extension PCBs and connectors onto the AMIB to create more I/O spaces for the high volume of ball sensors, cutting out spacers and other acrylic parts and tapping, and more. Essentially, all electrical came together today, and since ball wall leaves for Denver tomorrow, it was necessary to finish all the components. I stayed well into the evening to make this a reality, doing whatever jobs needed to be done concerning electrical.

Tuesday: I made labels the entire morning for the ball wall’s multitude of electrical cables between various components such as ball sensors and one of the two arduinos. My lack of experience with excel and the label maker made this a frustrating, but ultimately successful endeavor. I also shortened a few power cables on the project. In the afternoon, I soldered up the A2D I2C boards that shipped in over the weekend for the Light Mixing Project. 

Wednesday: I worked all afternoon to solder up the first DPEA IO Hat board and caught a variety of errors. First, some components could use more silkscreen for clarity, such as the inputs and output 3 pin connectors and the value of the capacitors and resistor. Secondly, the component for the RJ connector was incorrect, but thankfully we had another type of RJ connector matching the footprint that we could use instead. Tomorrow, we will begin testing the functionality of the board.

Thursday: I started testing the DPEA IO Hat board and realized that the ground trace featured many unconnected islands due to clearance issues on the back copper. This meant that many of the ground pads were not connected to each other, so I used wire wrapping to connect all the island and create one unified ground plane. I also checked the power traces and found that they were correctly connected to each other and the raspberry pi. Further testing will continue tomorrow.

Friday: I soldered twelve proximity sensors and tested them, and also soldered up 7 more of the Bidirectional boards for various projects. 

Figure 1: Ball wall's electrical set up.
[[pictures/IMG_7836.jpg]]

Figure 2: The soldered up DPEA IO Hat board!!
[[pictures/IMG_7843.jpg]]

Figure 3: The modified DPEA IO Hat Board.
[[pictures/IMG_7849.jpg]]

Figure 4: The current state of my desk due to all of the soldering and board building that has happened the past few weeks.
[[pictures/IMG_7850.jpg]]