DP Agent Task Monitor is the tool to monitor and schedule the modeled flowgraphs. 

URL for DP Agent Task Monitor -

https://<hana host name>/sap/hana/im/dp/monitor/index.html?view=IMTaskMonitor


Note - There is an exception for flowgraph with runtime behavior "Procedure" which has procedure with DML statements like INSERT, DELETE or UPDATE. Such flowgraph is not available in the DP Agent Task Monitor. For scheduling such flowgraph you can use Job Scheduler feature of XSA.

![Task Monitor](https://github.com/I027369/commission_sdi/blob/master/TaskMonitorImages/TaskMonitor.png)


Sometime "Start" button is not enabled or "Schedule" button is not visible in DP Agent Task Monitor UI. Follow the steps below, if these steps do not work for you create a ticket for support team.
1. Log on to https://<hana host name>/sap/hana/xs/admin/jobs/ with DPConn user
2. Enable the scheduler. Click on Schedule Task row and select Configuration tab.
![](https://github.com/I027369/commission_sdi/blob/master/TaskMonitorImages/Job%20Screen.png)

3. Enter DPCONN and dpconn user's password in fields
4. Check the box (Active) 
5. Confirm by clicking on button “Save Job”

![](https://github.com/I027369/commission_sdi/blob/master/TaskMonitorImages/Configuration%20Tab.png)

6. Logoff/logon on DP Agent task monitor URL again and schedules button should be visible.


Check following help documentation to know about the DP Agent Task Monitor UI tables
https://help.sap.com/viewer/d60a5abb34d246cdb4ab7a4f6b9e3c93/2.0_SPS03/en-US/5ca650491f794b4d8059bc9e22ff1f52.html

Note - Configuring Status Notification, Monitoring Alerts and Retention Period for data are not supported.



Steps to grant access to schedule flow graphs
-----------------------------------------------


Customers usually login to DP Agent task monitor using DPCONN user. This user by default does not have the access to the flowgraphs created in Web IDE. You need to provide the grant to DPCONN user using following steps
1. Log in to the DB Explorer using Web IDE
2. Select HDI Container (created by Web IDE project). For example if your WebIDE project name is "OCTDEMO" then probably your HDI Container may have following name "WEBIDE_PS_IAD0539INFS-et41z41839zaytkn-OCTDEMO-hdi_HanaMod_1"
3. Right click on the HDI Container and Open SQL Console (Admin)
4. In the opened SQL Console we will execute following SQL command to provide the grants to DPCONN user. Adjust you user name in case it is not DPCONN. In this example our Web IDE project is OCTDEMO and Hana Module name in Web IDE project is "OCTMOD" hence the schema name is "OCTDEMO_HDI_OCTMOD_1#DI". The name of schema is formed like this - "ProjectName_HDI_HanaModuleName_1#DI". Replace your project name and Hana module name in "ProjectName_HDI_HanaModuleName_1#DI" to get your schema name. 


--------------------------------------------------------------------
set schema OCTDEMO_HDI_OCTMOD_1#DI

create local temporary column table "#PRIVILEGES" like "_SYS_DI"."TT_SCHEMA_PRIVILEGES";

insert into "#PRIVILEGES" ("PRIVILEGE_NAME", "PRINCIPAL_SCHEMA_NAME", "PRINCIPAL_NAME") values ('SELECT', '', 'DPCONN');

insert into "#PRIVILEGES" ("PRIVILEGE_NAME", "PRINCIPAL_SCHEMA_NAME", "PRINCIPAL_NAME") values ('INSERT', '', 'DPCONN');

insert into "#PRIVILEGES" ("PRIVILEGE_NAME", "PRINCIPAL_SCHEMA_NAME", "PRINCIPAL_NAME") values ('UPDATE', '', 'DPCONN');

insert into "#PRIVILEGES" ("PRIVILEGE_NAME", "PRINCIPAL_SCHEMA_NAME", "PRINCIPAL_NAME") values ('DELETE', '', 'DPCONN');

insert into "#PRIVILEGES" ("PRIVILEGE_NAME", "PRINCIPAL_SCHEMA_NAME", "PRINCIPAL_NAME") values ('EXECUTE', '', 'DPCONN');

call "OCTDEMO_HDI_OCTMOD_1#DI"."GRANT_CONTAINER_SCHEMA_PRIVILEGES"("#PRIVILEGES", "_SYS_DI"."T_NO_PARAMETERS", ?, ?, ?);

drop table "#PRIVILEGES"; 


--------------------------------------------------------------------------
5. The last SQL statement above is to drop the table and is optional.
6. Now you should be able to see all the flowgraph which are part of your WebIDE project in the DP Agent task monitor if you login with DPCONN user.


Steps to schedule the flowgraphs
---------------------------------


1. Select the flowgraph task in Task Overview table.
2. Click the Schedules button. The Schedules dialog appears.
3. To create a new schedule for the task, click Add.
   Select the frequency (once or recurring), interval if recurring (year, month, week, day, hour, minute, second), and the time (local, not server time or UTC) for the object execution.
   Click Schedule. The new schedule is added to the list of schedules for the object.
4. To remove an existing schedule, select the schedule and click Delete.
   The schedule is removed from the list of schedules for the object.
5. Close the Schedules dialog.





