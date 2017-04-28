`catalyst` is a small database abstraction layer that utilizes MySQLi and provides `CRUD` management. The class is stored in `components/catalyst.class.php` and is included in `drop/acid.php`. In `acid.php` handles setting up `catalyst` so that you don't have to worry about it.
  
This sets up the `catalyst` class so we can use it else where.
  
# Building a Model
  
For our examples, we will be using the the table structure below. This is required to move forward with making a model.
```
CREATE TABLE `example` ( 
`example_id` INT NOT NULL AUTO_INCREMENT , 
`firstname` VARCHAR(225) NOT NULL , 
`lastname` VARCHAR(225) NOT NULL , 
PRIMARY KEY (`example_id`)) ENGINE = InnoDB;
```

Models belong in `drop/database/` and should be named after their tables with underscores `_` to indicate the table name. The minimal requirements for our model is below. We will create the following file with the contents below `drop/database/example.php`:
```
<?php
class example extends catalyst {
	public $table_name = 'example';
	public $primary_key = 'example_id';
}
```
The `$table_name` variable should match the table you intend to interact with when using the `example` class. All tables are required to have primary keys and `$primary_key` should be set to whatever the table's primary key is.  
  
Actions or tasks that are related to this model should be built into a function for consistency like in the following example. This is good for things like `ENUM` fields where you need to turn something into readable text.
```
<?php
class example extends catalyst {
	public $table_name = 'example';
	public $primary_key = 'example_id';

	public function task_name(){
		// do your task here. You can use $this->get(), $this->set(), $this->save(), $this->delete() in the current scope 
		return 'This does nothing yet';
	}
}
```

# Create new entries
Creating a new entry is extremely simple. You simply make an instance of your model class and use the `set(field_name, new_value)` function to set up the new entry. Then you just make a call to `save()` to save it. After it is saved, the variable used to represent the model will have the new primary key as well. So you don't have to do any further work to interact with your new entry.
```
<?php
require('drop/acid.php');

$example = new example();
$example->set('firstname', 'Joe');
$example->set('lastname', 'Smith');
$example->save();
```

# Retrieving entries in a database
We have a few different ways to retrieve database entries with `catalyst`. Below we will go over some examples.  
  
To find all entries with the `example` model, we simply use `findall()`. It will run a query to select all the entries from the table and `example` will automatically be on the first entry. We can display a field with `get(field_name)`. Then we move to the next entry in our results with `next()`. This is the most memory efficient way to use `catalyst`, but the code looks a bit ugly due to having to check if we have any records.
```
<?php
require('drop/acid.php');

$example = new example();
$example->findall();

if($example->count > 0){
	do {
		echo $example->get('firstname');
	}while($example->next());
}
```
We can also do the same thing as above by using the `results()` function which is easier to loop through, however this does slightly increase our memory footprint.
```
<?php
require('drop/acid.php');

$example = new example();
$example->findall();


foreach($example->results() as $person){
	echo $person->get('firstname');
}
```
`findall()` can also be limited to a number of rows. The options for `findall()` are as follows:  
`findall($order_by = null, $limit = 0, $offset = 0)`  
`$order_by` - This is an SQL fragment determining order. Common fragments look like `field_name ASC` or `field_name DESC`. This is not set by default.  
`$limit` - This is the maximum number of rows you want returned. This is good for pagination. 0 indicates to return all rows.  
`$offset` - This determine what row to start at.  
  
List only 10 entries
```
<?php
require('drop/acid.php');

$example = new example();

$example->findall('example_id DESC', 10);

foreach($example->results() as $person){
	echo $person->get('firstname');
}
```
List 5 entries starting after the 10th.
```
<?php
require('drop/acid.php');

$example = new example();

$example->findall('example_id DESC', 5, 10);

foreach($example->results() as $person){
	echo $person->get('firstname');
}
```

