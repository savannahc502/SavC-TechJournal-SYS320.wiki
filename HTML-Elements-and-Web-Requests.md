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

# Get the link count from a web page

<img width="722" height="338" alt="image" src="https://github.com/user-attachments/assets/18258e27-2aa4-40d4-8032-d2b54e35dbee" />
