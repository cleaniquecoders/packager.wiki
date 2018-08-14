Go to your packages directory development, for instance:

```
cd /my/packages/
```

## Creating Package Skeleton

Then, create a new package skeleton with:

```
packager skeleton "Cleanique Coders" "Lorem Ipsum" 
```

Navigate to your package directory 

```
cd cleanique-coders/lorem-ipsum
```

And run the following command to install the dependencies.

```
composer update
```

## Hook Your Local Package with Laravel

You can hook your package, develop locally by using `hook` command.

First, you need to create your Laravel application and navigate to the application directory.

Then, you can hook your package to the Laravel by running following command

```
$ cd /path/to/laravel/application
$ packager hook "lorem ipsum" "path/to/local/package"
$ composer require cleanique-coders/lorem-ipsum
```

This command is useful for those packages in still in WIP.

Now you should be able test your package easily locally without push to Git platform like GitHub, etc.