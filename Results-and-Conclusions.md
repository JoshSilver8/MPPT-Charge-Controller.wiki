## Test Results
Apon initial testing I found a few issues with my board that I have further outlined in the "Issues" tab, however, the main problem was using the incorrect library simple for the IRFIZ44N MOSFETS that I used, which had the Gate and the Drain pins switched. This caused my MOSFETS to obviously not work and getting around 0.5V on the output of the board.

After doing some rerouting on the board, I was able to correctly implement the MOSFETs allowing me to get around 13.9V on the output which I tested with a multimeter. I did, however, need to unplug the panel as I found the MOSFETs were heating up more than I was comfortable with. In a second Rev, I will look into heat sinks that can be attached directly to the MOSFET. But as of right now I have a mostly functioning charge controller.

Here we have a test before I made the revisions to the board<br />
<img src="https://github.com/JoshSilver8/MPPT-Charge-Controller/blob/master/Photos/Test%201.JPG" width="300" height="350">

## Conclusions and improvements
Overall I would consider this project a success, I got the opportunity to learn a lot more about power electronics throughout this whole quarter and it was quite interesting and fun to be able to choose our own projects that could be used outside of class. This project was far from perfect. here are some future improvements that I would like to make to the board better.

* Fix code to read out the information properly on the I2C display
* Produce a second Rev of the board fixing all the mistakes made along the way
* Look into implementing a temperature sensor to prevent overheating of components or the charging battery
* Replace the input Screw-Gate terminal with MC4 connectors which used on standard solar panels
* Replace the output Screw-Gate terminal with standard DC female connector
* Design an Enclosure to properly house the circuitry
* Do some extended testing of the charging rates of the controller using a 100W panel



