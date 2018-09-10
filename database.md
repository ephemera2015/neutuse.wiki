To use neutuse, you must run an instance of  database first.

The command is:  

`neutuse run database [-a ADDR] [-b BACKEND] [-d DEBUG] [-r RETRY] [-l LOG] [-c CONFIG]  `

**ADDR**: Address that the data base will be running, default is 127.0.0.1:5000.  
**BACKEND**: Backend of the data base. The format refers to http://docs.sqlalchemy.org/en/latest/core/engines.html . default is sqlite:///test.db. Currently only sqlite database type is supported.   
**DEBUG**: Enable debug mode or not.  
**RETRY**: Enable retry mechanism or not. If this is turned on, expired tasks will be fetched again.  
**LOG**: Log file.   
**CONFIG**: Config file. If this option is set, neutuse will load options from config file.

When the database if running, you can monitor the system via url: ADDR/tasks. If you use default ADDR option to run the database, this url should be http://127.0.0.1:5000/tasks 