Welcome to the com.castsoftware.uc.generic.queue wiki!
>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license


# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#AIPcompatibility)
- [Supported DBMS servers](#SupportedDBMS)
- [Configuration instructions](#Configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#Analysis)
   - [Checks to be performed upon analysis](#Checks)
- [What results can you expect?](#expect)
   - [List of objects](#objects)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)
- [Release Notes](#RNs)

<a name="introduction"></a>
# Introduction 
This extension provides a mean to create generic queue objects.   

<a name="situation"></a>
# In what situation should you install this extension?
When your JEE Analysis uses messages queues and it is not supported by standard extension `Message Queues Extension`.   
Then you have to prepare one or more files with the .queue extension, to materialize the message queues.   
This extension is responsible to insert the objects according to the description found in *.queue files.    
Linkage will be performed thanks to a dependency.

<a name="AIPcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with all AIP versions from 7.3.6 to 8.3.27, and will be also in future versions.   
It relies on Universal Analyzer and SDK.       

<a name="SupportedDBMS"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS2 and CSS3 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 


<a name="Configuration"></a>
# Configuration instructions

Once registered, this extension is integrated to the normal process of a JEE analysis.   
With CMS, it requires the manual creation of an Analysis Unit.   
With Console, since .queue file extension is unique, the generic discoverer should create the UA job automatically.   (Since Console 1.18)

A custom dependance should be created (in CMS or in Console), from JEE technology, to UA Queue technology or Analysis Unit.  

<a name="Operation"></a>
# Operation instructions

<a name="preparation"></a>
## Source preparation and analysis configuration instructions

Create an UA Analysis Unit, with language `Queue`, and select the root of the application's source code in Deploy folder.    
 

<a name="Analysis"></a>
## Analysis processing

Analysis will be conducted as follow:       
A specific UA job will run to create the queues.   

<a name="Checks"></a>
## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the specific UA job log.    


<a name="expect"></a>
# What results can you expect?
New queue objects of type `QueueObject` will be created, to materialize Message Queue referenced by the source code.   

<a name="objects"></a>
## List of custom objects
| ID          | icon     | Custom object type    | 
| ------------|:--------:|:----------------------|
| 2113005     |<img src="https://github.com/CAST-Extend/com.castsoftware.uc.generic.queue/blob/master/QueueObject.ICO" alt="Queue Object" width="32" height="32"> |Queue Object |


<a name="rules"></a>
## List of quality rules

- none  

<a name="KnownIssues"></a>
# Known issues

- none   

<a name="Limitations"></a>
# Limitations and potential enhancements

- more automation (detection in source code) is welcome   


<a name="RNs"></a>
# Release Notes

## Version 1.0.0 Release Notes  
* First publication   
* Tested with AIP 8.3.26   

