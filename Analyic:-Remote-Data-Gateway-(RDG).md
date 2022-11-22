**Note: Private Access Channel is now available in Oracle Analytics and is recommended by Oracle for new connections to private data sources.**

- Installation binary cannot be executed as root or super user
  - `# SEVERE [1] com.oracle.cie.nextgen.launcher.Launcher - The current user is root or has superuser privilege. The Oracle Universal Installer cannot continue.`
- If `-invPtrLoc` not specified, it defaults to `/etc/oraInst.loc`