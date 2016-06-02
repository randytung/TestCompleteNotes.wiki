Name Mapping is important in order to name objects in memory that will be used over and over again
* Name Mapping has Mapped Objects, Aliases (what the mapped object corresponds to), and the right has the workspace where you can create changes to the mapped Objects
* When you create any script that accesses objects in a GUI, Name Mappings will automatically be created
  * Name Mapping helps avoid finding the object the Memory way
    * If there are any changes in the hierarchy, all of the previous uses will fail because it will not be accurate anymore
    * Therefore, using the Name Mapping will make it shorter and easier to read, as well as more flexible if in case there are any changes
  * You can also drag the Name Mapping to the Aliases in order to access it without wasting time to write out the whole entire hierarchy 
  * Make changes of the name of the field in the Name Mapping to cause changes throughout all instances or uses of that field

## Manual Name Mapping
Before starting to record your script, you can go into the Object Browser, find the program you want to test, find the field you want to make, and right click and select "Map Object"
* There are options when you select that to either map everything, or only map the parents of the Object you want to map
* Then choose the names that you want for the objects

## Conditional Find/Extended Find
* Sometimes there can be a child that is a direct child of the parent, but there can be newly added containers before the child, which will add more levels of hierarchy in between the two
  * This will cause problems because now, the script that you wrote will not have an accurate Name Mapping to the object you wish to work with
* Checking the box, Extend Find, will help solve that problem because now, it knows that it is a child, but it doesn't have to be a direct child
  * Therefore, it will go through all of the levels of its children until it finds the correct Object. 
  * Easier to read and understand, solves hierarchy problems

## Dynamic Object Location
* Name Mapping is good, but it is only useful for static data. If you are ever working with a database where the contents are dynamic, a lot of time will be wasted in order to constantly map everything. 
* Another situation is if you were accessing a set of objects that is from an external source (EX: the control browser for VTPro comes from the Smart Graphics, not VTPro
* In this scenario, you should use functions called FindChild and FindAllChildren in order to dynamically find objects in scripts
  * First parameter is an array of the property names to identify the object by
  * Second parameter is an array of the values for the respective property
  * Third parameter is how far down the hierarchy to look for the object. 0 = Children, 1 = Children and Grandchildren, etc
  * Example: `Call afxWnd100.FindChild(Array(“Text”), Array(“Buttons”), 0).Click()`
