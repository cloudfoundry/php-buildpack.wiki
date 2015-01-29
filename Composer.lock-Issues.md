# Unstable dependency (PHP) issue

When using ```composer install``` you see the following

```
Installing dependencies (including require-dev) from lock file
Your requirements could not be resolved to an installable set of packages.

  Problem 1
    - The requested package php could not be found in any version, there may be a typo in the package name.

...  

  Potential causes:
 - A typo in the package name
 - The package is not available in a stable-enough version according to your minimum-stability setting
   see <https://groups.google.com/d/topic/composer-dev/_g3ASeIFlrc/discussion> for more details.
```

## The fix
This bug occurs because you don't have a version of php that satisfies by your composer.json or .lock

Update local php to satisfy your version requirement, or reduce your version requirement so it is satisfied by your local php.


