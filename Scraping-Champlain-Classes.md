# Scraping Web Page Tables with PowerShell

This repository contains my PowerShell-based solution for the "Scraping Champlain Classes" assignment. The goal was to extract and manipulate course data from a local HTML file using custom scripts. Key tasks included:
* Parsing HTML tables into structured PowerShell objects
* Translating non-standard day formats into arrays
* Running queries to filter, sort, and group course data based on instructor, location, and subject codes

Code: 
* [main_scraping.ps1](https://github.com/savannahc502/SavC-TechJournal-SYS320/blob/main/week04/main_scraping.ps1)
* [table-scraping.ps1](https://github.com/savannahc502/SavC-TechJournal-SYS320/blob/main/week04/table-scraping.ps1)

# Scrape a Table and Save to Custom Object 

First step was to write a PowerShell function that scrapes the table from the web page and saves the content to a custom object. Then, it needs to call the function from another script file (using dot notation) and print the returned table to make sure it is working.

<img width="810" height="678" alt="image" src="https://github.com/user-attachments/assets/5d1db2ad-c9b3-4c47-8043-8f024df25868" />

## Improving with Wildcards

Now, we can improve on the code. Days property does not seem very standard. We can turn it to an array by a translator function. We can write a translator function where the first function is. 
* Takes the table returned from the first function
* Replaces Days property with an actual array of days
* Returns the renewed table

<img width="1006" height="625" alt="image" src="https://github.com/user-attachments/assets/f36fa1bf-91ea-4812-bd2f-632a2e255e1f" />

# Query Practicing 

## Call Specific Teacher

<img width="675" height="605" alt="image" src="https://github.com/user-attachments/assets/dcfeece2-4b34-4d9a-af88-cc9da25e6a66" />

## List on two properties and sort

<img width="754" height="487" alt="image" src="https://github.com/user-attachments/assets/6d1a5663-b25f-40e3-8405-a684316b38ae" />

## List names using wild cards

<img width="781" height="630" alt="image" src="https://github.com/user-attachments/assets/de6eb3cf-cfa9-4103-9bff-ec2d1475227c" />

# Group and sort by frequency 

<img width="802" height="617" alt="image" src="https://github.com/user-attachments/assets/fc7f162a-f4a0-4fe0-8b01-52df6c0d75fb" />

