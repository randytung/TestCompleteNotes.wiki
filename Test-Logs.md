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



