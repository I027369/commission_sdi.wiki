This page describes how to use XSA Job Scheduler to schedule stored procedure which call to the Odata API of SAP Commission. Job scheduler can schedule multiple type of task but in this tutorial we will focus only on scheduling OData API call using a stored procedure. Note that for standard modeled flowgraph use DP Agent Task Monitor to monitor and schedule. 

In SAP Commission data migration use case there is scenario of calling Odata API from SDI as the last step to migrate the data from stage tables to main tables using validate and transfer types. Such use case requires a procedure with DML statements like INSERT, DELETE or UPDATE. **Flowgraphs which use procedure containing DML statement are **NOT** available in the DP Agent Task Monitor for scheduling and monitoring.** To overcome this gap we use Job Scheduler to schedule the stored procedure. You can also schedule procedure based flowgraph using Job Scheduler but in this example we are scheduling the procedure directly.


![](https://github.com/I027369/commission_sdi/blob/master/Job%20Scheduler.png)


As shown in this picture above we need 3 components

1. Job scheduler and CRON job - The pre-requisite is that Job Scheduler is enabled on the Hana Server. It is service on the XSA. You should have access the URL which can launch Job Scheduler dashboard for your space. The URL for the Job Scheduler would like following
https://jobscheduler-dashboard.XXXX.calliduscloud.com
You should also be knowing the name of the Job Scheduler enabled in your space. this information is needed while creating Node JS application. Next thing is to create a CRON job using Node JS application. 

2. Node JS application - We need to create a Node JS application which is having two parts 

a) It is having logic to executer the Hana based stored procedure 

b) It is having CRON job definition

When you deploy the Node JS application for the first time you need to ask the support team to enable the application URL so that it can be called by CRON job.

3. Stored Procedure - There should already stored procedure available which you want to execute on any scheduler. This stored procedure could be generated/deployed out of flow graph or it could be created manually

Check the following video tutorial which helps in creating such an application. Modify you project appropriately for executing the stored procedure instead.

https://www.youtube.com/watch?v=sLRqzcymSWs


You can also take a look at the following sample project

https://github.com/I027369/commission_sdi/blob/master/JobSchedule_New.zip


Logging Information - Note that you will have to write the logic to log the success/failure information to some logging table in the EXT schema. This table data can be extracted to check log information. 

For example following steps describe how you can create log details

Step 1. Create a table e.g. "Activity_Log" with following attribute - UUID, DateTime, Varchar (255), Varchar (255), Varchar (255), Varchar (255)

Step 2. Create a procedure e.g. SP_ACTIVITY_LOG

Step 3. In your stored procedure call SP_ACTIVITY_LOG with log details like in the below example

CREATE PROCEDURE EXT.SP_LOAD_VM_CREDIT () AS
BEGIN
                DECLARE vLogId VARCHAR(50) = LEFT(SYSUUID,20);
                DECLARE vTime LONGDATE = CURRENT_TIMESTAMP;
 
                vTime = CURRENT_TIMESTAMP;
                // capture log in the activity log table using procedure
                EXT.SP_ACTIVITY_LOG(:vLogId, vTime, 'SP_LOAD_VM_CREDIT',  'START',  'VM_CREDIT',  'Procedure started');
 
                // Business logic to accomplish step 1 table
                //{
 
                //}
 
                vTime = CURRENT_TIMESTAMP;
                EXT.SP_ACTIVITY_LOG(:vLogId, vTime, 'SP_LOAD_VM_CREDIT', 'TRUNCATE',  'VM_CREDIT',  ‘Step 1 completed');
               
                // Business logic
                //{
                               
                //}
 
                vTime = CURRENT_TIMESTAMP;
                EXT.SP_ACTIVITY_LOG(:vLogId,  vTime, 'SP_LOAD_VM_CREDIT',  'END',  'VM_CREDIT',   'Procedure completed’) ;
                COMMIT;
END
