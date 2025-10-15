# Welcome to the SampleLibrary wiki



![Doc project ](https://assets.new.siemens.com/siemens/assets/api/uuid:21c08297-4973-4777-9af7-6c7d557d88b2/width:3840/quality:high/TIA-Portal-V19.png "Doc Project image ")



***
## Navigation Links 



[Back to Home](https://github.com/Cameron-Paton-RSE/SampleLibrary/wiki/Home)

[Documentation Page](https://github.com/Cameron-Paton-RSE/SampleLibrary/wiki/Documentation-Page)

[Project Background](https://github.com/Cameron-Paton-RSE/SampleLibrary/wiki/Project-Background)




----

## Internal Navigation

[Git - Version Control ](#git_Section) 

[Workflow Diagram ](#Workflow_Section)

[Version Control Interface  ](#VCI_Section)

[GitHub Setup  ](#GitHub_Section)



***



# Git Repo

Git Used for Local Repo Management and Version Control 

<a name="git_Section"></a>

Git is a free software for Local Version Control and Management, this Git Repo is llinked with the online Github Repo where they push and pull so that they are both synchronized. 




[Git Download Page](https://git-scm.com/downloads
 "Git")


1. Download Git and Install to Program Files 

<img width="632" height="233" alt="image" src="https://github.com/user-attachments/assets/d1f5a149-015e-4fb9-8dd6-b61ce02ea003" />

2. Need to Add Git to Path 


<img width="531" height="134" alt="image" src="https://github.com/user-attachments/assets/19f50975-3826-4e68-8a70-804d4b8f402e" />

This ensures proper communication. 



<img width="671" height="1078" alt="image" src="https://github.com/user-attachments/assets/137c15d7-019b-4208-b2f0-9a4f81ee4fed" />


***


# GitHub Setup

Online Repo Needs to Be Set up and Linked with the Local Git Controlled Repo. 

This can be done from the command line. 
 

<a name="GitHub_Section"></a>




1. Create New GitHub Repository 


<img width="682" height="235" alt="image" src="https://github.com/user-attachments/assets/21c5b5c6-786b-4443-8c10-ad9838928860" />





2. Open Command Window . Create New Local Based Repository for File Sharing between TIA Portal. 


```bash
C:\Users\Current_User>    git init c:\Git_Repository

```
<img width="799" height="85" alt="image" src="https://github.com/user-attachments/assets/d9df7caa-b71a-4b37-9951-fff575918ed6" />


3. Configure GitHub Username and Email of Git instance ( Should be same as GitHub login Details) 

```bash

C:\Users\Current_User>    git config --global user.name  *UserName* 

C:\Users\Current_User>    git config --global user.email  *UserEmail@test.com* 

```



4. Change the current Working Directory to the Git_Repository 

```bash

C:\Users\Current_User>    cd c:\Git_Repository


```

<img width="605" height="83" alt="image" src="https://github.com/user-attachments/assets/db76e6ca-05a4-42b4-8191-4b58d5f635a1" />



5. Link Newly created Git_Repository with the actual web address of the Cloud GitHub Repository created earlier. 

```bash


C:\Git_Repository >    git remote add origin https://github.com/REPO PATH**


```


***



# TIA Portal VCI

Version Control Add-In for TIA Portal 
 

<a name="VCI_Section"></a>

Version Control interface add-in was needed for TIA Portal so that the application can communicate back and fourth with the Local Repo. 

[TIA VCI Connector](https://support.industry.siemens.com/cs/document/109773999/tia-portal-add-ins?lc=en-rs&dti=0
 "VCI")



1. Download VCI from Siemens Website 

<img width="914" height="619" alt="image" src="https://github.com/user-attachments/assets/b1ef4c23-33ef-4b3d-b6f2-f549afe99597" />


2. Extract Add-In and Drag into TIA Portal program Files -> AddIns Folder. 

<img width="822" height="132" alt="image" src="https://github.com/user-attachments/assets/4da7af4f-d5f1-4a77-81e5-fe26392d94b7" />


3. Go to Add-Ins section within TIA Portal application and Activate. 

<img width="393" height="520" alt="image" src="https://github.com/user-attachments/assets/c875c83b-1ccc-44b4-b000-a56e53d0e53e" />



***







# Example Workflow - Full Project 

A Rough Diagram of the proposed full system workflow is shown below : 

<a name="Workflow_Section"></a>


### Sample Library to Test Functionality of GitHub Linked Repo for TIA Portal. 
![Proposed](https://github.com/user-attachments/assets/26980ffc-5887-43e6-9903-02fc6fb96f36)





