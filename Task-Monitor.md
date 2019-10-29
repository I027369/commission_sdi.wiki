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

Note - We don't support status notification, monitoring alerts and retention period for data





