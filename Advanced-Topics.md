## Event Implementation in TestComplete
Right click project, add, new item, events
* The General events tab has the list of all of the possible events that TestComplete can trigger and intercept 
* Helps your react to specific events
  * Ex: If there is a Log.Error, you can create a function that will output when there is a Log.Error
  * You can also Lock the error, which will fix the problem and not error + fail
  * (LogParams.Locked = true)

## Implementing OnUnexpectedWindow
When running a test overnight, some random window pops up in the middle of the test. In order to manage that window and continue the test, you need to have a way to handle it. 
* all tests are organized in the same manner
* call the GeneralEvents_OnUnexpectedWindow and it will print an error message, wait 10 seconds, x out of the error message and continue the rest of the test. 
