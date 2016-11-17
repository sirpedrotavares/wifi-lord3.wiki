   >**Note**: To do this tutorial a  release version 2016.2 of Kali operating system was used (available on: [Kali](https://www.kali.org/downloads/)).
***

### Create new captive portal template

To create a new portal you have to perform the following steps:

* Access the pages directory at the root of the script

<img width="600px" height="400px" src="https://i.imgsafe.org/dc924469e5.png"> 

* Create a directory with the name of the new portal

<img width="600px" height="400px" src="https://i.imgsafe.org/dc95f35da0.png"> 

* Copy the "login.php" file from other templates and And customize it

<img src="https://i.imgsafe.org/dc98505e9c.png"> 

* Create a index.html file with the content presented below.

`<html><body>`

`(...)`

`<form method="POST" action="login.php">`

   `<input type="text" name="username">`

   `<input type="password" name="password">`

   `<input type="submit">`

`</form>`

`(...)`

`</body></html>`

***

### Script changes (wifi-lord.sh)

* Along with the other portals, create your new portal.

This function will copy all files to a temporary directory during script execution.

<img src="https://i.imgsafe.org/dcbc83a835.png"> 


