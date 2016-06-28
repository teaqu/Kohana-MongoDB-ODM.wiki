## Load a new model instance

To create a new `Model_User` instance, you can do one of two things:

```php
$user = Model_User::factory();	
// Or
$user = ODM::factory('User');
// Or
$user = new Model_User();
```
## Inserting

To insert a new record into the database, create a new instance of the model:
```php
$user = Model_User::factory();
```
Then, assign values for each of the properties;
```php
$user->first_name = 'Trent';
$user->last_name = 'Reznor';
$user->city = 'Mercer';
$user->state = 'PA';
// Or
$user
	->set('first_name', 'Trent')
	->set('last_name', 'Reznor')
	->set('city', 'Mercer')
	->set('state', 'PA');
```
Insert the new record into the database by running [ODM::save]:
```php
$user->save();
```
[ODM::save] checks to see if a value is set for _id. If _id is set, then ODM will execute an `update` otherwise it will execute an `insert`. You can also do $user->update() or $user->insert().

Auto_Increment like a MySql
```php
$user->sId('userId');
```

## Finding an object

To find an object, use [ODM::find] method
```php
// Find user with ID 20
$user = Model_User::factory()
	->where('_id', '=', MongoId('4af9f23d8ead0e1d32000000'))
	->find();
```
## Check that ODM loaded a record

Use the [ODM::loaded] method to check that ODM successfully loaded a record.
```php
if ($user->loaded())
{
	// Load was successful
}
else
{
	// Error
}
```
## Updating and Saving

Once an ODM model has been loaded, you can modify a model's properties like this:
```php
$user->first_name = "Trent";
$user->last_name = "Reznor";
```
And if you want to save the changes you just made back to the database, just run a `save()` call like this:
```php
$user->save();
```

## Removing

To delete an object, you can call the [ODM::delete] method on a loaded ODM model.
```php
$user = ODM::factory('User')
	->where('name', '=', 'bob')
	->find();

$user->remove();
```
	
## Mass assignment	

To set multiple values at once, use [ODM::values]
```php	
try
{
	$user = ODM::factory('user')
		->values($this->request->post(), array('username','password'))
		->save();
}
catch (ODM_Validation_Exception $e)
{
	// Handle validation errors ...
}
```	
[!!] Although the second argument is optional, it is *highly recommended* to specify the list of columns you expect to change. Not doing so will leave your code _vulnerable_ in case the attacker adds fields you didn't expect.
