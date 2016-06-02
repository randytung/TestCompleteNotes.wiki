Helps you understand you tests and see what worked and what failed
## Keyword Tests
* go into the Logging sidebar in your workspace
* create a logging message and finish it
* move the message to where you want it to output and then run it

## Scripting Tests
* Log.Message("insert message here")
  * (use ctrl + shift + space to check the parameters of functions)
* Log.Picture("insert the Object hierarchy")
  * this will print the actual image of the GUI you are testing
* Log.Error("error name", "error message") 
  * this will cause a fail in the test
  * Log.Error will automatically send a screenshot when the error was made
  * Log.Error will fail and stop running all of the subsequent tests
    * In order to prevent it from stopping, go into Tools, Current Project Properties, Playback, and uncheck Stop on Error

## Create Testlog Folders and Attributes
KeyWordTests
* go into operations and Log Attributes
  * this can control the attributes of your log message, but then you must add that attribute as a parameter inside the log message that you wish to change
  * can use Last Operation Result to use the Log Attribute that you placed before the log message
* Create Folders to sort the Log messages when running different types of tests overnight
  * Go to operations, and Append Log Folder, give it a name, and place it before the Log messages
  * After all of the log messages that you want to use are completed, use Pop Log Folder




