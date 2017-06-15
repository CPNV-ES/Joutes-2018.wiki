# Migrations

To create our database, we use laravels migrations. All of the migration files can be found in the `database/migrations` folder.

- to generate the tables run : `$ php artisan migrate`
- to rollback run : `$ php artisan migrate:rollback`


# Seeds
All of our seed are done using laravels seeding system. You can find all of our seeds in `database/seeds`. Our database structure beeing quite complex, we've judged it simpler to use sql files as seeds, you can find all of the sql files in `database/sqlFiles`.

_We use laravel seeds with custom SQL files to populate the DB. All the seeds are in the database/seeds folder. The DatabaseSeeder.php file define all the seeders file he have to execute when we run the command : `php artisan db:seed`._

For each of our sql files, we have a Seeder file. The first one `BadmintonTournamentSeeder.php` will create a complete tournament (contenders, games, etc..). We then have `FootTournamentSeeder.php`, which is a skeleton for a football tournament. You need to execute one of the `FakeResultUntil....php` to have data in the tournament, theses files will set games until a certain time with scores.

To run a specific seeder file you can run : `$ php artisan db:seed --class=name_of_file` e.g : `$ php artisan db:seed --class=FakeResultUntil1440Seeder.php`

# Important

To run the SQL files with laravels seeder, we need to run an instance of mysql. Several of our seeders use `procedures` that only work with a MySQL client. For this to work **you need mysql to work on your terminal**.

The SQL files use the name `jouts` for the database. You can either name your database `joutes`or edit the name in all of the SQL files.