
> Before you start, make sure that you have the required [ tools ] (Development Environment Setup) installed.

## Building Trusted Analytics Platform from sources:

1.    Download `versions.yml` file from [latest release version of platform-appstack](https://github.com/trustedanalytics/platform-appstack/releases). `versions.yml` file contains a list of names of projects to be built and their release versions accordingly.

1.    Clone the repositories of projects listed in `versions.yml` file.

    _Notes:_
    * The following names in `versions.yml` file differ from names of their corresponding repositories:

    | Name in `versions.yml` |        Repository name       |
    |------------------------|:----------------------------:|
    | gateway                | gateway-broker               |
    | atk-broker             | app-launching-service-broker |
    | hdfs-downloader        | downloader                   |
    | metadataparser         | metadata-parser              |
    | das                    | data-acquisition             |
    | hdfs-uploader          | uploader                     |

    * Clone [worlds-simplest-service-broker] (https://github.com/trustedanalytics/worlds-simplest-service-broker)       instead of the following brokers:
        * smtp-broker
        * cdh-broker
        * kafka-broker
        * zookeeper-wssb-broker

    * The following projects are written in Go language and should be cloned using command `go get github.com/trustedanalytics/<repository_name>`:
        * worlds-simplest-service-broker
        * gateway
        * app-launching-service-broker
        * app-launcher-helper

Perform the steps described below for each application listed in `versions.yml`. From this point, steps to be taken depend on the language in which each application was written. In case of difficulties, please refer to the particular project's Readme file.

### Java projects:
* Navigate to the project's directory.

* Execute:
  ```
  git grep '<version>version_number_from_versions.yml</version>' $(git rev-list --all)
  ```

  For example:
  ```
  git grep '<version>0.4.2</version>' $(git rev-list --all)
  ```

  This will print commit SHA that points to a desired version of the application.

  _Note:_
If there is more than one commit found:
    * Check which of the commits points to the desired, release version of the application - version value can be    found in `pom.xml` file in `version` field, in `project` section.
    * If there is more than one commit pointing to the same, release version of the application (this should happen rarely) check which one of them passes integration and unit tests. To find out how to run tests in each project - read sections below.
    * If more than one of them passes the tests - choose the eldest one.

* Checkout to the selected commit with:
  ```
  git checkout <commit_sha>
  ```
* Download and compile all dependent libraries from `org.trustedanalytics` group:
 * they can be identified by `groupId` field in `pom.xml` in `project/dependencies/dependency/` section. 
 * the commit with desired version of the dependency (`version` field in `project/dependencies/dependency/` section) can be identified in the same way as other Java projects' versions.
 * install the dependency in local artifacts repository using command `mvn install`

* Run tests with command: `mvn verify`

* Compile the application with command: `mvn package`

* Prepare zip artifact with command: `zip -r <artifact_name>.zip . -i target/<artifact_name>-<version>.jar manifest.yml`

### Python projects (Data Catalog)
* Navigate to the project's directory.

* Execute:
  ```
  git grep 'VERSION: "version_number_from_versions.yml"' $(git rev-list --all)
  ```

  For example:
  ```
  git grep 'VERSION: "0.4.2"' $(git rev-list --all)
  ```

  This will print commit SHA that points to a desired version of the application.

  _Note:_
If there is more than one commit found:
    * Check which of the commits points to the desired, release version of the application - version value can be    found in `manifest.yml` file in `VERSION` field.
    * If there is more than one commit pointing to the same, release version of the application (this should happen rarely) check which one of them passes integration and unit tests. To find out how to run tests in each project - read sections below.
    * If more than one of them passes the tests - choose the eldest one.

* Checkout to the selected commit with:
  ```
  git checkout <commit_sha>
  ```

* Run tests with command:
  ```
  tox -r
  ```
* Download Python dependencies with commands:
```
mkdir -p vendor/
pip install --download vendor/ -r requirements-normal.txt
pip install --download vendor/ -r requirements-native.txt --no-use-wheel
```
* Prepare zip artifact with command: `zip -r <artifact_name>.zip vendor/ data_catalog/ manifest.yml requirements.txt runtime.txt`

### Node.js projects (Console)
* Navigate to the project's directory.

* Execute:
  ```
  git grep '"version": "version_number_from_versions.yml"' $(git rev-list --all)
  ```

  For example:
  ```
  git grep '"version": "0.4.2"' $(git rev-list --all)
  ```

  This will print commit SHA that points to a desired version of the application.

  _Note:_
If there is more than one commit found:
    * Check which of the commits points to the desired, release version of the application - version value can be    found in `package.json` file in `version` field.
    * If there is more than one commit pointing to the same, release version of the application (this should happen rarely) check which one of them passes integration and unit tests. To find out how to run tests in each project - read sections below.
    * If more than one of them passes the tests - choose the eldest one.

* Checkout to the selected commit with:
  ```
  git checkout <commit_sha>
  ```

* Install Node dependencies with command:
  ```
  npm install
  ```
* Compile UI and run tests with command:
  ```
  ./node_modules/gulp/bin/gulp.js
  ```
* Clean up unnecessary dependencies with command:
  ```
  rm -rf node_modules bower_components .cfignore
  ```
* Install production dependencies with command:
  ```
  npm install --production
  ```
* Prepare zip artifact with command:
  ```
  zip -r <artifact_name>.zip .
  ```

### Go projects
* Navigate to the project's directory.

* Execute:
  ```
  git grep 'VERSION: "version_number_from_versions.yml"' $(git rev-list --all)
  ```

  For example:
  ```
  git grep 'VERSION: "0.4.2"' $(git rev-list --all)
  ```

  This will print commit SHA that points to a desired version of the application.

  _Note:_
If there is more than one commit found:
    * Check which of the commits points to the desired, release version of the application - version value can be    found in `manifest.yml` file in `VERSION` field.
    * If there is more than one commit pointing to the same, release version of the application (this should happen rarely) check which one of them passes integration and unit tests. To find out how to run tests in each project - read sections below.
    * If more than one of them passes the tests - choose the eldest one.

* Checkout to the selected commit with:
  ```
  git checkout <commit_sha>
  ```

* Build project with command: `godep go build`
* Run tests with command: `godep go test`
* Prepare zip artifact with commands:
```
find . -type f -name '*_test.go' -delete
find . -type f -name '*-mock.go' -delete
zip -r -q <artifact_name>.zip *
```

Once you have all zipped artifacts, move all of them to one directory and continue with [Platform Deployment Procedure: bosh deployment](https://github.com/trustedanalytics/platform-wiki/wiki/Platform-Deployment-Procedure:-bosh-deployment).