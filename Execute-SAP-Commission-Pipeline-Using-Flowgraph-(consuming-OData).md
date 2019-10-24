This page describes how to use the SDI flowgraph to trigger Commission Pipeline by consuming Odata API. The reason to execute Commission Pipeline is to move the data from TCMP stage tables to TCMP main tables. The pre-requisite is to have the data is already populated in the stage table having the batch name.

Following are the steps to create the flowgraph

1. Odata Adapter - if your system does not have Odata adapter already then execute the following SQL statement to create one. In below example we are creating Odata adapter with the name "ODataAdapter"

CREATE ADAPTER "**ODataAdapter"** PROPERTIES ' display_name=OData Adapter;description=OData Adapter' AT LOCATION DPSERVER; 


2. Remote Source - create a remote source for your Commission application Odata resource
you need following details to create the remote source
a) Commission Odata API URL - it may look something like this "https://XXXX.callidusondemand.com/TrueComp-SaaS/CommissionsService.svc/"
b) Commission application user 
c) Commission application password

After successful creation, double click on the newly created remote source and expand the pipeline entities

![Odata Remote Source](https://github.com/I027369/commission_sdi/blob/master/Odata%20Remote%20Source.png)


CREATE REMOTE SOURCE "Odata_Pipeline"
                ADAPTER "ODataAdapter" AT LOCATION DPSERVER
                                CONFIGURATION '<?xml version="1.0" encoding="UTF-8"?>
<ConnectionProperties name="UI">
  <PropertyEntry name="URL">https://<Commission base URL>/TrueComp-SaaS/CommissionsService.svc</PropertyEntry>
  <PropertyEntry name="proxyserver"></PropertyEntry>
  <PropertyEntry name="proxyport"></PropertyEntry>
  <PropertyEntry name="truststore"></PropertyEntry>
  <PropertyEntry name="isfiletruststore"></PropertyEntry>
  <PropertyEntry name="supportformatquery">true</PropertyEntry>
  <PropertyEntry name="requireCSRFheader"></PropertyEntry>
  <PropertyEntry name="CSRFheadername"></PropertyEntry>
  <PropertyEntry name="CSRFheaderfetchvalue"></PropertyEntry>
  <PropertyEntry name="supportdatefunctions"></PropertyEntry>
  <PropertyEntry name="shownavigationproperties"></PropertyEntry>
  <PropertyEntry name="supportEncodingGzip"></PropertyEntry>
  <PropertyEntry name="followRedirects"></PropertyEntry>
  <PropertyEntry name="extraconnectionparameters"></PropertyEntry>
  <PropertyEntry name="verifyServerCertificate"></PropertyEntry>
</ConnectionProperties>
'
                WITH CREDENTIAL TYPE 'PASSWORD' USING
       '<CredentialEntry name="password">
              <user>**commission user**</user>
              <password>**commission passed**</password>
       </CredentialEntry>';

3. Create virtual table -  Select the pipeline entity. Create the virtual table for the pipeline Odata entity


 