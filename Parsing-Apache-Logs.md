This lab in a continuation off of the [Windows Apache Logs Lab](https://github.com/savannahc502/SavC-TechJournal-SYS320/wiki/Windows-Apache-Logs-Lab). 

The previous lab helped me get familiar with Apache logs. A better way of using them is to parse every record into a pscustomobject and add properties word by word.

The goal of this lab is to write a PowerShell function that parses Apache Logs word by word into a pscustomobject, and filters the IP property of the return object for 10.* network.

[Link to Code](https://github.com/savannahc502/SavC-TechJournal-SYS320/blob/main/week04/parsing-apache-logs.ps1)

<img width="993" height="679" alt="image" src="https://github.com/user-attachments/assets/685b9018-e93c-4090-b82b-17f0d6a24335" />

