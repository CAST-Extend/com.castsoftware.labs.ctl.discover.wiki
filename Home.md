Welcome to the Mainframe com.castsoftware.labs.ctl.discover wiki!

>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST Labs Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

***

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#aipcompatibility)
- [Supported DBMS servers](#supporteddbms)
- [Configuration instructions](#configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#analysis)
   - [Checks to be performed upon analysis](#checks)
- [What results can you expect?](#expect)
   - [List of custom objects](#objects)
   - [List of links between custom objects](#links)
   - [Sample graphical view in Enlighten](#graphical)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#limitations)
- [Release Notes](#rn)

<a name="introduction"></a>
# Introduction 
This is an extension for processing Mainframe Control Parms/Cards.

<a name="situation"></a>
# In what situation should you install this extension?
If your application consists of control parameter files,use this extension of to discover if it contains sqlscript/easytrieve/C language/REXX/JCL. Note: Its a Utility extension. It need not be installed on the triplet since it contains main() method.

Use Cases of Extension:
- 
Discover Mainframe Control Parameter files.

<a name="aipcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with all AIP versions from 8.3.0, and will be also in future versions.
Furthermore, it has been tested with:    
- CAST AIP 8.3.6  

<a name="supporteddbms"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS3 | CSS4 | PG on Linux|
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 


<a name="configuration"></a>
# Configuration instructions

Once registered, this extension is integrated to the normal process of CAST analysis.

<a name="operation"></a>
# Operation instructions
DONT INSTALL the extension. Run the desired BATCH scripts from binary folder after adapting to your environment.

<a name="preparation"></a>
## Source preparation and analysis configuration instructions
Note:
1. All the bat files described below are in binaries folder.
2. Before executing the batch files, update these with the location of python executable location, input folder location and the output folder location.

There are three processes in this extension.
1. **Split_Mainframe_Punch_File.bat**
Sometimes, Customer may deliver the Mainframe Control parm files into a punch file. In such cases, it is necessary to split the punch file into different individual files.
Execute this batch file.
Inputs are
          a. directory where Punch file(with .txt extension) is present.
          b. log file location
          c. Python executable folder
          d. app name
          e. header format. executue VMEMBER/MEMBER etc.

Output:
          a. directory with individual control parameter files with '.ctl' extension is created.

If customer has delivered Control Parameter folder instead of punch file, then skip this step and proceed to next step.
But ensure all the files in the folder has '.ctl' extension.

2. **Mainframe_CTL_Discoverer.bat**
Control parameter files can be sqlscript/utilities etc. Some these files can be analysed via CAST AIP/UA exteension. But it is necessary to proper file extensions.
This batch file helps to discover the language associated in the file.
At present, three languages are identified.
SQLscript
CA-Easytrieve Language
C Language

Execute this batch file.
Inputs are 
          a. directory where Control files are present(with .ctl extension) is present.
          b. log file location
          c. Python executable folder
          d. app name
          e. header format. executue VMEMBER/MEMBER etc.

Output is
   - Folder with all the SQL files(Analyze with SQL Analyzer)
   - folder with all .ESY file(Analyze with Easytrieve extension)

3. **JCL_Procedure_Update.bat**
In order to create links between Cobol DB2 program and the JCL step, it is necessary to resolve symbolic parameters in the JCL procedures. 
This batch file resolves the symbolic parameter values used in SYSTSIN DD Card in JCL Procedure.
Inputs are
          a. directory where Control files are present(with .ctl extension) is present.
          b. log file location
          c. Python executable folder

<a name="analysis"></a>
## Analysis processing
1. After executing batch file in above step 2, Control parameters files are expected to have .ctl extension.
3. Symbolic overridden parameters in JCL Procedures in SYSTSIN card will be resolved.

## Checks to be performed upon analysis

Once the Extension has been used in the CAST AIP analysis/snapshot process, this sections describes the typical outputs, results that can be expected, depending on the extension type. It present, the typical outputs, objects and links in case of extension of technology coverage that can be displayed in CAST Enlighten


<a name="expect"></a>
# What results can you expect?

1. Mainframe control parameter punch file will be split into multiple files.

![zOS_control_punch_file](https://github.com/CAST-Extend/com.castsoftware.labs.ctl.discover/blob/master/Mainframe_ctl_punch_file.png)

![zOS_split_control_file](https://github.com/CAST-Extend/com.castsoftware.labs.ctl.discover/blob/master/Split_Parm_File.png)

2. CTL type is discovered. Currently, SQL/Easytrieve/C languages are recognized. Files are renamed to .sql/.esy/C extension and moved to different folders in order to package it separately.

Note: Only SQL DML is supported.

![CTL Discoverer](https://github.com/CAST-Extend/com.castsoftware.labs.ctl.discover/blob/master/CTL_Discoverer.png)

3. Symbolic parameter in the JCL procedures is updated.

Before running dynamic_to_static

![Before_Dynamic_to_Static](https://github.com/CAST-Extend/com.castsoftware.labs.ctl.discover/blob/master/Before_Dynamic_to_Static.png)

After running dynamic_to_static

![After_Dynamic_to_Static](https://github.com/CAST-Extend/com.castsoftware.labs.ctl.discover/blob/master/After_Dynamic_to_Static.png)


## List of links between custom objects
none

<a name="graphical"></a>
## Sample graphical view in Enlighten
none

<a name="rules"></a>
## List of quality rules
none


<a name="knownIssues"></a>
# Known issues

1. Embedded SQL in a programming language is recognised but files will be .sql. so please check the content of file.

<a name="limitations"></a>
# Limitations and potential enhancements
JCL Overrides to JCL Procedure is not taken into account since its dynamic.

<a name="rn"></a>
# Release Notes

## Version 1.0.0 Release Notes
* Initial version created by Cast labs Community.

## Version 1.0.1 Release Notes
* Minor fix.

## Version 1.0.2 Release Notes
* Tool can now recognize Eagle88 code.

## Version 1.0.3 Release Notes
* Mainframe_CTL_Discoverer.bat now supports splitting different file extensions into separate files. Config to be done in appconfig.xml.
sourcefile -- provide the pds dump file extension(without dot)
destfile -- provide the destination file extension(without dot)

## Version 1.0.4 Release Notes
Discoverer batch script supports JCL, REXX.

## Version 1.0.5 Release Notes
Improved discoverer script.

## Version 1.0.7 Release Notes
Specify the ctl file extension in appconfig.xml. Now you can directly provide the deploy path in Mainframe_CTL_Discoverer.bat. Tool will just rename the files to appropriate file extension. 


## Version 1.0.8 Release Notes
zos Assembler files are detected.