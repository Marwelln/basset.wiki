You use Basset by creating collections. This collections contains your assets you want to use. The recommended way to create collections is by adding them to your package configuration file. [See installation page](Installation#configuration-file) on how to publish the configuration file.

## Configuration file

Open up `config/basset.php` (`app/config/packages/marwelln/basset/config.php` in Laravel 4) and look for the `collections` array. This is where you store your collections with a `key => closure`. 

Say you want to add your `styles.css` and it located in `public/assets/css/styles.css`, then you use this collection:

    'app' => function($collection) {
        $collection->add('assets/css/styles.css');
    }

You can then display it in your Blade file by using `@stylesheets('app')` inside your `<head>` tags.

    <head>
        @stylesheets('app')
    </head>

## Ready for production

When you are ready for production you must create production ready files. You do that with artisan.

Laravel 5:

    php artisan basset --production

Laravel 4:

    php artisan basset:build --production

Production assets will be merged to one single file (per type). See [this wiki page](How-does-Basset-work) for more information.