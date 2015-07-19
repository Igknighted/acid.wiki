`catalyst` is a small database abstraction layer that utilizes MySQLi. The class is stored in `components/catalyst.class.php` and is included in `drop/acid.php`. In `acid.php` `catalyst` is fist setup by doing the following:
```
$db = new mysql(..., ..., ..., ...);
catalyst::setlink($db);
```  
  
This sets up the `catalyst` class so we can use it else where.
  
# I just want to use it!  
  
For our examples the table structure is as follows:
```
CREATE TABLE `example` ( 
`example_id` INT NOT NULL AUTO_INCREMENT , 
`firstname` VARCHAR(225) NOT NULL , 
`lastname` VARCHAR(225) NOT NULL , 
PRIMARY KEY (`example_id`)) ENGINE = InnoDB;
```
We will also create a database model in `drop/database/example.php`:
```
<?php
class example extends catalyst {
	public $table_name = 'example';
	public $primary_key = 'example_id';
}
```
Create new entries
```
<?php
require('drop/acid.php');

$example = new example();
$example->set('firstname', 'Joe');
$example->set('lastname', 'Lawson');
$example->save();
```
Update existing entries
```
<?php
require('drop/acid.php');

$example = new example();

$example->prepare('example_id', 1);
$example->query('select * from example where example_id = {example_id}');

$example->set('lastname', 'Larkin');
$example->save();
```
Delete existing entries
```
<?php
require('drop/acid.php');

$example = new example();

$example->prepare('example_id', 1);
$example->query('select * from example where example_id = {example_id}');

$example->delete();
```
List all the entries
```
<?php
require('drop/acid.php');

$example = new example();

$example->findby('example_id', 1);

do {
	echo $example->get('firstname');
}while($example->next());
```
List only 10 entries
```
<?php
require('drop/acid.php');

$example = new example();

$example->findby('example_id', 1, 10);

do {
	echo $example->get('firstname');
}while($example->next());
```
List entries starting after the 10th, but only display 10 of them.
```
<?php
require('drop/acid.php');

$example = new example();

$example->findby('example_id', 1, 10, 10);

do {
	echo $example->get('firstname');
}while($example->next());
```
Provide a count from the last query.
```
<?php
require('drop/acid.php');

$example = new example();

$example->findby('firstname', 'Joe');

echo $example->count();
```
With the above examples, you should be able to accomplish most tasks.
# More detailed documentation (coming soon)
`catalyst::__construct()`  
`catalyst::setlink($lnk)`  
`catalyst::set($var, $val)`  
`catalyst::get($var)`  
`catalyst::findby($var, $val, $limit = 0, $offset = 0)`  
`catalyst::save()`  
`catalyst::delete()`  
`catalyst::prepare($var, $val = null)`  
`catalyst::query($query, $autonext = true)`  
`catalyst::next()`  
`catalyst::count()`  