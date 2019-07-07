# A guide to syntax information

The [Simulation Setup](https://github.com/Fractum34254/Simulation-Setup) is doing part 1 automatically, you only have to care about the actual program. Still, I want to lay out the complete process in order to make error handling much easier.

If you want a detailed tour through the code, check out the '[File constructor (CODE)](https://github.com/Fractum34254/Simulation/wiki/File---constructor-(CODE))'-wiki page.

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
* you have to enter the following, there is no specific order required:
* Axis Color (only one, RGB-layout, spaces between R, G and B-part)
* Graph Color (a color for every shown y-variable, RGB-layout, spaces in between)
* y Values (round braces for every different graph, in braces: multiple variables on one graph, spaces in between)
* Time variable (just a single string)
* Repeating per second (integer range from 5 to 1200)

_2. Extracting #Head information_
* you have to put '#Head' after the basic settings, before the only one-time-calculated code
* the code following this statement is only calculated once, but read out the same way as the repeated code below

_3. Extracting #Program - the main part_
* the program expects a variable, then an equal sign, then a mathematical expression (left to right)
* if you use variables in the expression, make sure that you have initialized them somewhere above (can be in #Head)
* within the expression, you can use +,-,*,/,^,(,) but no other sign
* in front of braces, you can use sin, cos, tan, sqrt(square root), abs(absolute value), rnd(random float between 0 an value in the brace)
* at the beginning of the statement, you are able to use 'if (-condition-) -expression-'
* for condition testing, there are >,<,>=,<=,==,!= available
* to test multiple conditions, stack if-clauses behind each other
* blank lines are ignored
* commentaries are possible: write '//' at the beginning of a line - it will be ignored, too

***

If you still have question, please contact me.