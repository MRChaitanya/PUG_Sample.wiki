Welcome to the Tutorial9 wiki!

Index.js

On executing index.js file the login page will be rendered 

![](https://github.com/MRChaitanya/Tutorial9/blob/master/assignment9_screenshots/index.PNG) 

Login.pug

This has the form element which accepts username and password as input parameters.

![](https://github.com/MRChaitanya/Tutorial9/blob/master/assignment9_screenshots/login.pug.PNG) 

The below is the corresponding html file for the login page.
 
![](https://github.com/MRChaitanya/Tutorial9/blob/master/assignment9_screenshots/login_html.PNG)

Display.pug

In the login page, the form action goes to getValues; as we can see in the index.js; the Display.pug will get rendered after posting the values.

 ![](https://github.com/MRChaitanya/Tutorial9/blob/master/assignment9_screenshots/button.pug.PNG)

The below is the corresponding html file for Display.pug.

![](https://github.com/MRChaitanya/Tutorial9/blob/master/assignment9_screenshots/button_html.PNG)
 

Details.pug

In form tag we can see after posting setValues in the index.js the Details page will be rendered.
 
![](https://github.com/MRChaitanya/Tutorial9/blob/master/assignment9_screenshots/Details.pug.PNG)

Since in the index.js the cookie name is set as usercookie; here using this above lines of code we can get the Username and Password values posted in the login.pug file and can display them.


The below are the output screens
 
We can give username and password and login using the above screen.

 ![](https://github.com/MRChaitanya/Tutorial9/blob/master/assignment9_screenshots/loginscreen.PNG)

After logging in there is a small button; on clicking on that button, we can get the cookie details.
 
![](https://github.com/MRChaitanya/Tutorial9/blob/master/assignment9_screenshots/entering.PNG)

![](https://github.com/MRChaitanya/Tutorial9/blob/master/assignment9_screenshots/button.PNG)

On clicking the Get CookieInfo button the below details are displayed which are noting but the username and the password entered in login page. 

 ![](https://github.com/MRChaitanya/Tutorial9/blob/master/assignment9_screenshots/details.PNG)


