
All the routes we created are in the `app/routes` folder.

We use laravel resources, this is very helpful you can follow [this link](https://laravel.com/docs/5.3/controllers#resource-controllers) for more details about it.

We also use 2 different types of middleware, you can have more details on them [here](https://github.com/CPNV-ES/Joutes/wiki/Middlewares).

Finally, we use prefixes and namespace because we've separated our controller into two folders. The first is the `app/Http/Controllers` folder which has only the controller with no critical stuff. We don't need to be connected to the website to do all that we can find in theses controllers. The second is the `app/Http/Controllers/Admin` folder, it contains all the critical controllers. We have to be connected as an administrator to do all that we can find in it.
