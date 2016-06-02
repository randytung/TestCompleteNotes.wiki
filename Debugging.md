## Breakpoints
On the right of the script code, there will be line numbers.
* you can click the area to the right of the line number to create a breakpoint
  * This will make sure that the test will stop at the breakpoint line
  * In order to make it move forward, you can call F10 (to make it move forward), F11 (to go into the function that you stopped at ) 
  * Can also set pass counts and conditions to make it only stop at that break point after a certain number of iterations, or for a certain condition (if it is true)
  * If either of them are true, then the break point will stop

## Locals and Watch List
Locals = Local variables in the specific test case
Watch List = You can add a new item that is a variable ( global variable or system variable, such as the CPUUsage) and monitor it as you are stepping line by line

## Call Stack Window
* helps you check the stack frame, if you have a large number of functions calling each other. 
