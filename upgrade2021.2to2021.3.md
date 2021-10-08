# Change log 2020.3:
* It is possible now to create services that are the same for multiple dates
* Improve Training: delete self participation (meldung zurückziehen) on mobile view; 
* User overview: possible to sort, filter, export and show qualifications
* Not Available / Holidays implemented
* Hide names when weekly mail is send via mailing list because of privacy reasons
* When creating a training, no mail is sending now by default 
* Advanced statistics
* Bug remove:
  * create and delete Qualifications do not bring 404 anymore
  * Qualification default positions count shows always 1
  * ics file on approve mail contains wrong time
  * problems when remove a user of a client
  * hide list item marker
  * user can revert candidate

# Upgrade Guide 2020.1 to 2020.2
If you come from a version before 2021.2 please upgrade sequentially

1. Stop web server or set laravel to maintance `php artisan down` to prevent changes of users
2. Make a Backup of your Database!
3. Get new Codebase:
`git fetch`
`git checkout tags/2021.3`
5. Update dependencies: `php composer.phar install && php composer.phar dump-autoload -o`
6. Update database: `php artisan migrate`
7. Update env. Variable: add impressum.phone="12345678"
8. Restart queue worker `php artisan queue:restart`
9. Start web server or reactivate laravel `php artisan up`