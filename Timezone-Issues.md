# Default timezone setting

The exception you see when you get this issue looks like:
```
[ErrorException]
Warning: date_default_timezone_get(): It is not safe to rely on the system's timezone
settings. You are *required* to use the date.timezone setting or the
date_default_timezone_set() function. In case you used any of those methods and you are
still getting this warning, you most likely misspelled the timezone identifier. We
selected the timezone 'UTC' for now, but please set date.timezone to select your timezone.
in /Users/pivotal/workspace/php-buildpack/cf_spec/fixtures/symfony_hello_world_with_local_dependencies/vendor/monolog/monolog/src/Monolog/Logger.php line 112
```

## To Fix

Note: recommend you get the brew version of PHP if you are on a mace 

Edit your local php.ini (use ```php --ini``` to help find it) and set a default timezone and make it UTC:
```
date.timezone = UTC
```
