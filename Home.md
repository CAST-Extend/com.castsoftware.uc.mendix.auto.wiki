Welcome to the com.castsoftware.uc.mendix.auto wiki!

Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production. The extension is published under GNU LGPL v3 open source license


#  Table of Content
* [Introduction](https://github.com/CAST-Extend/com.castsoftware.uc.mendix.auto/wiki#introduction)
* [In what situation should you install this extension](https://github.com/CAST-Extend/com.castsoftware.uc.mendix.auto/wiki#in-what-situation-should-you-install-this-extension)
* [CAST AIP versions compatibility](https://github.com/CAST-Extend/com.castsoftware.uc.mendix.auto/wiki#aip-console-compatibility)
* [Supported DBMS servers](https://github.com/CAST-Extend/com.castsoftware.uc.mendix.auto/wiki#supported-dbms-servers)
* [Configuration instructions](https://github.com/CAST-Extend/com.castsoftware.uc.mendix.auto/wiki#download-installation-and-configuration-instructions)
* [Download, installation and configuration instructions](https://github.com/CAST-Extend/com.castsoftware.uc.mendix.auto/wiki#download-installation-and-configuration-instructions)
* [Analysis processing](https://github.com/CAST-Extend/com.castsoftware.uc.mendix.auto/wiki#analysis-processing)
* [Checks to be performed upon analysis](https://github.com/CAST-Extend/com.castsoftware.uc.mendix.auto/wiki#checks-to-be-performed-upon-analysis)
* [What results can you expect](https://github.com/CAST-Extend/com.castsoftware.uc.mendix.auto/wiki#what-results-can-you-expect)?
* [Known issues](https://github.com/CAST-Extend/com.castsoftware.uc.mendix.auto/wiki#known-issues)
* [Limitations and potential enhancements](https://github.com/CAST-Extend/com.castsoftware.uc.mendix.auto/wiki#limitations-and-potential-enhancements)
* [Release Notes](https://github.com/CAST-Extend/com.castsoftware.uc.mendix.auto/wiki#release-notes)
* Versions

## Introduction
The automatic object, rule extension creates based on Transaction XML file which should follow some standard format of XML tree structure. As a result artifacts defined in input XML file based on that artifacts, violation will be shown in dashboard.

## In what situation should you install this extension?
This is built based customer requirement as CAST integration with them.

## AIP Console compatibility
This extension has been tested with AIP Console 1.14.x and above, and AIP 8.3.6 and above.


<a name="SupportedDBMS"></a>
## Supported DBMS servers
This extension is compatible with the following DBMS servers (hosting the triplet):

 

| CAST AIP release       | CSS 2.0 or 3.0 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |   


## Download, installation and configuration instructions
Follow the instructions available at https://doc.castsoftware.com/display/EXTEND/Extending+CAST+AIP to download and install the extension. 
Create Analysis unit. As per operation instrructions

## Operation instructions
<u>Create Analysis Unit through AIP Console (Most recommended approach)</u><br>
![Console_AU](https://user-images.githubusercontent.com/17064023/92860966-853c4980-f416-11ea-92f7-571d5ea89c19.jpg)

<u>Create Analysis Unit with CAST-MS (Legacy approach)</u><br>
![AU](https://user-images.githubusercontent.com/17064023/92746789-32747a80-f3a1-11ea-9ac0-2faf00a946b3.jpg)

## Analysis processing
## Checks to be performed upon analysis
As for any analysis, the following checks must be performed in order to ensure correct results:

* Check the logs described below:
Application Extension log : this log is stored in LISA folder.


## What results can you expect?
![Objects](https://user-images.githubusercontent.com/17064023/92729534-1a482f80-f390-11ea-820a-2ace22ea04c8.jpg)

<br>

Link : Parent child - Call link

![Call link](https://user-images.githubusercontent.com/17064023/92743028-cfcdaf80-f39d-11ea-81ef-10f160aaa93d.jpg)

Engineering dashboard - Object browser

![Object browser](https://user-images.githubusercontent.com/17064023/92743768-7619b500-f39e-11ea-8844-231538ea042d.jpg)


Enlighten view:

![Enlighten](https://user-images.githubusercontent.com/17064023/92745103-af9ef000-f39f-11ea-807f-f79794d4f9b6.jpg)


Custom Rules

![Custom Rules](https://user-images.githubusercontent.com/17064023/92745995-787d0e80-f3a0-11ea-999a-aadc9b97e311.jpeg)


## Known issues
None

## Limitations and potential enhancements
As this is customer specific rules, artifacts; based on input Transaction XML file should follow predefined/standards structure as agreed with customer. Based on that all the artifacts & rules will be fired.

## Release Notes
#### Versions
0.0.1 - Initial version