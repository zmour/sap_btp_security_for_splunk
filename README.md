# SAP BTP Security for Splunk

**Download:** [sap_btp_security_for_splunk-1.0.0.tgz](https://github.com/zmour/sap_btp_security_for_splunk/raw/main/dist/sap_btp_security_for_splunk-1.0.0.tgz)

![Overview, with demo data](.github/overview.png)

Security of SAP Business Technology Platform: logons, role collections, trust, destinations and access to personal data. 3 alerts.

- Version: 1.0.0
- Author: Ali Zemour (ali.zemour@gmail.com)
- Needs: SAP BTP Audit Add-on for Splunk

## Install

Install the app on your search heads. No setup.

## What it writes

Nothing: the app only reads. The alerts are disabled.

## Limits

- Each BTP service decides what it writes in the audit log
- SAP is a trademark of SAP SE, which has no link with this app

## Indexes

The searches look in these indexes. Change the macro in Settings, Advanced search, Search macros, if your data is elsewhere.

- sap_index: index IN (main, sap)

## License

Apache-2.0. Bundled libraries keep their own license.

## Screenshots

The values are samples.

![Overview](.github/screenshots/1_overview.png)

![Logons](.github/screenshots/2_logons.png)

![Sources](.github/screenshots/3_sources.png)

![Guide](.github/screenshots/4_guide.png)
