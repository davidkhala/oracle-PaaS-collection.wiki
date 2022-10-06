## Concepts

- OAS is CPU-intensive workload

## [RCU](https://github.com/davidkhala/oracle-PaaS-collection/blob/main/analytic/OAS/RCU.md)
## [Installation](https://github.com/davidkhala/oracle-PaaS-collection/blob/main/analytic/OAS/install.md)

### Access point
- Oracle Analytics Server: `http://<OAS_Public_IP_Address>:9502/analytics`
- Oracle Analytics Publisher: `http://<OAS_IP_address>:9502/xmlpserver`


## Troubleshoot
Found end lines in `/var/log/oas_create_domain.log`
```
[VALIDATION] [ERROR]:Password contains invalid characters
[VALIDATION] [SUGGESTION]:Ensure password contains only alphanumeric, underscore (_), dollar ($) or pound (#) characters
```
### Reference
[PDF](https://docs.oracle.com/en/middleware/bi/analytics-server/deploy-oas-cloud/deploying-oracle-analytics-server-oracle-cloud.pdf)
