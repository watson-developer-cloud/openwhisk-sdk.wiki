## v0.8.0
10/5/18
* Adds support for Assistant V2

## v0.6.2
8/20/18
* Adds support for new discovery endpoints `create-event`, `get-metrics-event-rate`, `get-metrics-query`, `get-metrics-query-event`, `get-metrics-query-no-results`, `get-metrics-query-token-event`, and `query-log`

## v0.5.2
7/27/18
* Fixes bug with IAM service bind; formerly `wsk service bind` did not work with IAM credentials

## v0.4.2
7/13/18
* Adds support for new Discovery endpoints `create_credentials`, `get_credentials`, `update_credentials`, `list_credentials`, `delete_credentials`.
* Deprecation notice: X-Watson-Authorization-Token header for cloud foundry is deprecated.
## v0.4.1
6/28/18
* Adds deprecation notices for Language Translator V2

## v0.4.0
* All services generated to current version
* Adds support for Watson Language Translator V3
* Adds support for IAM authentication
* Modifies installation method to use `wskdeploy` and `manifest.yml` file
* Removes python dependency
* Improves usage and installation times

## v0.3.0
3/9/18

Updates Node-SDK dependency to v3.2.1

Adds support for Watson Assistant service

## v0.2.0
3/9/18

Updates Node-SDK dependency to v3.1.1

Speech to text 
- removed methods
  - create-session
  - delete-session
  - get-session-status

## v0.1.0

First release