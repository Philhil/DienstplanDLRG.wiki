
# Draft!
***

# Change log 2022.1:
* Upgrade to Laravel 9 (LTS)
* Add a Calendar
* Add Survey module
* bugfix: When edit on training without changing Date, the Date was wrongly changed to now(). This is fixed
* bugfix: Mailing of assigned user is now delaied by 5 minutes. If assigning multiple users to a service in a timespan of 5 minutes, all users has a oferview of staffing in there mail
* bugfix: Holiday issue #106 Service/Training on the last day of holiday where not present in gray when they are not whole day events
* bugfix: Stats shows wrong: Anzahl User mit min. einen Dienst #99
* backup of application itself is removed. The database backup is of course still available.


# Upgrade Guide 2021.3 to 2022.1
If you come from a version before 2021.3 please upgrade sequentially

1. Stop web server or set laravel to maintance `php artisan down` to prevent changes of users
2. Make a Backup of your Database!
3. Get new Codebase:
`git fetch`
`git checkout tags/2022.1`
4. Upgrade to >= PHP 8.0.2
5. Update dependencies: `php composer.phar install && php composer.phar dump-autoload -o`
6. Update database: `php artisan migrate`
7. Update env. Variable: change MAIL_DRIVER=smtp to MAIL_MAILER=smtp
8. Restart queue worker `php artisan queue:restart`
9. Start web server or reactivate laravel `php artisan up`