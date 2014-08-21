If you are working with or want to work with LESS you need to add the `oyejorge/less.php` package to your `composer.json` file.

~~~
composer require oyejorge/less.php:@stable
~~~

You can then use it by adding `->apply('Less')` to your collection (see your published configuration file for more information).

~~~
...
$collection->add('path/to/file.less')->apply('Less');
...
~~~