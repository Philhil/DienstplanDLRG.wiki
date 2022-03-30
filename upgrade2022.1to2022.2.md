
# Draft!
***

# Change log 2022.2:
* 


# Upgrade Guide 2022.1 to 2022.2
If you come from a version before 2022.1 please upgrade sequentially

1. Stop web server or set laravel to maintance `php artisan down` to prevent changes of users
2. Make a Backup of your Database!
3. Get new Codebase:
`git fetch`
`git checkout tags/2022.1`
5. Update dependencies: `php composer.phar install && php composer.phar dump-autoload -o`
6. Update database: `php artisan migrate`
8. Restart queue worker `php artisan queue:restart`
9. Start web server or reactivate laravel `php artisan up`