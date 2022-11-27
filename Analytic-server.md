- OAS is CPU-intensive workload
- [OAS vs OAC](https://docs.oracle.com/en/middleware/bi/analytics-server/whats-different-oas/index.html#OASWD-GUID-5D7E3560-EE10-4801-969F-6EFBF9236C87)

# User AuthN
- By default, OAS uses Weblogic user mechanism
- [Identity Servers and Access Certificated Providers](https://docs.oracle.com/en/middleware/bi/analytics-server/administer-oas/certification-identity-servers-and-access.html)
- [Steps](https://docs.oracle.com/en/middleware/bi/analytics-server/security-oas/sso-configuration-tasks-oracle-analytics-server.html)
# HA Cluster
[Deploy for HA](https://docs.oracle.com/en/middleware/bi/analytics-server/administer-oas/deploy-high-availability.html)

[Enterprise Deployment Guide for Oracle Analytics Server](https://docs.oracle.com/en/middleware/bi/analytics-server/enterprise-deploy-oas/enterprise-deployment-overview.html)

[Active-passive](https://docs.oracle.com/en/middleware/bi/analytics-server/administer-oas/components-clustered-environment.html#GUID-42905AFA-ED39-458F-9096-C8932D4F3C10)

Per customer reference, OAS HA deployment costs many man-hours than expect. It is not recommended.

# [Backup and recovery](https://docs.oracle.com/en/middleware/bi/analytics-server/administer-oas/backup-and-recovery.html)
 

# OAS on OCI MarketPlace 
OAS on OCI MarketPlace is for customer who can use public cloud but they want to manage the instance by themselves.


## [RCU](https://github.com/davidkhala/oracle-PaaS-collection/blob/main/analytic/OAS/RCU.md)
## [Installation](https://github.com/davidkhala/oracle-PaaS-collection/blob/main/analytic/OAS/README.md)

## Connect
- [JDBC](https://docs.oracle.com/en/middleware/bi/analytics-server/user-oas/create-jdbc-connections.html)
### Access point
- Oracle Analytics Server: `http://<OAS_Public_IP_Address>:9502/analytics`
- Oracle Analytics Publisher: `http://<OAS_IP_address>:9502/xmlpserver`
### API
Refer to OBIEE Integrator guide

## Troubleshoot
Found end lines in `/var/log/oas_create_domain.log`
```
[VALIDATION] [ERROR]:Password contains invalid characters
[VALIDATION] [SUGGESTION]:Ensure password contains only alphanumeric, underscore (_), dollar ($) or pound (#) characters
```
- The password of Analytics Administrator cannot include others special characters than above

Found end lines in 
```
[VALIDATION] [ERROR]:Incorrect Oracle connect string.  Wrong number of : separated fields in '138.2.80.190:1521/DBSystem_pdb1.public.insecure.oraclevcn.com'
[VALIDATION] [SUGGESTION]:For a simple database use the format hostname:port:servicename 
For Application Cluster (RAC) Database use the format host1:port1^host2:port2@servicename
```
- The Oracle connect string cannot accept the typical connection string format. Please follow above guidelines. 
```
[VALIDATION] [ERROR]:PreReq Check for create new schema failed.
```
### Deep dive
[create_oas_domain.sh](https://github.com/davidkhala/oci-oracle-analytics-server/blob/master/terraform/computeinstance/templates/create_oas_domain.sh#L&)
- -> `/u01/app/Oracle/Middleware/Oracle_Home/bi/bin/config.sh`, in line 98 it go into
  - -> `/u01/app/Oracle/Middleware/Oracle_Home/oui/mw/common/framework/bin/configinternal.sh`
  -  --> in line 141, it `java -cp /u01/app/Oracle/Middleware/Oracle_Home/oui/modules/installer-launch.jar oracle.as.install.configlauncher.GLCMConfigLauncher`
## Reference
[PDF](https://docs.oracle.com/en/middleware/bi/analytics-server/deploy-oas-cloud/deploying-oracle-analytics-server-oracle-cloud.pdf)
