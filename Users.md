## Roles

We have 4 different roles for our users

- **No role :** This is all the guest who visit the site, they can access to all public content.

- **Writer :** This role can acces to all public content, but he can modify the time and the score of each game. He can  also end a pool.

- **Administrator :** This role can access and modify all he wants on the site, create and modify sport, court, tournament, event, etc.

- **Participant :** This role can access to all public content, but he can modify only his own team and he can manage his personal page including his registration

## User creation

To created users, we've created two custom php artisan commands. In the project folder, you can run `$ php artisan make:writer firstname lastname email` or `$ php artisan make:admin firstname lastname email` to create your user with the role you want.

## User promotion

To promote an user created from a SAML2 login, we created two others custom commands : 

`$ php artisan promote:writer email` and `$ php artisan promote:admin email`

## Artisan commands

These four custom commands are in the "app/Console/Commands" folder. You can follow [this link](https://laravel.com/docs/5.3/artisan) to have more details about how to create a custom command.