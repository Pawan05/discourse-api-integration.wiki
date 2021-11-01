# This doc provides the info on discourse hosting with customized forum with user defined hosting platform

### Client Hosting and signing information

* Initial step is to purchase a paid or free trail version of discourse through https://www.communiteq.com/discoursehosting/pricing/
* Once the subscription is completed. Logging using the credentials provided and provide the below details during initial login

``
Forum name : uneptest

hostname : unepdevtest.discoursehosting.net 

admin username: invoicesakvo

password : ask admin for password
``

* later login to **hostname (unepdevtest.discoursehosting.net)** created above and start signing-up to it individually. An activation mail will be sent to your email id provided during sign up and the account can be activated through it via link provided.


### Discourse API interaction with sample project

This project contains code which is used to interact with discourse api [here](https://github.com/Pawan05/discourse-api-integration/blob/master/src/discourse_api_integration/core.clj)

More info on discourse-api can be found [here](https://github.com/discourse/discourse_api)

### Important links

* [Existing example to integrate discourse to app](https://meta.discourse.org/t/vk-com-login-vkontakte/12987)

* [SSO integrating procedures can be referred here](https://meta.discourse.org/t/discourseconnect-official-single-sign-on-for-discourse-sso/13045)

* [Basic installation docker guide can be found](https://github.com/discourse/discourse/blob/main/docs/INSTALL-cloud.md)

* [Advanced installation docker guide can be found](https://github.com/discourse/discourse_docker)

### We can also setup discourse locally for testing purpose using below details
* macOS development guide : https://meta.discourse.org/t/beginners-guide-to-install-discourse-on-macos-for-development/15772
* Ubuntu development guide : https://meta.discourse.org/t/beginners-guide-to-install-discourse-on-ubuntu-for-development/14727
* Windows 10 development guide : https://meta.discourse.org/t/beginners-guide-to-install-discourse-on-windows-10-for-development/75149