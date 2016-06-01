There needs to be a way to create global variables that all tests can access. There are two types of variables

##Temporary Variables
* These types of variables can be accessed by any test and modified by any test, but after the test is finished, it will revert to it's original value

##Persistent Variables
* These types of variables can be accessed by any test and modified by any test, and if a test modifies that variable, that change will be persistent and linger to any other tests that call that variable. 

## Suite Variables
These are variables that can be accessed throughout different projects. 
* This can be done by creating persistent and temporary variables at the Project Suite Level