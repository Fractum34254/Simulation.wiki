# A guide to syntax information

The [Simulation Setup](https://github.com/Fractum34254/Simulation-Setup) is doing part 1-... automatically, you only have to care about the actual program. Still, I want to lay out the complete process in order to make error handling much easier.

The Physics Simulation Engine (PSE) reads out .txt-Files.
Here's how:

***

**1. Read 'files.txt'**
* every line is a single code-file, for example 'test.txt'
* the PSE is keeping the order of the code-files (in the main program window: left to right)

***

**2. Read a single code-file**
* this can be broken down again in multiple steps:

_1. Extracting basic settings_
* you have to enter the following:
* Axis Color (only one, RGB-layout, spaces between R, G and B-part)
* Graph Color (a color for every shown y-variable, RGB-layout, spaces in between)
* y Values (round braces for every different graph, in braces: multiple variables on one graph, spaces in between)
* Time variable (just a single string)
* Repeating per second (integer range from 5 to 1200)

_2. Extracting #Head information_
* you have to put '#Head' after the basic settings, before the only one-time-calculated code
* the code following this statement is only calculated once, but read out the same way as the repeated code below

_3. Extracting #Program - the main part_
* 