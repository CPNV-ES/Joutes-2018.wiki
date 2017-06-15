# Routes

All the routes we created are on the "app/routes" folder.

We use laravel resource, this is very helpful you can follow [this link](https://laravel.com/docs/5.3/controllers#resource-controllers) to have more details about that.

We also use 2 different middlewares, you can have more details on this [wiki link](https://github.com/CPNV-ES/Joutes/wiki/Middlewares).

Finaly, we use prefixe and namespace because we separated our controller in two folder. The first is the "app/Http/Controllers" folder which have only public controller with no critical stuff. We don't need to be connected on the website to do all that we can find on the controllers. The second is the "app/Http/Controllers/Admin" folder, he contains all critical controllers. We have to be connected as an administrator to do all that we can find on it.
