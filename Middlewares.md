We have 2 middlewares, you can find them in the `app/Http/Middleware` folder.

The first one is the **CheckIsAdmin**, it will check if the visitor is authenticated and has the administrator role. If this is true, he can continue, in the other case, we redirect him to the home page.

The second is the **CheckIsWritterOrAdmin**, this is the same middleware as the previous, but it also checks if the visitor has the administrator OR the writer role.

The third is the **CheckIsParticiapant**, it will check if the visitor is autheticated user role is participant. If so, redirect the visitors to the personal personal page, in the other case, he is redirect to the home page.

The last one is the **CheckIsParticipantorAdmin**, it will check if the visitor is authenticated and has the administrator or Participant role. If this is true, he can continue, in the other case, we redirect him to the home page.

For more details about middleware, follow [this link](https://laravel.com/docs/5.3/middleware).