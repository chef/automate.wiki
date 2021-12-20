## Improvements

Added two new CLI options:

- **uniqNodeRunReport** returns the number of unique nodes reporting to Chef Automate within a range of dates. ([#6355](https://github.com/chef/automate/pull/6335))
- **nodeRunReport** returns a CSV file that contains data about nodes that have reported to Chef Automate within a range of dates. ([#6355](https://github.com/chef/automate/pull/6335))

## Bug Fixes

- Fixed an issue where compliance profiles would not upload in ZIP format. ([#6146](https://github.com/chef/automate/pull/6146))

## Security
-
### Security Updates

- [CVE-2021-45046](https://nvd.nist.gov/vuln/detail/CVE-2021-45046)
- [CVE-2021-44228](https://nvd.nist.gov/vuln/detail/CVE-2021-44228)
- [CVE-2021-22137](https://nvd.nist.gov/vuln/detail/CVE-2021-22137)
- [CVE-2021-22144](https://nvd.nist.gov/vuln/detail/CVE-2021-22144) - Upgraded Elasticsearch to 6.8.22
- [CVE-2021-35550](https://nvd.nist.gov/vuln/detail/CVE-2021-35550)
- [CVE-2021-35556](https://nvd.nist.gov/vuln/detail/CVE-2021-35556)
- [CVE-2021-35559](https://nvd.nist.gov/vuln/detail/CVE-2021-35559)
- [CVE-2021-35561](https://nvd.nist.gov/vuln/detail/CVE-2021-35561)
- [CVE-2021-35564](https://nvd.nist.gov/vuln/detail/CVE-2021-35564)
- [CVE-2021-35565](https://nvd.nist.gov/vuln/detail/CVE-2021-35565)
- [CVE-2021-35567](https://nvd.nist.gov/vuln/detail/CVE-2021-35567)
- [CVE-2021-35578](https://nvd.nist.gov/vuln/detail/CVE-2021-35578)
- [CVE-2021-35586](https://nvd.nist.gov/vuln/detail/CVE-2021-35586)
- [CVE-2021-35603](https://nvd.nist.gov/vuln/detail/CVE-2021-35603) - Upgraded AdoptOpenJDK version to 11.0.13+8 

## Chef Product Versions

This release uses:
- Chef Habitat version: 1.6.181/20201030172917
- Chef Habitat Builder version: 8997/20200812161534
- Chef Infra Server version: 14.4.4/20210520120637
- Chef InSpec version: 4.24.32/20210112215549

## Service Versions

This release uses:
- Postgres: 9.6.11
- ElasticSearch: 6.8.22
- Nginx: 1.21.3
- Haproxy: 2.2.2

View the [package manifest](https://packages.chef.io/manifests/current/automate/latest.json) for the latest release.
