Face it... you can't trust the users of your application. With `reagent`, you can at least validate what they are giving you. Note that SQL injection is prevented by `catalyst` and `reagent` is only meant to ensure prevention of XSS and strings of input. Also `htmLawed` is packaged in `drop/3rdparty/htmLawed.php` and is used in `reagent` for the HTML parsing commands. The htmLawed function is available anywhere you use `acid`.  
  
The `reagent` class is defined in `drop/components/reagent.class.php` and it already has a variable defined: `$reagent`.  
  
An example on how to use `reagent` is as follows:
```
<?php
require('drop/acid.php');
$dirty_html = "<a href=\"javascript('Boo');\">Click me</a>";
echo $reagent->purge_html($dirty_html);
echo "<br>";
echo $reagent->clean_html($dirty_html);
echo "<br>";
```
Below are the various methods available.  
  
`reagent::clean_html($dirty_html)`  
Removes dirty HTML and only leaves safe HTML behind. It prevents XSS attempts. 
   
`reagent::purge_html($dirty_html)`  
Removes all HTML and only provides HTML-free output.  
  
`reagent::validate_email($email)`  
Returns `true` if the email provided looks valid.  
  
`reagent::validate_ip($ip)`  
Returns `true` if the IP address provided looks valid (this will match IPv4 and IPv6).  
  
`reagent::validate_length($str, $min, $max)`  
Returns `true` if the the length of `$str` provided is equal to or between `$min` and/or `$max`. It is used for checking the length of a string.  


# Things that already exist!
You may think `reagent` is missing some functionality. It just doesn't include things that already exist, like `is_int()`, `is_numeric()`, and `is_float()`. There are a ton of simple things like this that are already in stock PHP and you should use them.