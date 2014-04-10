To create a model for the collection `members` in your database, create the file `application/classes/model/Member.php` with the following syntax:

```php
class Model_Member extends ODM {
	...
}
```

## Overriding the Collection name

If you wish to change the database table that a model uses, just override the `$_table_name` variable like this:
```php
protected $_collection_name = 'strange_collectionname';
```
## Creating the schema

Every model must have a schema. This tells ODM the data type for every field in the document and allows it to enforce those types. This is necessary as [MongoDB is vulnerable to NoSQL injection](https://www.idontplaydarts.com/2010/07/mongodb-is-vulnerable-to-sql-injection-in-php-at-least/). You can disable this validation by settings $_schema to FALSE.

Here is an example:

```php
protected $_schema = array(
	'email'      => 'string',
	'last_login' => 'int',
	'logins'     => 'int',
	'online'     => 'date',
	'password'   => 'string',
	'roles'      => array(
		'_keys' => 'string'
	),
	'slug' => 'string',
);
```

The types are id, string, int, bool and date.

'_keys' can be used to enforce the default type of an array, though you can specify the data type for each element if you want.