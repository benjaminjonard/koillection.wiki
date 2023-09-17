## Where can I find logs ? 

Logs are located in the `./var/logs/prod.log` file, inside the root directory of Koillection.

## Invalid CSRF token on first connection

Have a look at the HTTPS_ENABLED value, if should be 0 if you use http to access Koillection, 1 if you use https