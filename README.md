# Active-Directory---Configure-Account-Lockout-Policy

## Description
This project is the task of How to configure Account lockout policy in Active Directory using Group Policy.

## Environments and Technologies Used
- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop Connection
- Active Directory Users and Computers
- Group Policy Management Console
- Command Prompt

## Operating Systems Used
- Windows Server 2022
- Windows 10

## Walkthrough
Log in to a Machine with Group Policy Management Console and in the start menu type “gpmc.msc”
<img width="777" height="719" alt="1" src="https://github.com/user-attachments/assets/95c4d00e-9e77-44be-97ff-dc7760b85721" />
<br/>
<br/>
<br/>

In the Group Policy Objects section right click to edit the “Domain Policy”
<img width="758" height="611" alt="2" src="https://github.com/user-attachments/assets/1b02b743-5e02-4d0f-982c-76aadbf7dd6e" />
<br/>
<br/>
<br/>

In the Group Policy Editor move through the menu with the following: Computer Configuration > Policies > Windows Settings > Security Settings > Account Policies > Account Lockout Policy.
<img width="781" height="561" alt="3" src="https://github.com/user-attachments/assets/475a8fe8-b442-44a4-9f3f-8c625784756c" />
<br/>
<br/>
<br/>

Changed the Account Policy Settings and clicked “Apply”
<img width="929" height="505" alt="4" src="https://github.com/user-attachments/assets/0071d322-49e2-4d46-b8d8-2915f031db2b" />
<br/>
<br/>
<br/>

In Command Prompt type “gpudate /force” to force an update on the group policy,alternatively you can wait for update automatically
<br/>
<img width="525" height="336" alt="5" src="https://github.com/user-attachments/assets/74def49e-44d5-4a57-9149-2955fba42e78" />
<br/>
<br/>
<br/>
