# Migrations

We use laravel migrations to create our DB. All migrations files (one per table) are in the database/migrations folder. 

- To create all the tables you have to run this command : `php artisan migrate`

- To rollback all the tables : `php artisan migrate:rollback`

# Seeds

We use laravel seeds with custom SQL files to populate the DB. All the seeds are in the database/seeds folder. The DatabaseSeeder.php file define all the seeders file he have to execute when we run the command : `php artisan db:seed`.

We have BadmintonTournamentSeeder.php which will create a complete tournament with contenders, games, etc. An other tournament generator file is called FootTournamentSeeder.php, this is only a foot tournament structure with some teams and participants. With this seed, you have to run one of the other seeders which begin with "FakeResultUntil...". Theses files are used to create all the games, and the time in the name (e.g 1100 for 11:00), is the time until we have fill the game score. After this time, all the games don't have any score.

To run a specific seeder file you can run this command : `php artisan db:seed --class=name_of_file` e.g : `php artisan db:seed --class=FakeResultUntil1440Seeder.php`

# SQL Files

We only use SQL files for the seeds because it was more simple with our project. So all these files are in the database/sqlFiles folder. All of each is used in the seeder php file (previous point called "Seeds").

# Important

In the seeders php files, to run our an SQL file we run an execution of the mysql prompt. We used this because in some SQL file, there are severals SQL procedures delimited by a DELIMITER tag and this tag works only with MYSQL client. So, **you have to have MSQL on your system PATH**.

And, severals SQL files use the database named "joutes", so you have to create a database named "joutes" or change the reference on all SQL files.
