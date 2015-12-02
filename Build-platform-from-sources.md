Note that the instructions for building platform from sources are currently under development.

> Before you start, make sure that you have the required [ tools ] (Development Environment Setup) installed.

## Building Trusted Analytics Platform from sources:

1.    Download `versions.yml` file from [latest release version of platform-appstack](https://github.com/trustedanalytics/platform-appstack/releases). `versions.yml` file contains a list of names of projects to be built and their release versions accordingly.

1.    Clone the repositories of projects listed in `versions.yml` file.

    _Notes:_
    * The following names in `versions.yml` file differ from names of their corresponding repositories:

    | Name in `versions.yml` |        Repository name       |
    |------------------------|:----------------------------:|
    | hdfs-downloader        | downloader                   |
    | metadataparser         | metadata-parser              |
    | das                    | data-acquisition             |
    | hdfs-uploader          | uploader                     |

    * Clone [worlds-simplest-service-broker] (https://github.com/trustedanalytics/worlds-simplest-service-broker)       instead of the following brokers:
        * smtp-broker
        * cdh-broker
        * kafka-broker
        * zookeeper-wssb-broker
    * Clone [app-launching-service-broker] (https://github.com/trustedanalytics/app-launching-service-broker) instead of the following brokers:
        * atk-broker
        * gateway-broker

    * The following projects are written in Go language and should be cloned using command:
      ```
      go get github.com/trustedanalytics/<repository_name>
      ```
        * worlds-simplest-service-broker
        * gateway
        * app-launching-service-broker
        * app-launcher-helper

1.    Create a new directory where you will keep the sources of Java projects` dependencies:

      ```
      mkdir ./trustedanalytics_dependencies
      ```

1.    Navigate to the `trustedanalytics_dependencies` directory and clone `trustedanalytics-cloud-parent` and `spring-project-template`:
      ```
      git clone git@github.com:trustedanalytics/trustedanalytics-cloud-parent.git
      git clone git@github.com:trustedanalytics/spring-project-template.git
      ```

Perform the steps described below for each application listed in `versions.yml`. From this point, steps to be taken depend on the language in which each application was written. In case of difficulties, please refer to the particular project's Readme file.

### Java projects:
* Navigate to the project's directory.

* Execute:
  ```
  git grep '<version>version_from_versions.yml</version>' $(git rev-list --all)
  ```

  For example:
  ```
  git grep '<version>0.4.2</version>' $(git rev-list --all)
  ```

  This will print commit SHA that points to the desired version of the application.

  _Note:_
If there is more than one commit found:
    * Check which of the commits points to the desired, release version of the application - version value can be    found in `pom.xml` file in `version` field, in `project` section.
    * If there is more than one commit pointing to the same, release version of the application (this should happen rarely) check which one of them passes integration and unit tests. To find out how to run tests in each project - read sections below.
    * If more than one of them passes the tests - choose the eldest one.

* Checkout to the selected commit:
  ```
  git checkout <commit_sha>
  ```
* Open `pom.xml` file

* Check version of parent pom (it can be found in `project/parent/version` field)

* If you haven't installed this particular version of parent pom:
  * Navigate to the cloned parent pom directory (`trustedanalytics_dependencies/trustedanalytics-cloud-parent`or `trustedanalytics_dependencies/spring-project-template`)
  * Find the commit pointing to the desired version of parent pom. It can be identified in the same way as other Java projects' versions ( `git grep '<version>version_number_from_pom.xml</version>' $(git rev-list --all)` ).

   * Checkout to the selected commit:
     ```
     git checkout <commit_sha>
     ```

   * Install the desired version of parent pom in local artifacts repository:
     ```
     mvn install
     ```

* Navigate back to the current Java project's directory and open `pom.xml` file

* Find dependencies from `org.trustedanalytics` group. They can be identified by `groupId` field in `pom.xml` in `project/dependencies/dependency/` section. For each such dependency:
 * Navigate to the `trustedanalytics_dependencies` directory

 * If you haven't cloned the dependency before, clone it:
   ```
   git clone git@github.com:trustedanalytics/<dependency_name>
   ``` 

 * Find the commit which points to the desired version of the dependency (`version` field in `project/dependencies/dependency/` section). It can be identified in the same way as other Java projects' versions ( `git grep '<version>version_from_pom.xml</version>' $(git rev-list --all)` ).

 * Checkout to the selected commit:
   ```
   git checkout <commit_sha>
   ```

 * Install the dependency in local artifacts repository:
   ```
   mvn install
   ```

* Now all the required dependencies from `org.trustedanalytics` group should be available in your local artifacts repository (`~/.m2/repositories` by default). Navigate to the project`s directory and run tests:
  ```
  mvn verify
  ```

* Build the application:
  ```
  mvn package
  ```

* Prepare zip artifact:
  ```
  zip -r <artifact_name>.zip . -i target/<artifact_name>-<version>.jar manifest.yml
  ```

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

  This will print commit SHA that points to the desired version of the application.

  _Note:_
If there is more than one commit found:
    * Check which of the commits points to the desired, release version of the application - version value can be    found in `manifest.yml` file in `VERSION` field.
    * If there is more than one commit pointing to the same, release version of the application (this should happen rarely) check which one of them passes integration and unit tests. To find out how to run tests in each project - read sections below.
    * If more than one of them passes the tests - choose the eldest one.

* Checkout to the selected commit:
  ```
  git checkout <commit_sha>
  ```

* Activate virtualenv:
  ```
  source .tox/py27/bin/activate
  ```

* Run tests:
  ```
  tox -r
  ```

* Download Python dependencies:
  ```
  mkdir -p vendor/
  pip install --download vendor/ -r requirements-normal.txt
  pip install --download vendor/ -r requirements-native.txt --no-use-wheel
  ```

* Deactivate virtualenv:
  ```
  deactivate
  ```

* Prepare zip artifact:
  ```
  zip -r <artifact_name>.zip vendor/ data_catalog/ manifest.yml requirements.txt runtime.txt
  ```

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

  This will print commit SHA that points to the desired version of the application.

  _Note:_
If there is more than one commit found:
    * Check which of the commits points to the desired, release version of the application - version value can be    found in `package.json` file in `version` field.
    * If there is more than one commit pointing to the same, release version of the application (this should happen rarely) check which one of them passes integration and unit tests. To find out how to run tests in each project - read sections below.
    * If more than one of them passes the tests - choose the eldest one.

* Checkout to the selected commit:
  ```
  git checkout <commit_sha>
  ```

* Install Node dependencies:
  ```
  npm install
  ```

* If you don't have Firefox installed, install it:
  ```
  sudo apt-get install firefox
  ```

* Compile UI and run tests:
  ```
  ./node_modules/gulp/bin/gulp.js
  ```

* Clean up unnecessary dependencies:
  ```
  rm -rf node_modules bower_components .cfignore
  ```

* Install production dependencies:
  ```
  npm install --production
  ```

* Prepare zip artifact:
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

  This will print commit SHA that points to the desired version of the application.

  _Note:_
If there is more than one commit found:
    * Check which of the commits points to the desired, release version of the application - version value can be    found in `manifest.yml` file in `VERSION` field.
    * If there is more than one commit pointing to the same, release version of the application (this should happen rarely) check which one of them passes integration and unit tests. To find out how to run tests in each project - read sections below.
    * If more than one of them passes the tests - choose the eldest one.

* Checkout to the selected commit:
  ```
  git checkout <commit_sha>
  ```

* Build project:
  ```
  godep go build
  ```

* Run tests (optional) - check particular project's Readme for detailed instructions.

* Prepare zip artifact:
```
find . -type f -name '*_test.go' -delete
find . -type f -name '*-mock.go' -delete
zip -r -q <artifact_name>.zip *
```

Once you have all zipped artifacts, move all of them to one directory and continue with [Platform Deployment Procedure: bosh deployment](https://github.com/trustedanalytics/platform-wiki/wiki/Platform-Deployment-Procedure:-bosh-deployment).