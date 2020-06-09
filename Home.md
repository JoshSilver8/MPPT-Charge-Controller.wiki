## What is MPPT

The Maximum Power Point Tracker (MPPT) circuit is based around a synchronous buck converter circuit. It works by stepping the higher solar panel voltage down to the charging voltage of the battery. The Arduino tries to maximize the watts input from the solar panel by controlling the duty cycle to keep the solar panel operating at its maximum power-point.

Nowadays the most advance solar charge controller available in the market is Maximum Power Point Tracking (MPPT). The MPPT controller is more sophisticated and more expensive. It has several advantages over the earlier charge controller. It is 30 to 40 % more efficient at low temperatures. But making an MPPT charge controller is a little bit complex in comparison to the PWM charge controller.

Here is a simple block diagram on how this charge controller will operate.

![](https://github.com/JoshSilver8/MPPT-Charge-Controller/blob/master/Photos/MPPT%20Charge%20Controller%20Block%20Diagram.png)