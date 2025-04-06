# Keycloak
Users management is done with [Keycloak](https://www.keycloak.org/).
Frontend app uses [authorization code grant with PKCE](https://github.com/authts/oidc-client-ts/blob/main/docs/protocols/authorization-code-grant-with-pkce.md) for authentication with Keycloak.  
Following Keycloak configuration is required in order to support the front-end app:
 * [create new realm](https://www.keycloak.org/docs/latest/server_admin/index.html#proc-creating-a-realm_server_administration_guide) 
   * name it <ins>fullplate</ins>
   * <ins>Login</ins> tab configuration
     * Toggle on <ins>User registration</ins>, <ins>Forgot password</ins> and <ins>Remember me</ins>
   * <ins>Email</ins> tab configuration
     * [setup](https://www.keycloak.org/docs/latest/server_admin/index.html#_email) realm email using your email provider
       * in case you're using AWS SES, [create](https://docs.aws.amazon.com/ses/latest/dg/smtp-credentials.html) IAM user to obtain username/password credentials for SMTP authentication
         * _Optionally_, to require user's email verification, go to <ins>Authentication</ins> -> <ins>Required actions</ins> tab, and toggle on <ins>Set as default action</ins> of <ins>Verify Email</ins>
  * switch to the newly created <ins>fullplate</ins> realm and configure it
   * [create new client](https://www.keycloak.org/docs/latest/server_admin/index.html#proc-creating-oidc-client_server_administration_guide)
     * use <ins>fullplate-webapp</ins> for id
     * <ins>Capability config</ins> step (<ins>Settings</ins> tab after client creation) configuration
       * keep <ins>Client authentication</ins> off because front-end app can't securely store client secret
       * disable <ins>Direct access grants</ins>
     * <ins>Login settings</ins> step (<ins>Settings</ins> tab after client creation) configuration
       * set <ins>Home URL</ins> and <ins>Web origins</ins> with your domain (e.g., https://fullplate.dev)
       * set <ins>Valid redirect URIs</ins> and <ins>Valid post logout redirect URIs</ins> according to your domain (e.g., https://fullplate.dev/*)
     * <ins>Advanced</ins> tab configuration
       * set <ins>Proof Key for Code Exchange Code Challenge Method</ins> to <ins>S256</ins>
         * this setting is _optional_ because it is default in case of authorization code grant with PKCE

Additional configuration is required for .Net Core backend to work properly with Keycloak.
WebApi will be calling Keycloak over https as an OIDC authority.  
In development setup, certificate authority of Keycloak's TLS certificate needs to be trusted
 * [add](https://ubuntu.com/server/docs/install-a-root-ca-certificate-in-the-trust-store) <ins>ca_root_cert.crt</ins> made with <ins>make_own_ca_certs.sh</ins> to your OS trust store

[Role-based authorization](https://learn.microsoft.com/en-us/aspnet/core/security/authorization/roles?view=aspnetcore-8.0#add-role-services-to-identity) in .Net Core expects role claims to be in format different from Keycloak's default.  
Client roles mapper need to be created to format roles part of access_token provided by Keycloak
* In Keycloak admin console, with <ins>fullplate</ins> realm selected, go to <ins>Clients</ins>, click <ins>fullplate-webapp</ins> client, open <ins>Client scopes</ins> tab
* click on <ins>fullplate-webapp-dedicated</ins> scope, in the opened <ins>Mappers</ins> tab click <ins>Add mapper</ins>, and from popped up menu pick <ins>By configuration</ins>
  * in the <ins>Configure a new mapper</ins> popup pick <ins>User Client Role</ins>
  * finish mapper configuration in given <ins>Add mapper</ins> form
    * give the new mapper a <ins>Name</ins> 
    * select <ins>fullplate-webapp</ins> for <ins>Client ID</ins>
    * keep <ins>Multivalued</ins> toggle on
    * set all <ins>Add to ...</ins> toggles off
      * except for <ins>Add to access token</ins>, keep that one on
    * click <ins>Save</ins>

Keycloak can be [configured](https://console.developers.google.com/apis) to delegate authentication to a social media portal.
You'll need to create client credentials for each social identity provider:
- Google account:
  - [Get your Google API client ID](https://developers.google.com/identity/gsi/web/guides/get-google-api-clientid)
- Microsoft account:
  - create [azure](https://azure.microsoft.com/en-ca) account
  - from [azure portal](https://portal.azure.com/#home) go to <ins>Microsoft Entra ID</ins> and click <ins>Add application registration</ins> on the bottom of the page
    - select <ins>Accounts in any organizational directory (Any Microsoft Entra ID tenant - Multitenant) and personal Microsoft accounts (e.g. Skype, Xbox)</ins> so any user with MS account could log in
    - pick <ins>WEB</ins> for platform
    - use redirection URI provided by Keycloak
  - to create client secret, got to configuration of newly created client
    - go to <ins>Manage</ins> -> <ins>Certificates & secrets</ins>, click <ins>New client secret</ins>

Apps that use Keycloak as IdP are likely to consider the user authenticated as long as user has logged in with Keycloak, even if the user has no assigned roles specific to the app. 
In case of full-plate, all apps except for the native one (webapp) are meant to be used only by admins, so additional configuration is needed to restrict users from non-native apps unless specific role (`restricted-access`) is assigned to them.  
Use [keycloak-restrict-client-auth](https://github.com/sventorben/keycloak-restrict-client-auth) to deny users without `restricted-access` client role.  
Make sure to [configure](https://github.com/sventorben/keycloak-restrict-client-auth?tab=readme-ov-file#protect-all-possible-flows) post IdP login flow if you allow login with 3rd party identity providers.
* Create a separate authentication flow with single required step - <ins>Restrict user authentication on clients</ins>
* Set <ins>Post login flow</ins> to the created flow on each identity provider

# Graylog
Docker services are configured to send logs to Graylog ([graylog.org](https://go2docs.graylog.org/5-0/what_is_graylog/what_is_graylog.htm)) instead of writing to local log file.  
You can run containerized Graylog stack with `docker compose`. Start in `full-plate` directory.
 * Only once, before starting Graylog for the first time, run setup script to prepare directories for persistent Graylog data:
   * go to graylog directory: `cd graylog`
   * add execution permission to the script: `chmod +x setup.sh`
   * run the script: `./setup.sh`
   * go back to full-plate directory: `cd ..`
 * run Graylog stack
   * go to compose directory: `cd compose`
   * start Graylog services stack: `docker compose --profile graylog up --detach`
     * stop it when you want with: `docker compose --profile graylog down`
 * Only once, configure Graylog input(s) to receive logs from docker compose services:
   * go to `localhost:9900/system/inputs`
     * or use `logs.fullplate.local/system/inputs` if you added the record to `/etc/hosts`
     * default credentials are user: `admin`, password: `admin`
   * add new `GELF UDP` input
     * select `GELF UDP` input, and click "Launch new input" button
     * give the new input a title, for example "input-GELF-UDP", scroll down, click "Launch input"
   * remote services should send logs over TLS, use `Syslog TCP` input for that purpose
     * select `Syslog TCP` input, and click "Launch new input" button
     * give the new input a title, for example "input-Syslog-TCP-TLS"
     * set "Port" to `12514`, and fill-out TLS settings
       * "TLS cert file" to `/own_ca_certs/fullplate.local.crt`
       * "TLS private key file" to `/own_ca_certs/fullplate.local.key`
       * check "Enable TLS" box
       * set "TLS key password" to whatever password you used making your own certificates with make_own_ca_certs.sh
     * scroll down, click "Launch input"

In case you're using certificates signed by your private CA for TLS of Graylog,  
you need to [add](https://graylog.org/post/how-to-guide-securing-graylog-with-tls/) the CA certificate to Graylog's Java Key Store (JKS)
 * copy default JKS of Graylog (/opt/java/openjdk/lib/security/cacerts inside the container to graylog/graylog/cacerts.jks)
 * add your CA to the copied keystore
   * `sudo keytool -importcert -keystore graylog/graylog/cacerts.jks -storepass changeit -alias cachain -file nginx/certbot/own_ca_certs/ca_root_cert.pem`

OIDC is supported only in [enterprise](https://graylog.org/products/enterprise/) version of Graylog,  
there is a free version of enterprise license called [small business](https://graylog.org/products/small-business/) (SMB).  
In order to use OIDC in Graylog, run graylog-enterprise docker image, [get](https://graylog.org/products/small-business/) SMB license key and [update](https://go2.graylog.org/share/hubspotvideo/63623147018) license on your cluster.  
Follow [documentation](https://go2docs.graylog.org/current/setting_up_graylog/oidc.html?Highlight=OIDC) to configure OIDC. Use following settings for the OIDC Authentication Service in Graylog:
* OIDC base URL: `https://accounts.fullplate.dev/realms/fullplate`
* Callback URL: `https://logs.fullplate.dev/authorization-code/callback`

Graylog stack is independent of other services and can be started/stopped at any time.  

# Prometheus + Grafana
Containerized Prometheus stack can be used for storing, querying and visualising performance related metrics.
Starting in `full-plate` directory:
 * go to prometheus directory: `cd prometheus`
 * add execution permission to the script: `chmod +x setup.sh`
 * run preparation script: `./setup.sh`
 * go back to full-plate directory: `cd ..`
 * run Prometheus stack
   * go to compose directory: `cd compose`
   * start Prometheus services stack: `docker compose --profile prometheus up --detach`
       * stop it when you want with: `docker compose --profile prometheus down`
 * Only once, configure Grafana:
   * Connect Grafana to Prometheus data source:
     * open [data sources configuration](http://localhost:23000/connections/datasources), and click "Add data source"
     * select "prometheus" option, and configure it
       * Prometheus server URL -> http://localhost:9090
       * Prometheus type -> Prometheus
       * click "Save & test"
   * Add visualisation dashboard
     * open [dashboards configuration](http://localhost:23000/connections/datasources), and click "Create Dashboard"
     * import "Cadvisor exporter" dashboard
       * click "Import dashboard"
       * input https://grafana.com/grafana/dashboards/14282-cadvisor-exporter/ for dashboard URL, and click "Load"
       * select previously created Prometheus data source for "Prometheus" option, and click "Import"
     * import "Node Exporter Full" dashboard
       * use https://grafana.com/grafana/dashboards/1860-node-exporter-full/ for dashboard URL

[Setup](https://grafana.com/docs/grafana/latest/setup-grafana/configure-security/configure-authentication/keycloak/) single-sign on of Grafana with Keycloak.

In case you're using certificates signed by your private CA for TLS of Grafana,  
you need to make Grafana container use ca-certificates.crt updated with your private CA:
* [install](https://ubuntu.com/server/docs/install-a-root-ca-certificate-in-the-trust-store) your private CA certificates in the trust store of your host OS
  * this installation will update /etc/ssl/certs/ca-certificates.crt on your host OS
* copy the updated ca-certificates.crt to prometheus/grafana/ca-certificates.crt

Apparently Grafana takes roles from id token and Keycloak doesn't set roles on it.  
To make Keycloak set roles on id token, configure grafana client role mapper similar to how it's done for .Net Core in Keycloak section:
 * set <ins>Token Claim Name</ins> to resource_access.grafana.roles
 * keep <ins>Multivalued</ins> on
 * among <ins>Add to ...</ins> toggles keep only <ins>Add to ID token</ins> on, set the rest off


# Portainer
Portainer is used for docker containers management.  
Setup [agent](https://docs.portainer.io/admin/environments/add/docker/agent) or [edge agent](https://docs.portainer.io/advanced/edge-agent) for remote docker environment, set environment variables for [portainer-agent-service](https://github.com/dmit4git/full-plate/blob/8877aba317a3ea602b55111df49a6d1a53a78071/compose/aws-front-docker-compose.yml#L86):
* `FP_PORTAINER_AGENT_EDGE_ID` for `EDGE_ID`
* `FP_PORTAINER_AGENT_EDGE_KEY` for `EDGE_KEY`

Portainer can use Keycloak for single-sign on. [Configure](https://docs.portainer.io/admin/settings/authentication/oauth) custom OAuth authentication provider to make it work:
* Create new client in Keycloak for Portainer
  * toggle <ins>Client authentication</ins> on
* Fill up <ins>[OAuth Configuration](https://docs.portainer.io/admin/settings/authentication/oauth#custom)</ins> fields
  * use newly created client's ID and secret in portainer 
  * see Keycloak [endpoints](https://www.keycloak.org/docs/latest/securing_apps/#endpoints) docs section to set URLS
  * set <ins>User identifier</ins> to `preferred_username`
  * set <ins>Scopes</ins> to `openid email profile`