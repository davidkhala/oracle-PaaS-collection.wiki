## Concepts

- OAS is CPU-intensive workload

### Repository Creation Utility (RCU) databases
Oracle Analytics Server installs several schemas on the RCU Database and uses them to store various product metadata.

```
<YourSchemaPrefix>_BIPLATFORM -- Oracle Analytics
<YourSchemaPrefix>_IAU        -- Audit Service
<YourSchemaPrefix>_IAU_APPEND -- Audit Service Append
<YourSchemaPrefix>_IAU_VIEWER -- Audit Service Viewer
<YourSchemaPrefix>_MDS        -- Metadata Services
<YourSchemaPrefix>_OPSS       -- Oracle Platform Security Services
<YourSchemaPrefix>_STB        -- Service Table
<YourSchemaPrefix>_WLS        -- WebLogic services
```
- [RCU DB Certification](https://docs.oracle.com/en/middleware/bi/analytics-server/administer-oas/certification-rcu-databases.html)

## [Installation](https://github.com/davidkhala/oracle-PaaS-collection/blob/main/analytic/OAS-install.md)

### Access point
- Oracle Analytics Server: `http://<OAS_Public_IP_Address>:port/analytics`
- Oracle Analytics Publisher: `http://<OAS_IP_address>:port/xmlpserver`


## Limit
- Autonomous DB is not certified as RCU DB

