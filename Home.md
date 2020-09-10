Welcome to the com.castsoftware.uc.mendix.auto wiki!

Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production. The extension is published under GNU LGPL v3 open source license


#  Table of Content
* Introduction
* In what situation should you install this extension?
* CAST AIP versions compatibility
* Supported DBMS servers
* Configuration instructions
* Download, installation and configuration instructions
* Analysis processing
* Checks to be performed upon analysis
* What results can you expect?
* Known issues
* Limitations and potential enhancements
* Release Notes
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

## Operation instructions
## Analysis processing
## Checks to be performed upon analysis
## What results can you expect?
<h2>6.1 Objects</h2>
    <table class="wrapped">
      <tbody>
        <tr>
          <th>Icon</th>
          <th>Description</th>
        </tr>
        <tr>
          <td colspan="1">
            <div class="content-wrapper">
              <ac:image ac:thumbnail="true" ac:width="32">
                <ri:attachment ri:filename="image2015-10-12 17:37:11.png"/>
              </ac:image>
            </div>
          </td>
          <td colspan="1">ColdFusion Component</td>
        </tr>
        <tr>
          <td>
            <div class="content-wrapper">
              <ac:image ac:thumbnail="true" ac:width="32">
                <ri:attachment ri:filename="image2015-10-12 17:45:42.png"/>
              </ac:image>
            </div>
          </td>
          <td>
            <p>ColdFusion Function</p>
          </td>
        </tr>
        <tr>
          <td colspan="1">
            <div class="content-wrapper">
              <ac:image ac:thumbnail="true" ac:width="32">
                <ri:attachment ri:filename="image2015-10-12 17:45:42.png"/>
              </ac:image>
            </div>
          </td>
          <td colspan="1">ColdFusion Query</td>
        </tr>
        <tr>
          <td colspan="1">
            <div class="content-wrapper">
              <ac:image ac:thumbnail="true" ac:width="32">
                <ri:attachment ri:filename="image2015-10-12 17:44:46.png"/>
              </ac:image>
            </div>
          </td>
          <td colspan="1">ColdFusion Template</td>
        </tr>
        <tr>
          <td colspan="1"> </td>
          <td colspan="1">ColdFusion MailSend</td>
        </tr>
        <tr>
          <td colspan="1"> </td>
          <td colspan="1">ColdFusion Invoke</td>
        </tr>
        <tr>
          <td colspan="1"> </td>
          <td colspan="1">ColdFusion File</td>
        </tr>
        <tr>
          <td colspan="1"> </td>
          <td colspan="1">ColdFusion FTP</td>
        </tr>
        <tr>
          <td colspan="1"> </td>
          <td colspan="1">ColdFusion Http</td>
        </tr>
      </tbody>
    </table>
    <p> </p>

![Objects](https://user-images.githubusercontent.com/17064023/92728573-8f1a6a00-f38e-11ea-9635-602a206e048b.jpg)

## Known issues
## Limitations and potential enhancements
As this is customer specific rules, artifacts; based on input Transaction XML file all the artifacts & rules will be fired.

## Release Notes
## Versions
0.0.1 - Initial version