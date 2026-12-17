# Changelog

## v1.3.1 (December 17, 2026)

* Use Python 3.12 in the publish workflow  https://github.com/itential/itential.iag5/pull/53

Full Changelog: https://github.com/itential/itential.iag5/compare/v1.3.0...v1.3.1 


## v1.3.0 (December 17, 2026)

* Add OpenTofu CloudFront host to README and verify via repomd.xml  https://github.com/itential/itential.iag5/pull/50
* Add RHEL/Rocky 10 support
* Load OS specific vars and install required packages
* Re-own gateway directories after RPM install for a non-default user  https://github.com/itential/itential.iag5/pull/51
* Update roles/gateway_server/tasks/load_os_vars.yml

Full Changelog: https://github.com/itential/itential.iag5/compare/v1.2.1...v1.3.0 


## v1.2.1 (November 13, 2026)

* Add runner section with runtime_data_dir to server config template
* Update galaxy version and changelog for release 1.2.1 [skip ci]

Full Changelog: https://github.com/itential/itential.iag5/compare/v1.2.0...v1.2.1 


## v1.2.0 (October 23, 2026)

* Add DynamoDB example inventory, rename etcd example for symmetry
* Add etcd TLS certificate upload support to gateway_server role  https://github.com/itential/itential.iag5/pull/35
* Add logrotate configuration for gateway_server
* Add metrics defaults and template section to servers/runners  https://github.com/itential/itential.iag5/pull/37
* Add playbook to configure gateways and certificates in Gateway Manager   https://github.com/itential/itential.iag5/pull/39
* Add playbook to configure virtual clusters in Gateway Manager  https://github.com/itential/itential.iag5/pull/41
* Add relocatable install directories for the gateway server RPM
* Add repository connectivity checks to verify playbook  https://github.com/itential/itential.iag5/pull/34
* Added mcp server enable variable
* Complete feature-variable audit: add missing venv/features/terminal vars
* Fix Jinja2 spacing lint errors and run ansible-lint on dev  https://github.com/itential/itential.iag5/pull/45
* Fix offline installs for relocated gateway installs
* Support offline installs in air-gapped environments  https://github.com/itential/itential.iag5/pull/38
* Update galaxy version and changelog for release 1.2.0 [skip ci]
* Use gateway_server_group for the local bin directory group
* added import POST example
* added readme check
* day0 config
* updated instructions
* updated server.conf to add other feature vars

Full Changelog: https://github.com/itential/itential.iag5/compare/v1.1.1...v1.2.0 


## v1.1.1 (July 31, 2026)

* Add readme for galaxy
* Update galaxy version and changelog for release 1.1.1 [skip ci]

Full Changelog: https://github.com/itential/itential.iag5/compare/v1.1.0...v1.1.1 


## v1.1.0 (July 31, 2026)

* Add CLAUDE.md file
* Add CLAUDE.md file  https://github.com/itential/itential.iag5/pull/15
* Add Python 3.11 to default install package list  https://github.com/itential/itential.iag5/pull/21
* Add default for missing dir, adjust systemd file  https://github.com/itential/itential.iag5/pull/22
* Add support for configuring proxy  https://github.com/itential/itential.iag5/pull/20
* Add verify_cert TLS certificate verification suite to itential.iag5 collection
* Add verify_cert roles for TLS certificate verification for IAG5
* Added GATEWAY_CONFIG and /home/itential/.local/bin to PATH env VARS
* Added verify playbook and renamed verify certs to certify certs  https://github.com/itential/itential.iag5/pull/17
* Address PR review comments on verify_cert.yml play naming and gateway role loading
* Correct gitignore file, add missing file  https://github.com/itential/itential.iag5/pull/26
* Fix jinja[spacing] and command-instead-of-module lint violations inline
* Fix key-order and name[missing] lint errors on block tasks
* Fix when clause when uploading CA cert  https://github.com/itential/itential.iag5/pull/10
* Remove INIT | prefix from set verification context task names
* Remove SUMMARY | prefix from summary task names
* Set report file owner/group and enable backup in summary template task
* Update example inventories  https://github.com/itential/itential.iag5/pull/9
* Update galaxy version and changelog for release 1.1.0 [skip ci]
* Update reference guide and correct lint issues  https://github.com/itential/itential.iag5/pull/25
* Update reference guide with missing variables  https://github.com/itential/itential.iag5/pull/23
* Update required public repos  https://github.com/itential/itential.iag5/pull/14
* Wrap client-gated tasks in blocks to eliminate repeated when conditions
* docs(PE-1760): document certify-iag5 playbook in README
* feat(PE-1760): add certify-iag5 installation certification playbook
* refactor(PE-1760): remove certify from site.yml — standalone only
* refactor(PE-1760): rename certify-iag5 files to certify, certify to certify-tls

Full Changelog: https://github.com/itential/itential.iag5/compare/v1.0.1...v1.1.0 


## v1.0.1 (October 20, 2025)

* Add role README.md files  https://github.com/itential/itential.iag5/pull/8
* Update galaxy version and changelog for release 1.0.1 [skip ci]

Full Changelog: https://github.com/itential/itential.iag5/compare/v1.0.0...v1.0.1 


## v1.0.0 (October 20, 2025)

* Add support for distributed architecture  https://github.com/itential/itential.iag5/pull/2
* Add support for etcd  https://github.com/itential/itential.iag5/pull/3
* Change server connect cert/key vars to use pki vars  https://github.com/itential/itential.iag5/pull/4
* Feature/initial version  https://github.com/itential/itential.iag5/pull/1
* Initial Galaxy release  https://github.com/itential/itential.iag5/pull/6
* Update example inventories  https://github.com/itential/itential.iag5/pull/7
* Update galaxy version and changelog for release 1.0.0 [skip ci]
* Update readme and add reference guide  https://github.com/itential/itential.iag5/pull/5
* first commit

