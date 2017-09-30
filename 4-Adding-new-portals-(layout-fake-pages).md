   >**Note**: To do this tutorial a  release version 2016.2 of Kali operating system was used (available on: [Kali](https://www.kali.org/downloads/)).
***

### Create new captive portal template

To create a new portal you have to perform the following steps:

* Access the **pages** directory at script location.

<img width="600px" height="400px" src="https://i.imgur.com/o6a4aBc.png"> 

* Create a directory with the name of the new portal (**new_template**, in this case).

<img width="600px" height="400px" src="https://i.imgur.com/f0vGZUb.png"> 

* Copy the **login.php** file from other templates and customize it.

<img src="https://i.imgur.com/L04KLHG.png"> 

* Create a **index.html** file with the content presented below.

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

* As in the other portals, create your new portal.

This function will copy all the files to a temporary directory during script execution.

<img src="https://i.imgur.com/FNShCD6.png"> 

* In function **menu_webinterfaces** makes the following changes:

1. Put the option for the new template in the menu.
2. Define the new option in **case** option, e.g.:
   3) **new_template;break;;**

<img src="https://i.imgur.com/WZ3W0wS.png"> 

***

### Launch the script and test it
<img src="[img]https://i.imgur.com/5ZQ9n4T.png[/img]"> 
<img width="300px" height="600px" src="https://i.imgur.com/wG6AdIt.png"> 
<img src="https://i.imgur.com/Vu3tin4.png"> 



