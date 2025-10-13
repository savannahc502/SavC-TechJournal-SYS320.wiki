# Scheduled Email Reports Lab
This lab demonstrates how to automate email alerts using PowerShell scripts, configuration management, and scheduling. It is divided into four main parts: Configuration Management, Email Setup, Scheduler, and Integration.

***

# A. Configuration Management

## Files
* [configuration.txt](https://github.com/savannahc502/SavC-TechJournal-SYS320/blob/main/week07/configuration.txt): Stores two key settings:
  * Number of days to evaluate logs
  * Daily execution time (e.g., 1:12 PM)
* [Configuration.ps1](https://github.com/savannahc502/SavC-TechJournal-SYS320/blob/main/week07/Configuration.ps1): PowerShell script with a menu-driven interface.

## Script Features
* Menu Options:
  * Show Configuration: Displays current settings as a pscustomobject
  * Change Configuration: Prompts user for new values and updates the file
  * Exit: Closes the menu

## Input Validation
* Days must be digits only
* Time must follow H:MM AM/PM format
* Menu accepts only options 1, 2, or 3

## Functions
* readConfiguration
* changeConfiguration
* configurationMenu

<img width="893" height="494" alt="image" src="https://github.com/user-attachments/assets/918ce6c2-068a-4651-9119-2d404f5045ca" />

***

# B. PowerShell Email

## Setup
* Generate an app password via Google App Passwords
* Save the password securely > saved to a text file and read into the script 

## Script
* [Email.ps1](https://github.com/savannahc502/SavC-TechJournal-SYS320/blob/main/week07/Email.ps1): Contains the function SendAlertEmail($Body)
* Uses personal Champlain email for $From and $To
* Uses app password for $Password

<img width="533" height="209" alt="image" src="https://github.com/user-attachments/assets/fb2595ba-fc90-49b1-a0e3-6abd4e97d014" />

Image sent upon starting the script

***

# C. Scheduler

## Script
* [Scheduler.ps1](https://github.com/savannahc502/SavC-TechJournal-SYS320/blob/main/week07/Scheduler.ps1): Contains logic to schedule the email script based on configuration.txt

***

# D. Putting It All Together

## Script
* [main.ps1](https://github.com/savannahc502/SavC-TechJournal-SYS320/blob/main/week07/main.ps1): Combines all components using dot sourcing

> [!NOTE] 
> Because the menu in Configuration.ps1 does not stop unless it receives input from a user, I included a switch in main.ps1 so that when Task Scheduler runs the Configuration.ps1 file, it skips the user menu but still sends the desired emails. 

## Behavior
* Sends one email immediately upon execution
* Sends another at the scheduled time



<img width="551" height="287" alt="image" src="https://github.com/user-attachments/assets/8087cb7b-54fd-43b9-bc59-2a02c58881fe" />


<img width="211" height="111" alt="image" src="https://github.com/user-attachments/assets/cbb72199-505e-46b2-bd88-8f8e77a327b8" />
