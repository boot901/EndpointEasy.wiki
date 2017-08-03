# StartConfig

Startconfig is a message that allows for the first parts of an endpoint configuration to be created
error queue, endpoint configuration variable, and installers if required.

e.g. 
    `var e=StartConfig( "debug.ClientUI" ,"debug.error",false)`  will create a endpoint with the name of debug.ClientUI, the error queue debug.error, and will disable installers so the endpoint will have to be preinitialized