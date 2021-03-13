# Changelog 2020.2:
- Mails are send by .env settings. On each Mail a reply to is set with the client "Absender Einstellungen" data
- Edit Qualifications do not create a new one anymore
- Trainingspoints: In userview only relevant Points (where a qualification of user in a trainings exsists in current season) are shown
- When superadmin assign module a Module it changes now at the correct client

# Upgrade Guide 2020.1 to 2020.2
If you come from a version before 2020.1 please upgrade sequentially

1. Stop Webserver oder set laravel to maintance `php artisan down` to prevent changes of users
2. Make a Backup of your Database!
3. Get new Codebase:
`git fetch`
`git checkout tags/2020.2`
5. Update dependencies: `php composer.phar install && php composer.phar dump-autoload -o`
6. _no Database changes_
7. Restart queue worker `php artisan queue:restart`
8. Start webserver or reactivate laravel `php artisan up`