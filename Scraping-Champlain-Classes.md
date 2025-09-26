# Scraping Web Page Tables with PowerShell

This repository contains my PowerShell-based solution for the "Scraping Champlain Classes" assignment. The goal was to extract and manipulate course data from a local HTML file using custom scripts. Key tasks included:
* Parsing HTML tables into structured PowerShell objects
* Translating non-standard day formats into arrays
* Running queries to filter, sort, and group course data based on instructor, location, and subject codes

## Scrape a Table and Save to Custom Object 

First step was to write a PowerShell function that scrapes the table from the web page and saves the content to a custom object. Then, it needs to call the function from another script file (using dot notation) and print the returned table to make sure it is working.

<img width="810" height="678" alt="image" src="https://github.com/user-attachments/assets/5d1db2ad-c9b3-4c47-8043-8f024df25868" />

## Improving with Wildcards

Now, we can improve on the code. Days property does not seem very standard. We can turn it to an array by a translator function. We can write a translator function where the first function is. 
* Takes the table returned from the first function
* Replaces Days property with an actual array of days
* Returns the renewed table

<img width="1006" height="625" alt="image" src="https://github.com/user-attachments/assets/f36fa1bf-91ea-4812-bd2f-632a2e255e1f" />

## Query Practicing 