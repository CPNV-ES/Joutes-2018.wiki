## Roles

We have 3 different roles for our users

- **No role :** This is all the guest who visit the site, they can access to all public content.

- **Writter :** This role can acces to all public content, but he can modify the time and the score of each game. He can  also end a pool.

- **Administrator :** This role can access and modify all he wants on the site, create and modify sport, court, tournament, event, etc.

## User creation

To created users, we've created two custom php artisan commands. In the project folder, you can run `$ php artisan make:writter username password` or `$ php artisan make:admin username password` to create your user with the role you want.

## Artisan commands

These two custom commands are in the "app/Console/Commands" folder. You can follow [this link](https://laravel.com/docs/5.3/artisan) to have more details about how to create a custom command.