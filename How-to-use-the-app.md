# How to use the app

## run on Linux
To run it on Linux, you need to clone the repository, go to docker compose directory and start its containers:
```
git clone https://github.com/dmit4git/full-plate.git
cd full-plate/compose
docker compose --profile frontend --profile backend up --build --detach
```
This will:
 * start PostgreSQL database container
 * build .Net Core WebApi backend container and start it
 * build React webapp and start Nginx container to serve it
   * Nginx will also forward all `/webapi` calls to the WebApi backend (port 10080)
 
Open it at [localhost](http://localhost).  
Stop containers to shut it down: `docker compose --profile frontend --profile backend down`

### TLS
Letsencrypt [certbot](https://certbot.eff.org/) can be used to make new SSL certificate and periodically renew it.
  * run "frontend" service with nginx configured without ssl 
    * leave only one uncommented include directive `include /etc/nginx/conf.d/nginx.fullplate.nossl.conf.template;` in `nginx.conf`
    * run "frontend" docker service: `docker compose --profile frontend up --build --detach`
  * run "certbot" service that will make new certificate if it's not there yet and will be renewing it every 12 hours
    * `docker compose --profile certbot up --build --detach`
  * restart "frontend" service with nginx configured with ssl
    * run "frontend" docker service: `docker compose --profile frontend down`
    * leave only one uncommented include directive `include /etc/nginx/conf.d/nginx.fullplate.conf.template;` in `nginx.conf`
    * run "frontend" docker service: `docker compose --profile frontend up --build --detach` 

Alternatively, you can create your own certificate authority and use it to make new certificates
  * run `nginx/certbot/selfsigned.sh` to generate following files in `nginx/certbot/own_ca_certs`
    * personal certificate authority root certificate (`ca_root_cert.pem`)
    * certificate and key (`fullplate.local.crt, fullplate.local.key`) signed with your new root certificate for fullplate.local, www.fullplate.local, logs.fullplate.local and metrics.fullplate.local
  * run "frontend" service with nginx configured with self-made ssl certificates
    * leave only one uncommented include directive `include /etc/nginx/conf.d/nginx.local.ssl.conf.template;` in `nginx.conf`
    * run "frontend" docker service: `docker compose --profile frontend up --build --detach`
  * add your root certificate to your browser as certificate authority
    * go to "Privacy and security" [settings](chrome://settings/certificates) in Chrome, select "Authorities" tab, click import, select generated ca_root_cert.pem, check all options on the form

## develop on Linux
[Install](https://learn.microsoft.com/en-us/dotnet/core/install/linux) .Net SDK locally to debug .Net code without dotnet container.

For development, use `dev` profile with `docker compose`:  
`docker compose --profile dev up --build --detach`
This will:
* start container with PostgreSQL database listening on default port 5432
  * start container with PostgreSQL test database listening on port 5433
* start Dozzle container to show containers logs at [localhost:8080](http://localhost:8080)
* start Nginx container to reverse proxy `localhost` calls to corresponding ports
  * proxy `/` calls to port 3000 - default React dev server port
  * proxy `/webapi` calls to port 10080 - WebApi backend
  * etc., see Nginx dev config in `nginx.dev.local.ssl.conf.template`

Run/debug .Net Core app in `webapi/NetCore/WebApi` with your IDE, it listens on port 10080 which Nginx forwards to.  
Start React development with `npm run dev` in `webapp/react`, dev server listens on port 3000 which Nginx forwards to.  

Open it at [localhost](http://localhost).  
Or add `fullplate.local` domains to `/etc/hosts` for convenience:
 * `127.0.0.1       fullplate.local` - to access the app at [fullplate.local](http://fullplate.local)
 * `127.0.0.1       accounts.fullplate.local` - to access Keycloak at [accounts.fullplate.local](https://logs.fullplate.local)
 * `127.0.0.1       logs.fullplate.local` - to access Graylog at [logs.fullplate.local](https://logs.fullplate.local)
 * `127.0.0.1       metrics.fullplate.local` - to access Grafana at [metrics.fullplate.local](https://metrics.fullplate.local)
 * `127.0.0.1       containers.fullplate.local` - to access Portainer at [containers.fullplate.local](https://containers.fullplate.local)

Stop containers to shut it down: `docker compose --profile dev down`