The default config file is located in `MODPATH/odm/config/database.php`.  You should copy this file to `APPPATH/config/database.php` and make changes there, in keeping with the [cascading filesystem](http://kohanaframework.org/3.0/guide/kohana/files).

Here is an example:
```php
return array
(
	'default' => array(
		'type'       => 'MongoDB',
		'connection' => array(
			'database'   => 'site',
			'username'   => 'username',
			'password'   => 'password'
		),
	),
);
```

## Connections and Instances

Each configuration group is referred to as a database instance. Each instance can be accessed by calling [ODM_Database::instance].  If you don't provide a parameter, the default instance is used.

```php
class Model_User extends ODM
{
    protected $_db_group = 'remote';
}
```