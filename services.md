Once the database if running, you can run instances of services. Currently only skeletonize service has been provided.

Command:
`neutuse run process NAME [-a ADDR] [-n NUMBER] [-l LOG] [-c CONFIG]
`
  
**ADDR**: Address that the data base is running, default is 127.0.0.1:5000.  
**NAME**: The name of the process to run. Currently, only **_skeletonize_** is available.  
**NUMBER**: Numbers of workers.  
**LOG**: Log file.  
**CONFIG**: Config file. If this option is set, neutuse will load options from config file.