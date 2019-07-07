_In this page:_
* _constructor of File_
* _no near explanation of the 'settingNames'-map_
* _CalculateOnce()_
* _SetUpButtons()_

***

The constructor of the class **File** is divided in 7 parts.
### 1. Parameters - lines 3-8
The name of the file, the offset between graphs, the available screen region and a reference to the eventmanager are passed.
The font is loaded out of resource 110 (IDB_BITMAP1, defined in 'Resource.rc').
### 2. Open file - lines 10-18
Open code file as a std::ifstream and test for existence -> throws exception
### 3. Load file settings - lines 21-391
* lines 23-254: fill an unordered map mapping from std::string to std::function<void(std::ifstream&)>
(see details on corresponding wiki page 'settingNames')
* lines 256-259: set all settings to 'not initialized'
* lines 261-265: find longest setting name to enable determination whether there was an error in the code file
* lines 268-344: get characters out of every line until they match up with a setting name, then call the function corresponding to that setting (unordered map)
* lines 345-352: calculate starting values for the window appearance
* lines 353-375: error checking (graph colors mapping to number of graphs in this file?)
* lines 378-391: initialize every graph: screen region, offset to screen region, axis color, pixel color, y-axis name and a copy of the font
### 4. Load and execute #Head - lines 393-425
* read line for line and execute each line individually
### 5. Load #Program - lines 426-447 
* read line for line and add them all up together in 'std::string code'
### 6. Execute #Program once - lines 448-451 (and 695-754)
* call 'CalculateOnce()':
* create a stringstream out of 'code'
* extract lines
* calculate line with Parser
* put the requested variable data in the corresponding graphs
### 7. Button setup - lines 453-469 (and 687-693)
* create Iconbars that are showing up under each graph
* SetUpButtons(): determine positions of all Iconbars