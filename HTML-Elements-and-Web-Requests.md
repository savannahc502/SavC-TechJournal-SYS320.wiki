# Web Scraping with PowerShell

Using the HTML Code below: 
```
<html>
<header>
<style>
    .div-1 {
        background-color: green;
    }
    .div-2 {
        background-color: red;
    }
    .div-3 {
        background-color: yellow;
    }
</style>
</header>

<body>

<div id="firstdiv" name="firstdiv" class="div-1"> Hi, I am the first Div </div>

<div id="seconddiv" name="seconddiv" class="div-2">
<h2 class="div-3"> Hi, I am the second Div 
   <span class="div-1"> with h2 , span , and br tags </span> </h2>
<br> End of second div
<h2 class="div-3"> To learn more about tags: <br>
           <a href="https://www.w3schools.com/tags/"> HTML Tags. </a></h2>
</div>


</body>
</html>
```

I will practice using PowerShell to scrape the website for various information. 

## Get the link count from a web page

<img width="722" height="338" alt="image" src="https://github.com/user-attachments/assets/18258e27-2aa4-40d4-8032-d2b54e35dbee" />

## Get the links as HTML elements

<img width="697" height="310" alt="image" src="https://github.com/user-attachments/assets/8d3d32a8-ad43-4fcc-9f74-80b927a73be5" />

## Get the links and display only the URL and its text.

<img width="695" height="309" alt="image" src="https://github.com/user-attachments/assets/fad192a2-9c69-4584-9e3d-bbb245a5e25c" />

## Get outer text of every element with the tag h2

<img width="764" height="301" alt="image" src="https://github.com/user-attachments/assets/66b438f3-f7bf-4c35-ad85-167e1d89776a" />

## Print innerText of every div element that has the class as “div-1”

<img width="702" height="293" alt="image" src="https://github.com/user-attachments/assets/5d8cbd4f-8140-4ddb-85b1-7e1804f2bdf5" />

