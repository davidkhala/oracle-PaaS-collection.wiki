- consists of 3 components, Data Visualization, OBIEE, BI publisher
# Features under Preview
Preview features are features disabled by default but to be released. To enable it, go to `Console` -- `System settings` -- `Preview` section

As of 2022.11
- Generic Rest Connector
- Excel Export
- Semantic Modeler

# Integration

## Connect Data source
- [Rest API](https://blogs.oracle.com/analytics/post/connect-oracle-analytics-to-rest-api-data-sources)
- [JDBC to local data source](https://docs.oracle.com/en/cloud/paas/analytics-cloud/acsds/connect-remote-data-using-generic-jdbc.html#GUID-93DD9541-37A8-4947-AF3E-BDF1E108A678)
  - You can't use generic JDBC connections for local data sources. It means internet JDBC is not allowed without Remote Data Gateway(RDG). Disable of RDG will automatically hide existing JDBC connection
- OCI query service: A new option to connect flat files in Object Storage from OAC
  - reuse ADB adapter with username `project`
- If you want data modelers to be able to use these connection details, check **System connection**
## OCI service Integration
[OCI Vision](https://docs.oracle.com/en/cloud/paas/analytics-cloud/acubi/integrate-oracle-analytics-cloud-oci-vision.html#GUID-DD87FD38-176B-4D0C-83B1-8106263DAC98)
- Setup
  - Mandate to create new API key and import the copied public key back to identity. You cannot reuse existing API key

## OAC API
[Help Center](https://docs.oracle.com/en/cloud/paas/analytics-cloud/acapi/index.html)
# Data usage
## Data Preparation
Data Set
- Exclude a column 
  - Option: exclude before loading (useful when a column will crash OAC profiling process)
  - Option: Delete/Hide Column after loading
- [Data quality insights](https://docs.oracle.com/en/cloud/paas/analytics-cloud/tutorial-data-quality_insights/index.html)
# Cache control
Data source cache
- In Dataset view -> Choose the table -> Click button at top-right "Edit Definition" -> "Data Access"数据访问 to "Live" 实时 | "Automatic Caching"

# Security 
## User Access
Share in OAC instance level
- Menu item `Console` -> `Users and Roles` -> Find the target user -> Grant role `DV Consumer` and `DV Content Author`
Share the workbook

Share the workbook folder
## Remote Data Connectivity
Data Gateway replaces the Remote Data Connector utility that was used in earlier releases. Oracle recommends using Data Gateway for remote connections, except when connecting to remote Oracle Essbase data sources, in which case you should continue to use Remote Data Connector.

Private Access Channel is now available in Oracle Analytics and is recommended by Oracle for new connections to private data sources. 

### Remote Data Gateway (RDG)
[Download index page](https://www.oracle.com/middleware/technologies/oac-downloads.html#)

OAC setup
1. Enable RDG
    - OAC menu item Console --> Remote Data Connectivity --> Enable Data Gateway
    - If we disable RDG, all existing connection relying on RDG will disappear

Agents setup
- Supported OS:
  - Mac
  - Windows
  - Linux Desktop
     - For Linux server, please refers to [A-Team Chronicles: Installing Oracle Analytics Cloud Remote Data Gateway Silently](https://www.ateam-oracle.com/post/installing-oracle-analytics-cloud-remote-data-gateway-silently)
- Installation
  - [A-team blog: RDG index](https://www.ateam-oracle.com/post/deploying-remote-data-gateway-in-oracle-analytics-cloud-for-data-visualization)
  - [Help Center](https://docs.oracle.com/en/cloud/paas/analytics-cloud/acsds/connect-premises-data-sources-using-data-gateway.html)
- Configure
  - [A-team blog](https://www.ateam-oracle.com/post/completing-the-deployment-of-remote-data-gateway-for-oracle-analytics-cloud) 

**Private Access Channel (PAC)**
![image](https://user-images.githubusercontent.com/7227589/197136528-cbf4e83c-7b28-4d2b-8b9d-ef4de2c65599.png)


# Portable
## Data Visualization Portable
DV Export
  - In DV console, Click to top-right button Export -> "File" -> Powerpoint, PDF or Image format suupported ![image](https://user-images.githubusercontent.com/7227589/197160171-c1b002da-c475-4d05-ac33-76208175cdf2.png)

Workbook Export
- You can export/import a Workbook as a .dva file 
![image](https://user-images.githubusercontent.com/7227589/197537171-1e85fd15-e0c0-4d38-b15c-d6f9b756726b.png)

## Report and Analyses (Classic) Portable

You can export analyses results to various formats, including data and formatting in
- Microsoft Office Excel
- Adobe PDF
- CSV formats, 
- various data-only formats (that is, with no formatting).


# Price note
- Uploaded files to internal Object Storage will charge fee
## BYOL
Named User Plus (NUP) option
- NUP cannot be configured as BYOL
- Minimum NUP is 10
- The actual OCPU assigned for NUP option is limited to 4 OCPU
OCPU option
- 1 OCPU for non-production
  - cannot scale up more OCPU after provision


# Limitation
- [Row limit per provisioned OCPU](https://docs.oracle.com/en/cloud/paas/analytics-cloud/acsom/create-services-oracle-analytics-cloud.html#GUID-164D8568-9AE3-4A74-9F1A-0D87B78713C9)
- File-based dataset
  - File size up to 250MB
  - Up to 250 Data columns
- Explain
  - 请在唯一值数量少于 100 个的数据上重试
- Data source schema change cannot be refresh
  - Sometime, try to clear cache of your browser
- Unsupported feature: guest access
  - In OAS, report (Analytics Publisher) can be access by user without login in guest folder.
  - Guest access is not supported with SSO. So it exlude Analytic Cloud

