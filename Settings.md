The following settings can be set in the `wp-config.php` file:

## Settings
### Company name

* Constant: `ROKKA_COMPANY_NAME`
* Example: `define( 'ROKKA_COMPANY_NAME', 'my-company' );`

### API Key

* Constant: `ROKKA_API_KEY`
* Example: `define( 'ROKKA_API_KEY', 'MY1SECRET2API3KEY4' );`

### Stack prefix

* Constant: `ROKKA_STACK_PREFIX`
* Example: `define( 'ROKKA_STACK_PREFIX', 'wp-' );`

## Base configuration

The following settings should only be changed if you have a special setup of rokka.

### Rokka base domain

* Constant: `ROKKA_DOMAIN` (default: `rokka.io`)
* Example: `define( 'ROKKA_DOMAIN', 'my-domain.io' );`

### Rokka scheme

* Constant: `ROKKA_SCHEME` (default: `https`)
* Example: `define( 'ROKKA_SCHEME', 'http' );`