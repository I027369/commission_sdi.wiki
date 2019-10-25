This page describes how to use the SDI flowgraph to create a Commission Pipeline run to import the data by consuming Odata API. The reason to execute Commission Pipeline run is to move the data from TCMP stage tables to TCMP main tables. The pre-requisite is to have the data already in the stage table with the batch name information.

Following are the steps to create the flowgraph

1. Odata Adapter - if your system does not have Odata adapter already then execute the following SQL statement to create one. In below example we are creating Odata adapter with the name "ODataAdapter"

CREATE ADAPTER "**ODataAdapter"** PROPERTIES ' display_name=OData Adapter;description=OData Adapter' AT LOCATION DPSERVER; 


2. Remote Source - create a remote source for your Commission Odata resource
you need following details to create the remote source
* Commission Odata API URL - it may look something like this "https://XXXX.callidusondemand.com/TrueComp-SaaS/CommissionsService.svc/"
* Commission application user 
* Commission application password

Use the following SQL command to create the remote source
https://github.com/I027369/commission_sdi/blob/master/Remote%20Source.pdf

After successful creation, double click on the newly created remote source and expand the pipeline entities

![Odata Remote Source](https://github.com/I027369/commission_sdi/blob/master/Odata%20Remote%20Source.png)


Troubleshoot - if your remote source does not return the pipeline entities as shown above and gives error then one of the reasons could be that there is forward proxy provisioned for your Hana server in the data center. So get the forward proxy name and port by creating a ticket and add those details in the SQL command.

3. Create virtual table -  Select the pipeline entity and create the virtual table for the pipeline Odata entity.
In this example we created virtual table in the EXT schema with name "VT_Pipeline"

![Virtual table ](https://github.com/I027369/commission_sdi/blob/master/Pipeline%20Virtual%20Table.png)


4. Now we need to enter a new record in the virtual table which we created in the previous step. It will create a new pipeline run. For this activity we will create a new stored procedure in the EXT schema with the name "PipelineRun" as shown in the following link. The procedure inserts a new record in the "VT_Pipeline" virtual table. This stored procedure takes the parameter for batch name which we will pass to procedure when we create flowgraph. Depending on the use case you can already provide the batch name in the procedure, if required. If you inspect the stored procedure you will find that in the procedure we are setting value of various parameter like start date schedule to be 30 seconds from the current time and stage type is "ValidateAndTransfer".

You can find the documentation of the Odata API at the following location
https://XXXX.callidusondemand.com/APIDocument/odata/
replace XXXX with your tenant number. Based on your use case you can choose the payloads as described in the documentation by adjusting the stored procedure accordingly.


https://github.com/I027369/commission_sdi/blob/master/Pipeline%20Procedure.pdf

You can execute the store procedure to check if it is working and able to insert the data in the virtual table. If stored procedure run successfully you can check a new record will be created in the Commission Pipeline run. You can also find this record in the Pipeline Summary UI in SAP Commission application. 

5. Provide Grant - Now we need to provide "Execute" grant on the stored procedure to the Web IDE user. You can see the following grant file as an example. 
https://github.com/I027369/commission_sdi/blob/master/GrantFile.pdf

Documentation for the roles and privileges file 
https://help.sap.com/viewer/4505d0bdaf4948449b7f7379d24d0f0d/2.0.03/en-US/f7381ccf4bc644f286ac72cc54a43478.html

6. Create Synonym - create a new synonym for the stored procedure. So that you can use this in the flowgraph. In this example we created the stored procedure synonym with name - "Synonym_Pipelinerun"

7. Create Flowgraph - In your Web IDE project create a new flowgraph. Using the Add Node palette get the Procedure Node. 
![Procedure Flowgraph](https://github.com/I027369/commission_sdi/blob/master/Flowgraph.png)

Now configure the Procedure node. 
In the procedure name select the synonym which you created in step 6. In the mapping/value column provide the batch name (from stage table data) value. This will go as parameter value to the stored procedure at the runtime. This batch name will be used by the Commission Pipeline to work with the stage data.

![flowgraph configuration](https://github.com/I027369/commission_sdi/blob/master/Flowgraph%20Configuration.png)


Note - As this flowgraph execute the procedure containing INSERT statement therefore change the flowgraph runtime behavior to "Procedure". Open the flowgraph "Properties" and under "Setting" you can find "Runtime Behavior Type" drop down.

8. Save and deploy the flowgraph. Execute the flowgraph to create a new Pipeline run to import the data from stage table to main table.
