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

## Timing
Accessing time for objects can take more than 1 second to complete, and TestComplete may time out and fail before you had enough time to grab that object. Therefore, there are methods that can be used to make TestComplete wait
* **Project Timing**
  * Click the project, go to Properties tab, click Playback
  * Auto-Wait timeout is the amount of time that the test is willing to wait before it times out if it does not have the object it needs
  * Creating this setting will globally apply to all scripts in the project, so it can potentially cause a lot of wasted time. 
  * Should not depend on this, leave it at the default (10,000 ms, 10 seconds)
* **WaitAliasChild**
  * Handle timing only for objects which are namemapped - this will take in the name of the namemapped object that is a child of the object and wait for a specific amount of time for the object to appear

`Set wndAfx = vtpro.wndAfx`
will change to
`Set wndAfx = vtpro.WaitAliasChild("wndAfx", 30000)`

* Applying the WaitAliasChild in the Set is good because it will return if the object is found, and will return nothing if it was not found. 
* if you want to check if it was accessed, do the following:

```
If wndAfx.Exists = True Then
  '[The rest of the script here]
Else
  Call log.Error("VTPro's main window never launched!")
End If
```
* **Loops** 
  * What if FindChild does not give the immediate result? Then you need to loop for a specific amount of time until you find it, or until you time out
Instead of `Call afxWnd100.FindChild(Array(“Text”), Array(“Buttons”), 0).Click()`
Do 
``` 
timeout = 0
Do
  Call Delay(1000)
  Set cat = afxWnd100.FindChild(Array("Text"), Array("Buttons"), 0)
  timeout = timeout + 1
    
Loop While cat.Exists = False And timeout < 30

Call cat.Click()
```
* **WaitProperty**
  * What if you have the object you need, but you need to wait for it to reach a particular state?
` Call dlgEnterNewPageName.btnOK.WaitProperty(“Enabled”, True, 30000)`
  * This will check if the property of enabled is true, and will wait for 30 seconds

* **Delay**
  * Never hardcode a delay (EX: Call Delay(1000))
  * It will either sit there and waste time, or it will move too quickly and then fail.
  * Always create a delay based on a condition or a trigger
  * I can do it in the previous example (^Loops) because there is another condition that I am waiting for to be satisfied
  * Never simply put a delay in between two steps without a condition
* **Timeouts**
  * There should always be timeouts to make sure the test fails if it waits too long
  * However, timeout numbers should not be arbitrary. See how long specific things take on your computer, see if your computer is fast, and adjust accordingly
  * EX: If starting VTPro takes 15 seconds on your computer, and your computer is relatively fast, then your timeout should be 25 seconds to consider slower computers
