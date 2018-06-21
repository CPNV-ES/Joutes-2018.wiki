[Security Assertion Markup Language](https://github.com/jch/saml) (SAML) is a standard for logging users into applications based on their sessions in another context. This single sign-on (SSO) login standard has significant advantages over logging in using a username/password: 

- No need to type in credentials
- No need to remember and renew passwords
- No weak passwords

Most organizations already know the identity of users because they are logged in to their Active Directory domain or intranet. It makes sense to use this information to log users in to other applications, such as web-based applications, and one of the more elegant ways of doing this is by using SAML.
SAML is very powerful and flexible, but the specification can be quite a handful. OneLogin’s open-source SAML toolkits can help you integrate SAML in hours, instead of months. We’ve come up with a simple setup that will work for most applications.


## Required

- Laravel 5.5
- Système d'authentification (php artisan make:auth & php artisan migrate)


## Configuration

Inside the configuration file **sam2_settings.php** the following parameters are to be adapted according to the requirements of the application

- routesPrefix
- routesMiddleware
- logoutRoute
- loginRoute
- errorRoute

## IDP - Serveur ( P. Hurni )

The saml IDP server must authorize your site, so send the following login text to the SAML server administrator:

```
$metadata['http://laravel_url/routesPrefix/metadata'] = array(
    'AssertionConsumerService' => 'http://laravel_url/routesPrefix/acs',
    'SingleLogoutService' => 'http://laravel_url/routesPrefix/sls',
    'NameIDFormat' => 'urn:oasis:names:tc:SAML:2.0:nameid-format:persistent',
    'simplesaml.nameidattribute' => 'uid' 
);
```

## Resources

- [Laravel 5 - Saml2 (Origin Github)](https://github.com/aacotroneo/laravel-saml2)
- [Laravel 5 - Saml2 (CPNV-ES Github)](https://github.com/CPNV-ES/laravel-saml2)
