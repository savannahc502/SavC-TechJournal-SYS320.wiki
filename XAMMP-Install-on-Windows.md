# XAMPP Setup on Windows (Pre-Lab)

This guide walks you through setting up a basic web environment using XAMPP on a Windows virtual machine.

## Install XAMPP

Download XAMPP from the official site: https://www.apachefriends.org

### Installation Notes:
- Accept the UAC warning.
- Select only the following components:
  - Apache
  - MySQL
  - PHP
  - phpMyAdmin
- Click through the installation steps and allow access if prompted.

## Start XAMPP Control Panel

Launch the XAMPP Control Panel from your Start menu or desktop shortcut.

## Start Apache and MySQL

Click **Start** next to both Apache and MySQL.

If prompted, allow both services through the firewall for **Private** and **Public** networks.

## Test Apache

Open your browser and go to: `http://localhost`

You should see the default XAMPP welcome page.

## Navigate to Web Root

Go to: `C:\xampp\htdocs`
* This is the default directory for web files.

## Clean the Directory

Delete all existing files inside `htdocs` to start fresh.

## Create The Homepage

Create a new file called `index.html` in `htdocs`.

> [!TIP]  
> Enable **File name extensions** in File Explorer to avoid saving as `.txt`.

## Add HTML Content

Add your desired HTML content to `index.html`.

## Create Additional Pages

Add `page1.html`, `page2.html`, and `page3.html` in the same folder.  
* Each page should include a link back to `index.html`.


## Test the IP Address

Note the IPv4 address.
- Access your site from a browser using your IP address.  
- Make sure to visit every page at least once:
  - `index.html`
  - `page1.html`
  - `page2.html`
  - `page3.html`

