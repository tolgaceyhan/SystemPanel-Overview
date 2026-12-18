# SystemPanel

An on-premises operations platform for Windows infrastructure. SystemPanel brings Active Directory, Group Policy, LAPS, SCCM and server monitoring into one role-controlled web interface, and is designed to work in networks without internet access.

**Status:** product preview. This repository is an overview; the source code is private.

## Features

- **Active Directory:** user and computer operations, limited by role and OU scope
- **LAPS, GPO and SCCM:** common operations from a single interface
- **Server monitoring:** a Windows service agent that reports health and raises alerts
- **NOC dashboard:** a desktop client for operations screens
- **Runbooks:** signed PowerShell scripts with dry-run checks, approvals, and scheduled or alarm-triggered execution
- **Audit logs:** a record of administrative actions

## Technology

| Component | Built with |
| --- | --- |
| Web application | ASP.NET Core MVC, .NET 9 |
| Database | SQL Server, Entity Framework Core |
| Monitoring agent | .NET Windows service |
| NOC dashboard | WPF, WebView2 |

## More

- [Case study](https://tolgaceyhan.com/projects/systempanel-active-directory-operations-portal/)
- Questions or a demo: iletisim@tolgaceyhan.com

## License

Copyright (c) Tolga Ceyhan. All rights reserved.
