<img width="296" height="230" alt="image" src="https://github.com/user-attachments/assets/935bb7a0-fdf8-4eff-bdc4-f267e25c062f" />

***

List all apache logs of XAMPP
<img width="1007" height="745" alt="image" src="https://github.com/user-attachments/assets/53705719-d832-4ad3-893d-6c0aae74953f" />

***

List only last 5 apache logs of XAMPP:
<img width="1018" height="322" alt="image" src="https://github.com/user-attachments/assets/80a15895-296d-4974-8aba-2be09943f7b2" />

***

Display only logs that contain 404 (Not Found) or 400 (Bad Request)
<img width="1022" height="575" alt="image" src="https://github.com/user-attachments/assets/78ed8a8c-5df2-4da5-9c6d-e898479be7a9" />

***

Display only logs that does NOT contain 200 (OK)
<img width="1012" height="763" alt="image" src="https://github.com/user-attachments/assets/395617ce-0617-4935-85a7-f9b0cf7ab995" />

***

From every file with .log extension in the directory, only get logs that contain the word 'error'
<img width="824" height="304" alt="image" src="https://github.com/user-attachments/assets/eb84bad6-f85c-4f09-b24d-43c170d6c9ed" />

***

Display only IP addresses for 404 (Not Found) records
<img width="694" height="638" alt="image" src="https://github.com/user-attachments/assets/c1622e67-eb3f-4ad5-9626-e6a7b76fe367" />

***

Count $ips from Number 8

<img width="542" height="450" alt="image" src="https://github.com/user-attachments/assets/ffece831-0d9a-4cc0-b216-69d291bc070d" />

***

1. Write a function in a file called Apache-Logs.ps1 that will take 3 inputs:
   1. The page visited or referred from (index.html, page1.html, ...)
   2. HTTP code returned
   3. Name of the web browser

Gives 1 output:
IP addresses that have visited the given page or referred from, with the given web browser, and got the given HTTP response

Use dot notation to call your function from a file called main.ps1 (Count the IP addresses as you did in Deliverable 8)

