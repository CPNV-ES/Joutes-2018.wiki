[Security Assertion Markup Language](https://github.com/jch/saml) (SAML) is a standard for logging users into applications based on their sessions in another context. This single sign-on (SSO) login standard has significant advantages over logging in using a username/password: 

- No need to type in credentials
- No need to remember and renew passwords
- No weak passwords

Most organizations already know the identity of users because they are logged in to their Active Directory domain or intranet. It makes sense to use this information to log users in to other applications, such as web-based applications, and one of the more elegant ways of doing this is by using SAML.
SAML is very powerful and flexible, but the specification can be quite a handful. OneLogin’s open-source SAML toolkits can help you integrate SAML in hours, instead of months. We’ve come up with a simple setup that will work for most applications.


## Required

- Laravel 5.5
- Système d'authentification (php artisan make:auth & php artisan migrate)

## Install 

Put into `composer.json`:

```
"minimum-stability": "dev",
"prefer-stable": true
```
then in your project folder run:

`composer require aacotroneo/laravel-saml2:dev-remove_mcrypt `

and after 

`composer update`
