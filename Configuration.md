Available environment variables.

For Docker installation, those variables are to be set in your docker-compose.yaml file.

Otherwise, they are to be set in your .env.local file

## Database

| Name        | Description                                                                              |
|-------------|------------------------------------------------------------------------------------------|
| DB_DRIVER   | Your database driver (`pdo_mysql` if using Mysql or MariaDB, `pdo_pgsql` for Postgresql) |
| DB_USER     | Your database user                                                                       |
| DB_PASSWORD | Your database password                                                                   |
| DB_HOST     | Your database address (ex: 127.0.0.1 or localhost)                                       |
| DB_PORT     | Your database port (5432 by default for Postgresl, 3306 for Mysql and MariaDB)           |
| DB_NAME     | Your database name                                                                       |
| DB_VERSION  | Your database server version (ex: 10.3)                                                  |

## Misc
| Name              | Description                                  | Possible values                                        |
|-------------------|----------------------------------------------|--------------------------------------------------------|
| APP_ENV           | Symfony environment, `prod` by default       | `prod` or `dev`                                        |
| APP_DEBUG         | Activate Symfony debug mode, `0` by default  | `0` or `1`                                             |    
| CORS_ALLOW_ORIGIN | Urls allowed to call the REST API, change this only if you are using the API from another domain name |                                                     |                              

## For Docker installation only

| Name          | Description                 | Possible values                                     |
|---------------|-----------------------------|-----------------------------------------------------|
| PHP_TZ        | Your timezone               | https://www.w3schools.com/php/php_ref_timezones.asp |      
| HTTPS_ENABLED | If your instance uses https | `0` or `1`                                          |


## For non Docker installation only
Those value are automatically generated if using docker installation

| Name           | Description                     |
|----------------|---------------------------------|
| APP_SECRET     | Random string used for security |
| JWT_SECRET_KEY | Path to your secret key         |
| JWT_PUBLIC_KEY | Path to your public key         |
| JWT_PASSPHRASE | Passphrase for your private key |
 