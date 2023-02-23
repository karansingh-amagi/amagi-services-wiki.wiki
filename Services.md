# Automation Job
This job is called by the *controller* to either create a new Automation during or destroy an existing Automation. The *controller* passes on an *infra-config* which contains all the credentials and endpoints that are needed to create an Automation.

## `deploy()`
This function is the entry-point for creating and deploying a new Automation.
1. A MySQL database and user by the names `{customer name}_blip` and `{customer name}_blip-user` on the RDS endpoint passed in the config
2. If *redis* is set to *managed* in the config then a redis cluster is brought up on the corresponding cloud (AWS or GCP)
3. The `create_appsets()` function initiates a github flow to push ApplicationSet YAMLs to the *config* repository *(as passed in the infra-config)*
   * The appset is taken from the templates folder based on the cloud (AWS/GCP)
   * The config repository is cloned, appsets are moved to the path passed in the infra config, and the updated configs are pushed back to the repository
4. Finally **`create_automation()`** starts creating this automation:
   * The deploy repository is cloned and `cp-automation` tag is extracted to configure the new automation
   * `automation-env` secret is created containing the following data: 
     <details>
     <summary>Secret data</summary>

     ```
     CLOUD_CDN_SIGNING_KEY: 
     CLOUD_CDN_SIGNING_KEY_NAME:
     CLOUDFRONT_KEY_PAIR_ID:
     CLOUDFRONT_PRIVATE_KEY_PATH:
     MYSQL_DB:
     MYSQL_HOST:
     MYSQL_PASSWORD:
     MYSQL_USERNAME:
     NEXUS_S3_BUCKET:
     RAILS_ENV:
     ROOT_DOMAIN:
     SENTRY_DSN:
     SES_SECRET:
     SES_USER:
     ```
     </details>
   * `automation-cloudfront` secret is created next containing just the cloudfront.pem data
   * Updated files are pushed to the deploy repository path: {Stage>/deployment/cp-automation/{cluster-region}/{cluster}/{customer-name}
     <details>
     <summary>Files pushed in the above path</summary>

     - Chart.yaml
     - ca_bundle_domain.pem
     - cloudfront.pem
     - domain.crt
     - domain.key
     - values.yaml
     </details>
   * `automation-blip-db-secret` is created
   * `automation-redis-secret` is created
