# Features

* **Authentication/authorization**: the app has two authentication/authorization systems for demo purposes, [role-based endpoint securing](https://github.com/dmit4git/full-plate/blob/c9b04133ac51f958e75d65aea8de336490bfa28f/webapi/NetCore/WebApi/Controllers/Auth/Checks/AuthChecksController.cs#L26) works with both:
  * Single-sign on solution ([accounts.fullplate.dev](https://accounts.fullplate.dev/)) implemented with [Keycloak](https://www.keycloak.org/) used as a centralized identity and access management system 
    * User can sign in into the App, Graylog, Grafana and Portainer with Keycloak account
  * [Native authentication/authorization](https://youtu.be/IzhHI-dZCsg) implemented with [.NET Core](https://learn.microsoft.com/en-us/aspnet/core/security/authentication/?view=aspnetcore-8.0), built-in into the backend
* **Management**:
  * [Graylog](https://graylog.org/) ([logs.fullplate.dev](https://logs.fullplate.dev/)) is used for logs monitoring
  * [Prometheus](https://prometheus.io/) + [Grafana](https://grafana.com/) ([metrics.fullplate.dev](https://metrics.fullplate.dev/)) are used for performance metrics monitoring
  * [Portainer](https://www.portainer.io/) ([containers.fullplate.dev](https://containers.fullplate.dev/)) is used for management of docker containers
* **Themes**: user can choose from variety of themes

# To do
* app data management system
* multi-language support

# Tech stack
* React frontend, because it is most used ([stateofjs.com](https://2022.stateofjs.com/en-US/libraries/front-end-frameworks/)) and has the largest community
* .Net Core 8.0 backend, because its performance is top tier ([techempower.com](https://www.techempower.com/benchmarks/#section=data-r21)) and it has one of the largest communities
* PostgreSQL database
* Nginx web server / reverse proxy
* [Keycloak](https://github.com/dmit4git/full-plate/wiki/Configuration-of-other-apps-from-the-stack#keycloak) for identity and access management system
* [Graylog](https://github.com/dmit4git/full-plate/wiki/Configuration-of-other-apps-from-the-stack#graylog) for centralized log management system
* [Prometheus+Grafana](https://github.com/dmit4git/full-plate/wiki/Configuration-of-other-apps-from-the-stack#prometheus--grafana) for centralized health metrics management system
* [Portainer](https://github.com/dmit4git/full-plate/wiki/Configuration-of-other-apps-from-the-stack#portainer) for docker containers management