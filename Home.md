## What is MPPT

#### The Maximum Power Point Tracking or MPPT is based around a synchronous buck converter circuit. It works by stepping the higher solar panel voltage down to the charging voltage of the battery. The Arduino tries to maximize the watts input from the solar panel by controlling the duty cycle to keep the solar panel operating at its maximum power-point.

#### This is considered one of the most efficient implementations of a charge controller. The MPPT controller is more sophisticated and more expensive. It has several advantages over the earlier charge controllers such as Pulse-Width-Modulation. It is 30 to 40 % more efficient at low temperatures. But making an MPPT charge controller is a little bit complex in comparison to other methods.

***

## Charge Control Block Diagram
![](https://github.com/JoshSilver8/MPPT-Charge-Controller/blob/master/Photos/MPPT%20Charge%20Controller%20Block%20Diagram.png)
##### The primary goal of this project is to safely and efficiently charge takes an input up to 20V from a 100W solar panel and convert to a 12V charging output.