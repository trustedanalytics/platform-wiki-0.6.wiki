
> Before you start, make sure that you have the required [ tools ] (Development Environment Setup) installed.

To build Trusted Analytics Platform from sources:

1) Download `versions.yml` file from [latest release version of platform-appstack](https://github.com/trustedanalytics/platform-appstack/releases) which includes release versions of all apps.

2) Download source of each app in version given in `versions.yml` file.

The easiest way to do it is to clone each repository and search for commit pointing to the release version. Use:
```
git log -S"<release_version>"
```
to find a commit pointing to a release app version. Checkout to this commit with `git checkout <SHA>`.
Verify if it is a desired app version.

3) Compile projects.

For Java projects:
* use command `mvn clean package` to compile it. 
* check `pom.xml` of each Java project. If there are any TAP dependencies (libraries) note their versions. Find commits pointing to these versions and compile them as well.

For projects written in other languages follow instructions in Readme files in their repositories.
