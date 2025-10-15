How Exactly do all of these Parts tie together for one workflow ? 

***
# Wiki Page Links 


[Main Wiki](https://github.com/Cameron-Paton-RSE/SampleLibrary/wiki/Sample-Library-Wiki) :book:

[Project Background](https://github.com/Cameron-Paton-RSE/SampleLibrary/wiki/Project-Background
) :memo:


[Documentation Page](https://github.com/Cameron-Paton-RSE/SampleLibrary/wiki/Documentation-Page) :scroll:


[Usage](https://github.com/Cameron-Paton-RSE/SampleLibrary/wiki/Usage)  :factory:

[Home Page](https://github.com/Cameron-Paton-RSE/SampleLibrary/wiki/Usage) :house_with_garden:




***

## Internal Navigation

[Add or Edit Function ](#EditAdd_Section) :heavy_plus_sign:


[Adding Documentation ](#DocU_Section) :notebook_with_decorative_cover:

[Update Online Repo from Inside TIA](#Update1_Section) :recycle:

[Update Online Repo from GitHub Desktop](#Update2_Section) :recycle:

[How to Recover on Separate Device ](#Recover_Section) :computer:

***



# What if We Wanted to Edit or Add a New Function 



<a name="EditAdd_Section"></a>


1. Imagine we have Some Example Function that we want to add to Repo. 


<img width="701" height="298" alt="image" src="https://github.com/user-attachments/assets/011f73ac-defb-4e05-8a56-e5ba33753b91" />



2. Drag and Drop this newly Created Function from TIA Portal Program Blocks straight into Repo ( from Workspace ) 


<img width="724" height="358" alt="image" src="https://github.com/user-attachments/assets/78209e06-2f56-4249-80ec-abae7669fcba" />



3. Now Checking VCI it should show that there are non-identical elements between current project and repository. 


<img width="120" height="244" alt="image" src="https://github.com/user-attachments/assets/031839e2-d439-45e1-a866-931e789d2c5c" />



4. Need to Set Newly created or updated features to "Export" so that directory gets updated upon synchronization. 

<img width="477" height="372" alt="image" src="https://github.com/user-attachments/assets/7619f87d-e635-44ea-b0ce-28d235eddb92" />


5. Hit Synchronize Button in the Project Side of the Workspace. 

<img width="707" height="99" alt="image" src="https://github.com/user-attachments/assets/20d6bbae-51b6-417f-8cfd-63e9d2bad47f" />


<img width="115" height="283" alt="image" src="https://github.com/user-attachments/assets/8859605c-6365-4744-ad5f-803a774b413a" />



***



# Adding Documentation to Functions


<a name="DocU_Section"></a>


Adding Documentation to functions can be done with relative ease. 


1. Say you have some function 


<img width="851" height="361" alt="image" src="https://github.com/user-attachments/assets/a7304bbe-a386-4a12-a5aa-c359f3e206b7" />



2. Right Click Function and Print as PDF. 


<img width="434" height="528" alt="image" src="https://github.com/user-attachments/assets/ea7e859f-3590-4b02-a925-a516ecd0ce7f" />



<img width="534" height="312" alt="image" src="https://github.com/user-attachments/assets/b6583f5f-b453-49ff-b835-a248424fc5b7" />




3. When Prompted to Save PDF , Navigate to Git_Repository (local) and store in User Documentation Folder under relevent section. 


<img width="1041" height="362" alt="image" src="https://github.com/user-attachments/assets/300fff97-aab7-426a-ad68-d4b7d31af935" />


4. *IMPORTANT when saving the PDF's for the relevent functions , the names should match fully. 

<img width="397" height="265" alt="image" src="https://github.com/user-attachments/assets/1211f8da-768f-4882-98a8-af9fc5a7579e" />

here Function is Called **SAMPLE_FUNCTION[FC1] 

<img width="750" height="188" alt="image" src="https://github.com/user-attachments/assets/9ca110b9-4c23-4e2a-9c85-a40e17b68b88" />

PDF saved as SAMPLE_FUNCTION.pdf under "Functions" section of UserDocumentation Folder. 

> [!IMPORTANT]  
> if PDF name and Function name don't match , then calling Documentation will not Run. 


5. Now Should be able to Test if Documentation and Function are properly linked but hitting "Shift+F1" on the selected function.



<img width="505" height="989" alt="image" src="https://github.com/user-attachments/assets/9976842a-e6aa-4083-ada7-bd90b98622c3" />

------




# How to Update GitHub from TIA Portal.  

<a name="Update1_Section"></a>

One method for updating online repo is using VCI add-in bult in Git Commands. 



1. To add items from Local Repo to also being on GitHub page, navigate to VCI Workspace and hit add. 


<img width="351" height="335" alt="image" src="https://github.com/user-attachments/assets/53ef0542-2c17-4dfc-8ea7-55b52ba52168" />



2. Right Click and Commit. 


<img width="326" height="276" alt="image" src="https://github.com/user-attachments/assets/ca90dba0-e9c5-4931-ba98-b7a679b6191f" />


3. Type any Commit Comments Here. 


<img width="426" height="281" alt="image" src="https://github.com/user-attachments/assets/cc425d93-90d3-4961-bfe4-c51cc9830666" />


4. Can Now Push to GitHub ( Final Action that actually performs update ) 

<img width="426" height="659" alt="image" src="https://github.com/user-attachments/assets/75bef944-4544-4422-a5a9-764cd54ff719" />


5. Also options for Commit/Push on Synchronize. 

<img width="1193" height="760" alt="image" src="https://github.com/user-attachments/assets/adb4dcd1-f445-4f41-b454-207ba2e9422d" />





------


# How to Update GitHub from GitHub Desktop.  

<a name="Update2_Section"></a>


Alternative and much more visual option is to use the GitHub Desktop app. 



1. Create or update any functions and Drag / Drop into Relevent Section in VCI Workspace. 

2. Open GitHub Desktop app and Observe changes and History. 


<img width="1014" height="632" alt="image" src="https://github.com/user-attachments/assets/520a9d8c-995d-47f5-919f-c5765c5ab426" />


3. In Changes Section , Can find Newly changed or added files in the Local Repo. Here you can commit and add comments and push all from the one screen. 


<img width="904" height="619" alt="image" src="https://github.com/user-attachments/assets/a51c2485-dd6b-47f2-8eb1-016cfe1793fd" />

> [!TIP]  
>This Method is Probs Better 

4. Now Comparing local TIA portal VCI interface and online repository , the two should match. 

<img width="1878" height="908" alt="image" src="https://github.com/user-attachments/assets/2ecd6278-92b4-46d6-9e68-646a83aacb1a" />

------


# Recovering From Another Device

<a name="Recover_Section"></a>

> [!IMPORTANT]  
> New Device Needs to Have Local Repo and VCI Set up in the same way as the Host Device , Preferrable also using consistent names for Folders and Repository's. 


Say we have some function created on one machine and uploaded to the online Repo. 

<img width="234" height="418" alt="image" src="https://github.com/user-attachments/assets/a19c84e9-3d1e-4e92-87c7-e05ac1f91f12" />

also has associated documentation added. 



<img width="598" height="359" alt="image" src="https://github.com/user-attachments/assets/7df2b3f9-bcef-42d6-812a-459c35d3ab6d" />

Online Repo Should contain this new function 


<img width="422" height="779" alt="image" src="https://github.com/user-attachments/assets/20fe4a61-c044-4c87-a433-a2ccbe37ea8a" />



-------




1. Assume New User has access to GitHub Online Repo through Organization. 

2. Double Check that New User has relevent software Set up and Downloaded. Create a new Blank project and ensure VCI set up. 

<img width="1159" height="774" alt="image" src="https://github.com/user-attachments/assets/46eec93e-df74-4171-91d5-243ef78b65a6" />


3. Link Local Repo and Online Repo in the same was as before ( From Command Window ) 

4. From GitHub online , Hit Download on Relevent Section ( Here its PLC1 and UserDocumentation) 

5. Drag and Drop these Downloads into the Git_Repository Folder (local) 

6. Now in TIA Portal should be able to See that these contents now display in VCI area.

7. Can Navigate through Folders and drag and Drop whatever functions are needed. 

<img width="1482" height="820" alt="image" src="https://github.com/user-attachments/assets/518ed6c5-56f4-4a59-b674-8d3effb44c5e" />

8. As the Functions are still linked to UserDocumentation Folder , Shift +F1 should still work for opening PDF's
