Offline connection allow you to modifie and testing your application without use a saml authentication

## How to use

To use your application offline add the follow line into the .env file

OFFLINE = YES

Application creates for you all necessary users and roles in DB. You have no more to do !!!

## Disable Offline connection

To switch your authentication in saml you can modify the .env file changing the line in this way

OFFLINE = NO