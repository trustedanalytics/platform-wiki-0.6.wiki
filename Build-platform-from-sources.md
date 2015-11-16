
> Before you start, make sure that you have the required [ tools ] (Development Environment Setup) installed.

## Building Trusted Analytics Platform from sources:

1. Download `versions.yml` file from [latest release version of platform-appstack](https://github.com/trustedanalytics/platform-appstack/releases). `versions.yml` file contains a list of names of projects to be built and their release versions accordingly.
1. Clone the repositories of projects listed in `versions.yml` file. _Note: Projects written in Go language should be cloned using command `go get <repository>`._
1. For each project listed in `versions.yml`:
 * Checkout to the commit pointing to the project's release version. Use: `git log -S"<release_version>"` to find a commit which includes `<release_version>` in a file describing project structure.
 * _Note: if there is more than one commit pointing to the release version of the application - check which one of them passes integration and unit tests. If more than one of them passes the tests - choose the eldest one. To find out how to run tests in each project - read sections below._
 * From this point, steps to be taken depend on the language in which each application was written. In case of difficulties, please refer to the particular project's Readme file.

### Java projects:
* Verify that the checkouted commit points to the desired, release application version - version value can be found in `pom.xml` file in `version` field, in `project` section.
* Download and compile all dependent libraries from `org.trustedanalytics` group:
 * they can be identified by `groupId` field in `pom.xml` in `project/dependencies/dependency/` section. 
 * the commit with desired version of the dependency (`version` field in `project/dependencies/dependency/` section) can be identified in the same way as other Java projects' versions (`git log -S"<release_version>"`).
 * install the dependency in local artifacts repository using command `mvn install`
* Run tests with command: `mvn verify`
* Compile the application with command: `mvn package`
* Prepare zip artifact with command: `zip -r <artifact_name>.zip . -i target/<artifact_name>-<version>.jar manifest.yml`

### Python projects (Data Catalog)
* Verify that the checkouted commit points to the desired, release application version - version value can be found in `manifest.yml` file in `VERSION` field.
* Run tests with command: `tox -r`
* Download Python dependencies with commands:
```
set -e
mkdir -p vendor/
pip install --download vendor/ -r requirements-normal.txt
pip install --download vendor/ -r requirements-native.txt --no-use-wheel
```
* Prepare zip artifact with command: `zip -r <artifact_name>.zip vendor/ data_catalog/ manifest.yml requirements.txt runtime.txt`

### Node.js projects
* Verify that the checkouted commit points to the desired, release application version - version value can be found in `package.json` file in `version` field.
* Install Node dependencies with command: `npm install`
* Compile UI and run tests with command: `./node_modules/gulp/bin/gulp.js`
* Clean up unnecessary dependencies with command: `rm -rf node_modules bower_components .cfignore`
* Install production dependencies with command: `npm install --production`
* Prepare zip artifact with command: `zip -r <artifact_name>.zip .`

### Go projects
* Verify that the checkouted commit points to the desired, release application version - version value can be found in `manifest.yml` file in `VERSION` field.
* Build project with command: `godep go build`
* Run tests with command: `godep go test`
* Prepare zip artifact with commands:
```
set -e
find . -type f -name '*_test.go' -delete
find . -type f -name '*-mock.go' -delete
zip -r -q <artifact_name>.zip *
```

Once you have all zipped artifacts, move all of them to one directory and continue with [Platform Deployment Procedure: bosh deployment](https://github.com/trustedanalytics/platform-wiki/wiki/Platform-Deployment-Procedure:-bosh-deployment).
