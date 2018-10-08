Query timeout is controlled on the Connection `Configuration.queryTimeout`.  

When configured, it works in the following manner:  
A timeout future is scheduled on `TimeoutSchedulerPartialImpl`. 
In case query was not completed before the timeout, it will trigger `Connection.disconnect()`.