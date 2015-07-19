Lets get started with `acid`! No, it's not a drug... it's a framework! (Yes... we joke a lot)  
  
`acid` was designed and tested running on HHVM 3. It will work on most modern versions of php or php equivalents.  
  
Once you have a copy of `acid` on your server, we will begin by configuring it. Everything related the `acid` framework lives inside the `drop` directory. Before we use `acid`, we start by moving `drop/config.example.php` to  `drop/config.php` and configure the database variables in it.  
  
Now that we have setup the config file, we can create scripts. Just include `drop/acid.php` and the `acid` framework will do a lot of auto magic for us. For example we will create test.php and the directory structure will look like this:
```
drop/
test.php
```
  
The contents of text.php can simply be this:
```
<?php
echo 'Hello World';
```
  
The default output will be:
```
Header here
Hello World
Footer here.
```
  
  
You will notice the header and footer were magically added. That is a templating feature is handled by `acid`. All template files are sliced HTML files that are handled by `vision`. You can read more about using `vision` in the documentation, but for now you can just edit the header and footer by editing `drop/vision/overall.tpl`.  
  
That is just the basic process of setting up a simple page. Below are the other parts of `acid` that you will need to know.  
  
[[catalyst - database|catalyst]]  
[[reagent - user input sanitization|reagent]]  
[[vision - html templating|vision]]  