To use neutuse, you must run an instance of  database first.

The command is:  

neutuse run database [-a ADDR] [-b BACKEND] [-d DEBUG] [-r RETRY] [-l LOG]  
ADDR: Address that the data base will be running, default is 127.0.0.1:5000.  
BACKEND: Backend of the data base, default is sqlite:test.db.  
DEBUG: Enable debug mode or not.  
RETRY: Enable retry mechanism or not. If this is turned on, expired tasks will be fetched again.  
LOG: Log file.  

When the database if running, you can open monitor the system via url: http://ADDR/client. If you use default ADDR option to run the database, it should be http://127.0.0.1:5000/client 