More times than not, we want to find specific data. That's where the `findby($field_name, $value)` function comes in. The most basic example of this is to do the following:
```
<?php
require('drop/acid.php');

$example = new example();
$example->findby('firstname', 'Joe');


foreach($example->results() as $person){
	echo $person->get('lastname');
}
```
To find things by matching multiple fields we need to change the `$field_name` and `$value` to corresponding arrays of data.
```
<?php
require('drop/acid.php');

$example = new example();
$example->findby(
		array('firstname', 'lastname'),
		array('Joe', 'Smith'),
	);


foreach($example->results() as $person){
	echo $person->get('lastname');
}
```
Sometimes you will want to further limit data. Right now only comparison operators are fully implemented. Logic operators are coming soon. The logical operators are the same that are used for mysql queries. The default operator is `=`. Common operators are `!=`, `>`, `<`, `>=`, and `>=`. To use an operator, you must be using arrays to provide fields and values.
```
<?php
require('drop/acid.php');

$example = new example();
$example->findby(
		array(
			'firstname',
			'lastname'
		),
		array(
			'Joe',
			array('!=', 'Smith')
		),
	);


foreach($example->results() as $person){
	echo $person->get('lastname');
}
```
`findby()` can also be limited to a number of rows. The options for `findall()` are as follows:  
`findby($field_name, $value, $order_by = null, $limit = 0, $offset = 0)`  
`$order_by` - This is an SQL fragment determining order. Common fragments look like `field_name ASC` or `field_name DESC`. This is not set by default.  
`$limit` - This is the maximum number of rows you want returned. This is good for pagination. 0 indicates to return all rows.  
`$offset` - This determine what row to start at.  


List only 10 entries
```
<?php
require('drop/acid.php');

$example = new example();

$example->findby('example_id DESC', 11);

foreach($example->results() as $person){
	echo $person->get('firstname');
}
```
List 5 entries starting after the 10th.
```
<?php
require('drop/acid.php');

$example = new example();

$example->findby('example_id DESC', 5, 10);

foreach($example->results() as $person){
	echo $person->get('firstname');
}
```

If we're doing a search and we know it is specific data that we're only going to get 1 row from, we will automatically have that record available without a loop. This is only recommended to be done against fields that are unique.
```
<?php
require('drop/acid.php');

$example = new example();
$example->findby('example_id', 1);

if($example->count() == 0){
	die("Failed to find a record.");
}

echo $person->get('lastname');
```

# Update existing entries
Updating entries is fairly simple with the `get($field_name, $new_value)` function, followed by using the `save()` function.
```
<?php
require('drop/acid.php');

$example = new example();
$example->findby(
		array('firstname', 'lastname'),
		array('Joe', 'Smith'),
	);


foreach($example->results() as $person){
	$person->set('lastname', 'Anderson');
	$person->save();
}
```

# Delete existing entries
Deleting entries is fairly simple with the `delete()` function.
```
<?php
require('drop/acid.php');

$example = new example();
$example->findby(
		array('firstname', 'lastname'),
		array('Joe', 'Smith'),
	);


foreach($example->results() as $person){
	$person->delete();
}
```

# Getting a row count
Sometimes we need to know how many matches we have in our database. This is done with the `count()` function.
```
<?php
require('drop/acid.php');

$example = new example();

$example->findby('firstname', 'Joe');

echo $example->count();
```

# Joining tables
`catalyst` can also provide read-only relational data via joins. The fields from a joined table are readable with `get()`, however you can not use `set()` against the joined data. The `save()` function only builds updates for the set table for a model. To make a join, you will need to add the `$join_fragment` variable to your `model` class.
```
<?php
class example extends catalyst {
	public $table_name = 'example';
	public $primary_key = 'example_id';
	public $join_fragment = 'LEFT JOIN other_table_name ON table_name.example_id = other_table_name.example_id';
}
```
This is an SQL fragment that gets written into the raw mysql query before the `WHERE` clause.

# Complex queries
The point of `catalyst` is to not have to write raw SQL queries. However, you can run a raw query as follows for complex tasks that `catalyst` can not handle yet. It handles sanitizing statements with the `prepare(variable_name, value)` function. 

```
<?php
require('drop/acid.php');

$example = new example();

$example->prepare('example_id_variable', 1);
$example->query('select * from example where example_id = {example_id_variable}');

echo $example->get('lastname');

```

# Troubleshooting queries
`catalyst` provides public level access to all of it's variables. The most common task is to see what it is actually doing. You can view the last query ran with the `$last_query` variable like so:
```
echo $example->last_query;
```


# Wrap-up
With the above examples, you should be able to accomplish most tasks. `catalyst` covers what most sites need to do and has been proven to be effective in reducing neccessary code.