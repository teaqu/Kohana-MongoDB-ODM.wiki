Most of this wiki is taken from Kohana's [ORM](https://github.com/kohana/orm/tree/3.3/master/guide/orm) module as the modules are very similar. Click Pages above for the table of contents.

***
Kohana MongoDB ODM is an Object Document Mapping (ODM) module for [Kohana](http://kohanaframework.org/) with a [MongoDB](https://www.mongodb.org/) database that uses the active record pattern and database introspection to determine a model's document information. ODM is integrated tightly with the [Validation] library.

The ODM allows for manipulation and control of data within a database as though it was a PHP object. ODM allows you to pull data from your database, manipulate the data in any way you like, and then save the result back to the database without the use of BSON queries. By creating relationships between models that follow convention over configuration, much of the repetition of writing queries to create, read, update, and delete information from the database can be reduced or entirely removed.

## Getting started

Before we use ODM, we must download enable the module

1. Download or pull ODM into your modules folder.
2. Enable ODM in your bootstrap.php

```php
Kohana::modules(array(
	...
	'odm' => MODPATH.'odm',
	...
));
```
You can now create your [models](models) and [use ODM](Basic-Usage).