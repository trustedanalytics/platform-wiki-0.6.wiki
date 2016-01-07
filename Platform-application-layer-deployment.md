## Deployment on clean environment
Before next step make sure that you have set up the platform according to [[Platform Deployment on AWS]] or [[Platform Deployment on OpenStack]] and then installed all required components mentioned in [[Development Environment Setup]].

If you do not have access to a remote artifacts repository and cannot download artifacts package, please contact one of the TAP developers listed below who will provide it (recommended solution).

    Marko Łaboszczak <marko.laboszczak@intel.com>
    Michał Bultrowicz <michal.bultrowicz@intel.com>
    Andrzej Dajnowski <andrzej.dajnowski@intel.com>
    Grzegorz Świrski <grzegorz.swirski@intel.com>
    Andrzej Joskowski <andrzej.joskowski@intel.com>

If you prefer to build TAP from sources instead, please refer to instructions in [this document]
(https://github.com/trustedanalytics/platform-wiki/wiki/Building-TAP-from-sources).

Next step is filling the data in Cloud Foundry platform definition files, which provide necessary data for deployment process.

* Download latest release versions of [platform-appstack](https://github.com/trustedanalytics/platform-appstack/releases/latest) (both source code package in `.zip` or `.tar.gz` format and `versions.yml` file) and [cloudfoundry-mkappstack](https://github.com/trustedanalytics/cloudfoundry-mkappstack/releases/latest) (source code package in `.zip` or `tar.gz` format).
* Unpack sources. For `.zip` format run: `unzip <source_package_name>.zip`. For `.tar.gz` format run: `tar -xvzf <source_package_name>`.
* Move downloaded `versions.yml` file to the unpacked platform-appstack source code directory.
* Follow instructions in [platform-appstack](https://github.com/trustedanalytics/platform-appstack) Readme. Make sure that you copied necessary files from your platform-appstack directory to cloudfoundry-mkappstack directory as described in [platform-appstack](https://github.com/trustedanalytics/platform-appstack) Readme.
* Follow instructions in [cloudfoundry-mkappstack](https://github.com/trustedanalytics/cloudfoundry-mkappstack) ("Platform Deployment" section of the Readme).
* If you need to access cf through proxy server, uncomment proxy and noproxy and put correct proxy values there.

Now you are ready to deploy whole platform:

```bash
export GODEBUG=netdns=cgo
cf api --unset
make deploy
```

## Upgrade
Works the almost the same as deploying on a clean environment, but some precautions are necessary.

### Backup
TAP applications that have been running in the environment for some time may hold important data and should be backed up before an upgrade.

You need to backup:
* Data Catalog entries according to [this](https://github.com/trustedanalytics/data-catalog/blob/master/tools/ELASTIC_MIGRATE_README.md)
* User Management and Data Acquisition (DAS) Redis stores (TODO)

### New clientId user
Old environments can use "developer_console" OAuth client ID. A new user, "tap_console", with the same settings need to be created in UAA.

### Broker upgrade risk
No service instances are recreated.
Even when you update a broker, the existing instances won't be touched.
If an app is updated (switched to a version with newer code) then it gets the same service instances the old app had.

Let's say a new version of the application needs features found in instance created from a newer broker (that will also be deployed during the upgrade). The app will still have the service instance created by the older broker and errors may ensue.

