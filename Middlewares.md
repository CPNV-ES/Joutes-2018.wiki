We have 2 middlewares, you can find them in the `app/Http/Middleware` folder.

The first one is the **CheckIsAdmin**, it will check if the visitor is authenticated and has the administrator role. If this is true, he can continue, in the other case, we redirect him to the home page.

The second is the **CheckIsWritterOrAdmin**, this is the same middleware as the previous, but it also checks if the visitor has the administrator OR the writer role.

For more details about middleware, follow [this link](https://laravel.com/docs/5.3/middleware).