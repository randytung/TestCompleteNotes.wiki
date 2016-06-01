Checkpoints are used to verify regions in a GUI or in a specific property to make sure that they are working properly.

##Regions
This is used to check certain parts of the GUI, such as the header, the body, or the toolbars/navigation bars. In order to test regions, you first go to the "Region Checkpoint" and then select that target that you want to compare. Then, you will select that same target again and you can select 
* Pixel Tolerance
  * This will check how many pixels that you are willing to accept as different
  * 0 = No tolerance, fail if there is any different pixels
* Color Tolerance
  * This will check how many pixels that you are willing to accept as a different color transparency (lighter or stronger)
  * 0 = No tolerance

There is also a feature called "Comparison Masks" where you can mask parts of the image that you are comparing for situations where you do not want to compare a certain part of an image. 

## Properties
This is used to check the actual values of the fields inside the GUI. With current regions and the other strategies used for testing, it only tests the functionality. However, there needs to be a way to verify the logic behind the actual program or the display of the GUI itself. Property testing will be useful to test that. 

Create a Property Checkpoint by dragging to a target and point to that object. However, for different scenarios such pop ups, we should use the point and fix option.
* Then inspect the property select the one that you want to make a comparison with. It can be a wText, or any other field
* Now you can select the condition, whether it can be greater than, equal, etc
* Change the value according to what the value should be
* Run the test. 


