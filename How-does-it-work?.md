# How does it work?

In short, Genius uses more precise gcode analysis to better estimate the remaining print time.  To understand how, you first need to understand how OctoPrint's built-in analysis works.

## How OctoPrint analysis works

First, OctoPrint analyzes the gcode line-by-line and adds up all the time spent, based on the distance traveled and the rate of travel.  Add all those up and get the estimated time to print.

Then, while printing, subtract the print time so far from the estimated total print time and that is the remaining print time:

\sqrt{k}